# 🎮 GAMETIX Frontend

Frontend del sistema **GAMETIX**, una aplicación web de comercio electrónico desarrollada 
como parte del proceso formativo del Máster en la Universidad Internacional de Valencia (VIU).

Este proyecto consume una API REST desarrollada en Laravel para la gestión de productos, 
categorías, proveedores, carrito de compras y lista de deseos.

---

## Tecnologías utilizadas

- **Angular 19**
- TypeScript
- HTML5 / CSS3
- Signals (Angular reactivity)
- Standalone Components
- Angular Router
- LocalStorage (persistencia de sesión simulada)
- API REST (Laravel backend)

---

## Backend (API REST)

El backend está desarrollado por gran socio colaborador y miembro del equipo y se encuentra en el siguiente repositorio:

**https://github.com/hferrer08/Gametix-API**

> API REST desarrollada en Laravel para un sistema de comercio electrónico, orientada a la gestión de productos, 
proveedores y sus relaciones muchos a muchos.

---

## Funcionalidades implementadas (v1)

### Catálogo de productos
- Listado completo de productos desde la API
- Visualización de imagen, nombre, precio y descripción
- Agregar productos al carrito
- Agregar/Quitar productos de la lista de deseos

### Categorías
- Listado dinámico de categorías desde la API
- Filtrado de productos por categoría
- Búsqueda de productos por texto dentro de una categoría
- Integración con carrito y lista de deseos (estado sincronizado con catálogo)

### Lista de deseos
- Agregar y quitar productos
- Persistencia en LocalStorage
- Sincronización entre catálogo y categorías

### Carrito de compras
- Agregar productos
- Persistencia en LocalStorage
- Visualización del carrito

### Autenticación simulada
- Login simulado (sin backend real)
- Estado de sesión persistente en LocalStorage
- Protección de acciones (carrito y wishlist requieren login)
- Navbar reactivo según estado de sesión

---

## Funcionalidades pendientes / en desarrollo

### Autenticación real - pendiente
- Integración con backend Laravel (JWT o Sanctum)
- Registro real de usuarios
- Roles y permisos (usuario / admin)

### Carrito persistente en backend
- Guardar carrito por usuario en base de datos
- Sincronización multi-dispositivo

### Wishlist persistente en backend
- Guardar lista de deseos por usuario autenticado

### Checkout y pagos - pendiente
- Flujo de compra
- Integración con pasarela de pago (simulada o real)

### Panel de administración - pendiente
- Gestión de productos
- Gestión de categorías
- Gestión de proveedores

### Testing
- Unit tests (Jasmine/Karma)
- E2E tests (Cypress o Playwright)

---

## Instalación y ejecución

### 1. En terminal  dentro de carpeta (backend)

```bash
cd Gametix-API-master # Ubicación
composer install  # Instalar dependencias de PHP
cp .env.example .env  # Crear archivo de configuración
php artisan key:generate # Generar clave de Laravel

```
### 2. Configurar la base de datos

```bash
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=gametix
DB_USERNAME=gametix
DB_PASSWORD=1234

```
### 3. Crear la base de datos en MySQL

```bash
sudo mysql -u root -p

CREATE DATABASE gametix;
CREATE USER 'gametix'@'localhost' IDENTIFIED BY '1234';
GRANT ALL PRIVILEGES ON gametix.* TO 'gametix'@'localhost';
FLUSH PRIVILEGES;
EXIT;

```
### 4. Crear usuarios iniciales para los seeders

```bash
xed database/seeders/DatabaseSeeder.php

```
Agregar antes de $this->call([...]):

```bash
User::create([
    'name' => 'Admin',
    'email' => 'admin@gametix.com',
    'password' => bcrypt('12345678')
]);

User::create([
    'name' => 'User',
    'email' => 'user@gametix.com',
    'password' => bcrypt('12345678')
]);

```
### 5. Ejecutar migraciones y seeders

```bash
php artisan migrate:fresh --seed

```
### 6. Levantar el servidor backend

```bash
php artisan serve

```
### 7. Abrir otra terminal y entrar al frontend

```bash
cd ../VIU-Gametix-Frontend
npm install #Instalar dependencias de Node
ng serve #Ejecutar el servidor de desarrollo

```
### 8. Abrir el enlace en:

```bash
http://localhost:4200

```
