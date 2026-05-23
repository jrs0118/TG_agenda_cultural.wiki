# 1. Ejecutar el proyecto /  servidor 
php artisan serve

# 2. Base de datos

## Crear tablas
php artisan migrate 

## *Cargar datos iniciales      
php artisan db:seed

## *Reiniciar base de datos         
php artisan migrate:fresh    

# 3. Limpiar caché
php artisan optimize:clear
php artisan view:clear

# 4. Imágenes
php artisan storage:link    

# 5. Ver rutas
php artisan route:list

