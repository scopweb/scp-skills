# Migrations — dbDelta y versionado de esquema

Patrones para crear y gestionar tablas custom en plugins WordPress.
Usa `dbDelta()` de WordPress para crear/actualizar tablas de forma segura.

---

## Sistema de versionado

```php
// En class-mpc-activator.php
class MPC_Activator {

    const DB_VERSION_KEY = 'mpc_db_version';
    const SCHEMA_VERSION = '1.1.0'; // Incrementar en cada cambio

    public static function activate() {
        self::run_migrations();
        flush_rewrite_rules();
        update_option(self::DB_VERSION_KEY, self::SCHEMA_VERSION);
    }

    public static function deactivate() {
        flush_rewrite_rules();
    }

    public static function run_migrations() {
        $current_version = get_option(self::DB_VERSION_KEY, '0');

        if (version_compare($current_version, '1.0.0', '<')) {
            self::migrate_to_1_0_0();
        }

        if (version_compare($current_version, '1.1.0', '<')) {
            self::migrate_to_1_1_0();
        }
    }

    private static function migrate_to_1_0_0() {
        global $wpdb;

        $table_name = $wpdb->prefix . 'mpc_productos';
        $charset_collate = $wpdb->get_charset_collate();

        $sql = "CREATE TABLE {$table_name} (
            id bigint(20) NOT NULL AUTO_INCREMENT,
            producto_id bigint(20) NOT NULL,
            stock int(11) NOT NULL DEFAULT 0,
            ultima_actualizacion datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
            PRIMARY KEY  (id),
            KEY producto_id (producto_id)
        ) {$charset_collate};";

        require_once(ABSPATH . 'wp-admin/includes/upgrade.php');
        dbDelta($sql);

        update_option(self::DB_VERSION_KEY, '1.0.0');
    }

    private static function migrate_to_1_1_0() {
        global $wpdb;

        $table_name = $wpdb->prefix . 'mpc_productos';
        $charset_collate = $wpdb->get_charset_collate();

        // Añadir columna si no existe (dbDelta no añade columnas sueltas fácilmente)
        $column_exists = $wpdb->get_var(
            $wpdb->prepare(
                "SELECT COUNT(*) FROM INFORMATION_SCHEMA.COLUMNS
                 WHERE TABLE_SCHEMA = %s AND TABLE_NAME = %s AND COLUMN_NAME = %s",
                DB_NAME,
                $table_name,
                'codigo_sku'
            )
        );

        if (!$column_exists) {
            $wpdb->query("ALTER TABLE {$table_name} ADD COLUMN codigo_sku VARCHAR(50) AFTER stock");
        }

        update_option(self::DB_VERSION_KEY, '1.1.0');
    }
}
```

---

## Tabla con índices y foreign keys

```php
private static function create_pedidos_table() {
    global $wpdb;
    $table_name = $wpdb->prefix . 'mpc_pedidos';
    $charset_collate = $wpdb->get_charset_collate();

    $sql = "CREATE TABLE {$table_name} (
        id bigint(20) NOT NULL AUTO_INCREMENT,
        usuario_id bigint(20) NOT NULL,
        total decimal(10,2) NOT NULL DEFAULT 0.00,
        estado varchar(20) NOT NULL DEFAULT 'pendiente',
        fecha datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
        datos_envio longtext,
        PRIMARY KEY  (id),
        KEY usuario_id (usuario_id),
        KEY estado (estado)
    ) {$charset_collate};";

    require_once(ABSPATH . 'wp-admin/includes/upgrade.php');
    dbDelta($sql);
}
```

---

## Helper para queries seguras

```php
class MPC_Database {

    private static function table($name) {
        global $wpdb;
        return $wpdb->prefix . 'mpc_' . $name;
    }

    public static function get_producto($id) {
        global $wpdb;
        $table = self::table('productos');

        return $wpdb->get_row(
            $wpdb->prepare(
                "SELECT * FROM {$table} WHERE id = %d",
                $id
            )
        );
    }

    public static function insert_producto(array $data) {
        global $wpdb;
        $table = self::table('productos');

        $wpdb->insert($table, [
            'producto_id'         => absint($data['producto_id']),
            'stock'               => absint($data['stock']),
            'ultima_actualizacion' => current_time('mysql'),
        ]);

        return $wpdb->insert_id;
    }

    public static function update_stock($id, $stock) {
        global $wpdb;
        $table = self::table('productos');

        return $wpdb->update(
            $table,
            ['stock' => absint($stock)],
            ['id' => absint($id)],
            ['%d'],
            ['%d']
        );
    }
}
```

---

## Migración asíncrona (para procesos largos)

Si una migración toma mucho tiempo, dividirla en chunks via `wp_schedule_single_event`:

```php
public static function schedule_migration($from_version) {
    // No ejecutar migraciones pesadas en el hook de activación directamente
    if (!wp_next_scheduled('mpc_run_migration')) {
        wp_schedule_single_event(time() + 60, 'mpc_run_migration', [$from_version]);
    }
}

add_action('mpc_run_migration', function($from_version) {
    // Ejecutar en background, procesando en chunks
    $batch_size = 100;
    $offset = 0;

    do {
        $processed = self::migrate_batch($batch_size, $offset);
        $offset += $batch_size;

        // Reschedule si hay más
        if ($processed === $batch_size) {
            wp_schedule_single_event(time() + 30, 'mpc_run_migration', [$from_version]);
            break;
        }

    } while ($processed === $batch_size);
});
```

---

## Verificar instalación

```php
public static function verify_tables() {
    global $wpdb;
    $table_name = $wpdb->prefix . 'mpc_productos';

    $exists = $wpdb->get_var(
        $wpdb->prepare(
            "SELECT COUNT(*) FROM INFORMATION_SCHEMA.TABLES
             WHERE TABLE_SCHEMA = %s AND TABLE_NAME = %s",
            DB_NAME,
            $table_name
        )
    );

    return (bool) $exists;
}
```

---

## Notas

- `dbDelta()` es estricto con espacios: requiere 2 espacios entre PRIMARY KEY y el paréntesis.
- Usar `charset_collate` de `$wpdb->get_charset_collate()`.
- Nunca usar `CREATE TABLE IF NOT EXISTS` — `dbDelta()` lo maneja.
- Para añadir columnas en migraciones, usar `ALTER TABLE` manualmente o recrear la tabla.
- Guardar siempre la versión del schema en una option.
- Las foreign keys en MySQL con InnoDB funcionan; con MyISAM no.