# 1. Requisitos

- PHP 8.1 o superior
- Composer
- PostgreSQL 14 o superior

- Git

# 2. Clonar repositorio

git clone https://github.com/jrs0118/TG_agenda_cultural.git
cd TG_agenda_cultural

# 3. Instalar dependencias 
composer install
npm install

# 4. Configurar entorno
copy .env.example .env
php artisan key:generate

* 5. Configuración de la bases de datos

DB_CONNECTION=pgsql
DB_DATABASE=agenda_cultural
DB_USERNAME=postgres
DB_PASSWORD=1234

# 6. Crear la base de datos
CREATE DATABASE agenda_cultural;


# 7. Ejecutar migraciones y seeders
php artisan migrate
php artisan db:seed --class=RolesYPermisosSeeder


# 8. Habilitar imágenes
php artisan storage:link

# 9. Iniciar servidor
php artisan serve

# 10. Acceso 
URL: http://127.0.0.1:8000

