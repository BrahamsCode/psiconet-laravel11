# 🚀 Psiconet Sistema - Laravel 11 (Desarrollo)

Sistema de Gestión de Intervenciones Psicológicas construido con Laravel 11.

## 📋 Requisitos

- **PHP 8.2 o superior**
- **Composer** (https://getcomposer.org)
- **Extensiones PHP requeridas:**
  - PDO SQLite
  - OpenSSL
  - Mbstring
  - Tokenizer
  - XML
  - Ctype
  - JSON
  - BCMath

---

## 🎯 Instalación Paso a Paso

### 1. Instalar Dependencias

```bash
composer install
```

Este comando descargará Laravel 11 y todas las dependencias necesarias.

### 2. Configurar Variables de Entorno

El archivo `.env` ya está incluido, pero necesitas generar una clave:

```bash
php artisan key:generate
```

### 3. Crear la Base de Datos

```bash
# El archivo database.sqlite ya está creado, solo ejecuta:
php artisan migrate
```

Este comando creará las tablas `consultantes` e `intervenciones`.

### 4. (Opcional) Poblar con Datos de Ejemplo

```bash
php artisan db:seed
```

---

## 🚀 Ejecutar el Servidor de Desarrollo

```bash
php artisan serve
```

El sistema estará disponible en: **http://localhost:8000**

---

## 📁 Estructura del Proyecto

```
psiconet-laravel/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       ├── ConsultanteController.php
│   │       └── IntervencionController.php
│   └── Models/
│       ├── Consultante.php
│       └── Intervencion.php
├── database/
│   ├── migrations/
│   │   ├── 2024_01_01_000001_create_consultantes_table.php
│   │   └── 2024_01_01_000002_create_intervenciones_table.php
│   └── database.sqlite (Base de datos SQLite)
├── resources/
│   └── views/
│       ├── layouts/
│       │   └── app.blade.php
│       ├── consultantes/
│       │   ├── index.blade.php
│       │   ├── create.blade.php
│       │   ├── show.blade.php
│       │   └── edit.blade.php
│       └── intervenciones/
│           ├── create.blade.php
│           └── edit.blade.php
├── routes/
│   └── web.php
├── .env (Configuración)
├── composer.json
└── artisan
```

---

## 🛠️ Comandos Útiles

### Desarrollo

```bash
# Iniciar servidor
php artisan serve

# Iniciar en puerto específico
php artisan serve --port=8080

# Iniciar y permitir acceso desde red local
php artisan serve --host=0.0.0.0 --port=8000
```

### Base de Datos

```bash
# Ejecutar migraciones
php artisan migrate

# Revertir última migración
php artisan migrate:rollback

# Refrescar base de datos (elimina todo y recrea)
php artisan migrate:fresh

# Ver estado de migraciones
php artisan migrate:status
```

### Limpieza y Optimización

```bash
# Limpiar cache
php artisan cache:clear

# Limpiar cache de configuración
php artisan config:clear

# Limpiar cache de rutas
php artisan route:clear

# Limpiar cache de vistas
php artisan view:clear

# Optimizar para producción
php artisan optimize
```

### Generar Código

```bash
# Crear nuevo controlador
php artisan make:controller NombreController

# Crear nuevo modelo
php artisan make:model NombreModelo

# Crear migración
php artisan make:migration create_tabla_name

# Crear middleware
php artisan make:middleware NombreMiddleware
```

---

## 🗄️ Base de Datos

### Conexión

El proyecto usa **SQLite** por defecto. La configuración está en `.env`:

```env
DB_CONNECTION=sqlite
```

El archivo de base de datos está en: `database/database.sqlite`

### Tablas

#### `consultantes`
- `id` - ID único
- `nombre` - Nombre completo
- `edad` - Edad del consultante
- `telefono` - Teléfono (opcional)
- `email` - Email (opcional)
- `observaciones` - Notas adicionales
- `fecha_registro` - Fecha de registro
- `created_at`, `updated_at` - Timestamps

#### `intervenciones`
- `id` - ID único
- `consultante_id` - ID del consultante (Foreign Key)
- `numero_sesion` - Número de sesión
- `fecha` - Fecha de la intervención
- `asistidos` - Quiénes asistieron
- `actividades` - Descripción de actividades
- `terapeuta` - Nombre del terapeuta
- `created_at`, `updated_at` - Timestamps

---

## 🛣️ Rutas Principales

### Consultantes

- `GET /` - Redirige a lista de consultantes
- `GET /consultantes` - Lista todos los consultantes
- `GET /consultantes/create` - Formulario nuevo consultante
- `POST /consultantes` - Guardar nuevo consultante
- `GET /consultantes/{id}` - Ver detalles del consultante
- `GET /consultantes/{id}/edit` - Formulario editar consultante
- `PUT /consultantes/{id}` - Actualizar consultante
- `DELETE /consultantes/{id}` - Eliminar consultante

### Intervenciones

- `GET /consultantes/{id}/intervenciones/create` - Nueva intervención
- `POST /consultantes/{id}/intervenciones` - Guardar intervención
- `GET /intervenciones/{id}/edit` - Editar intervención
- `PUT /intervenciones/{id}` - Actualizar intervención
- `DELETE /intervenciones/{id}` - Eliminar intervención

---

## 🔧 Solución de Problemas

### Error: "Class 'PDO' not found"

Instala la extensión PDO SQLite:

```bash
# Windows (xampp/php.ini)
extension=pdo_sqlite

# Linux (Ubuntu/Debian)
sudo apt-get install php8.2-sqlite3

# macOS (Homebrew)
brew install php@8.2
```

### Error: "No application encryption key"

```bash
php artisan key:generate
```

### Error: "Permission denied" en storage

```bash
# Linux/Mac
chmod -R 775 storage bootstrap/cache

# Windows
# Dar permisos de escritura a las carpetas storage y bootstrap/cache
```

### Error al ejecutar composer install

Verifica tu versión de PHP:

```bash
php -v
```

Debe ser **PHP 8.2 o superior**. Si es menor, actualiza PHP.

### Base de datos bloqueada (SQLite)

Si ves "database is locked":

1. Cierra todas las conexiones
2. Detén el servidor con `Ctrl+C`
3. Reinicia con `php artisan serve`

---

## 🎨 Desarrollo Frontend

Las vistas usan **Blade Templates** con CSS inline. Para modificar estilos:

1. Edita `resources/views/layouts/app.blade.php`
2. Los estilos están en la sección `<style>` del layout

---

## 🔄 Actualizar Proyecto

```bash
# Actualizar dependencias
composer update

# Ejecutar nuevas migraciones
php artisan migrate

# Limpiar cache
php artisan optimize:clear
```

---

## 📦 Modo Producción

Para preparar el sistema para producción:

```bash
# 1. Optimizar autoload
composer install --optimize-autoloader --no-dev

# 2. Optimizar configuración
php artisan config:cache

# 3. Optimizar rutas
php artisan route:cache

# 4. Optimizar vistas
php artisan view:cache

# 5. Cambiar .env
APP_ENV=production
APP_DEBUG=false
```

---

## 🐛 Debugging

### Ver logs

Los logs están en `storage/logs/laravel.log`

```bash
# Ver últimas líneas
tail -f storage/logs/laravel.log
```

### Modo debug

En `.env`:

```env
APP_DEBUG=true
```

### Tinker (Consola interactiva)

```bash
php artisan tinker
```

Ejemplo de uso:

```php
// Crear consultante
$consultante = App\Models\Consultante::create([
    'nombre' => 'Test',
    'edad' => 30,
    'fecha_registro' => now()
]);

// Listar consultantes
App\Models\Consultante::all();

// Contar intervenciones
App\Models\Intervencion::count();
```

---

## 📝 Notas Importantes

### Windows (XAMPP)

Si usas XAMPP en Windows:

1. Asegúrate que `php` esté en el PATH
2. O usa la ruta completa: `C:\xampp\php\php.exe artisan serve`

### Cambiar Puerto

```bash
php artisan serve --port=8080
```

### Acceso desde Red Local

```bash
php artisan serve --host=0.0.0.0
```

Luego accede desde otra PC: `http://[TU_IP]:8000`

---

## ✅ Checklist de Instalación

- [ ] PHP 8.2+ instalado
- [ ] Composer instalado
- [ ] Ejecutado `composer install`
- [ ] Ejecutado `php artisan key:generate`
- [ ] Ejecutado `php artisan migrate`
- [ ] Servidor iniciado con `php artisan serve`
- [ ] Sistema funcionando en http://localhost:8000

---

## 🎓 Recursos

- **Laravel 11 Docs:** https://laravel.com/docs/11.x
- **Laravel en Español:** https://laravel.com/docs/11.x/readme
- **Laracasts:** https://laracasts.com
- **Laravel News:** https://laravel-news.com

---

## 🚀 ¡A Desarrollar!

**Inicia el servidor:**

```bash
composer install
php artisan key:generate
php artisan migrate
php artisan serve
```

**Abre tu navegador:**

```
http://localhost:8000
```

---

**Versión:** Laravel 11  
**PHP:** 8.2+  
**Base de Datos:** SQLite  
**Frontend:** Blade Templates

---

*Sistema desarrollado con Laravel 11 para profesionales de la salud mental*
