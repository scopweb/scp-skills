# WP_CLI — Comandos de Línea de Comandos

Patrones para crear comandos WP_CLI dentro de un plugin WordPress.
Útil para tareas de mantenimiento, imports, migrations y debugging.

---

## Estructura básica

```
plugin-slug/
├── includes/
│   └── class-mpc-cli.php      ← Comandos CLI
│   └── commands/
│       └── class-mpc-import-command.php
```

---

## Clase principal de CLI

```php
<?php
// class-mpc-cli.php
if (!defined('ABSPATH')) exit;

class MPC_CLI {

    public function __construct() {
        // Registrar comandos cuando WP_CLI esté disponible
        if (class_exists('WP_CLI')) {
            $this->register_commands();
        }
    }

    private function register_commands() {
        // Comando principal: wp mpc
        WP_CLI::add_command('mpc', new MPC_CLI_Commands());
    }
}

// Cargar subcomandos
require_once MPC_PATH . 'includes/commands/class-mpc-import-command.php';
```

---

## Comando de import

```php
<?php
// includes/commands/class-mpc-import-command.php
if (!defined('ABSPATH')) exit;

class MPC_Import_Command {

    /**
     * Importar productos desde JSON
     *
     * ## OPTIONS
     *
     * <file>
     * : Ruta al archivo JSON
     *
     * ## EXAMPLE
     *
     *     wp mpc import-products data/productos.json
     *
     * @param array $args
     * @param array $assoc_args
     */
    public function products($args, $assoc_args) {
        list($file) = $args;

        if (!file_exists($file)) {
            WP_CLI::error("Archivo no encontrado: {$file}");
        }

        $data = json_decode(file_get_contents($file), true);

        if (json_last_error() !== JSON_ERROR_NONE) {
            WP_CLI::error('JSON inválido: ' . json_last_error_msg());
        }

        $count = 0;
        $errors = [];

        WP_CLI::status('PROGRESS', 'started', 'Importando productos');

        foreach ($data as $item) {
            $result = $this->import_product($item);

            if (is_wp_error($result)) {
                $errors[] = $result->get_error_message();
            } else {
                $count++;
            }

            // Feedback cada 100 items
            if ($count % 100 === 0) {
                WP_CLI::status('PROGRESS', "{$count} importados", 'continuando...');
            }
        }

        WP_CLI::success("Importados: {$count} productos.");

        if (!empty($errors)) {
            WP_CLI::warning('Errores: ' . count($errors));
            foreach (array_slice($errors, 0, 10) as $error) {
                WP_CLI::line("  - {$error}");
            }
        }
    }

    private function import_product(array $data): true|\WP_Error {
        // Sanitizar
        $title = sanitize_text_field($data['title'] ?? '');
        $precio = floatval($data['precio'] ?? 0);

        if (empty($title)) {
            return new \WP_Error('empty_title', 'Producto sin título');
        }

        // Crear post
        $post_id = wp_insert_post([
            'post_type'    => 'mpc_producto',
            'post_title'   => $title,
            'post_content' => sanitize_textarea_field($data['descripcion'] ?? ''),
            'post_status'   => 'publish',
        ]);

        if (is_wp_error($post_id)) {
            return $post_id;
        }

        // Guardar meta
        update_post_meta($post_id, '_mpc_precio', $precio);
        update_post_meta($post_id, '_mpc_sku', sanitize_text_field($data['sku'] ?? ''));

        return true;
    }

    /**
     * Regenerar caché de productos desde API
     *
     * ## EXAMPLE
     *
     *     wp mpc refresh-cache --limit=50
     *
     * @param array $args
     * @param array $assoc_args
     */
    public function refresh_cache($args, $assoc_args) {
        $limit = isset($assoc_args['limit']) ? intval($assoc_args['limit']) : 50;

        $api = new MPC_API();
        $api->invalidate_cache('productos');

        $result = $api->get_productos();

        if (!$result['success']) {
            WP_CLI::error('Error conectando a API: ' . $result['error']);
        }

        WP_CLI::success("Caché invalidado. Productos disponibles: " . count($result['data']));
    }
}
```

---

## Comandos de debug

```php
    /**
     * Ver configuración del plugin
     *
     * ## EXAMPLE
     *
     *     wp mpc debug
     *
     * @param array $args
     * @param array $assoc_args
     */
    public function debug($args, $assoc_args) {
        $options = get_option('mpc_options', []);

        WP_CLI::line('=== MPC Debug ===');
        WP_CLI::line('Versión: ' . MPC_VERSION);
        WP_CLI::line('API Key: ' . (empty($options['api_key']) ? '(ninguna)' : '***' . substr($options['api_key'], -4)));
        WP_CLI::line('Productos: ' . wp_count_posts('mpc_producto')->publish);
    }
```

---

## Registrar en el plugin

```php
// En class-mpc-plugin.php o al final del main file
if (defined('WP_CLI') && WP_CLI) {
    require_once MPC_PATH . 'includes/class-mpc-cli.php';
    new MPC_CLI();
}
```

---

## Flags comunes de WP_CLI

| Flag | Descripción |
|------|-------------|
| `--dry-run` | Simular sin ejecutar |
| `--quiet` | Suprimir output |
| `--verbose` | Output detallado |
| `--format=json` | Output en JSON |
| `--limit=<n>` | Limitar a N items |

---

## Notas

- Siempre verificar que `class_exists('WP_CLI')` antes de cargar.
- Usar `WP_CLI::success/error/warning/status/line` para output.
- En commands largos, usar `--dry-run` cuando sea posible.
- Para imports masivos (>1000 items), considerar `wp_schedule_single_event` para batching.