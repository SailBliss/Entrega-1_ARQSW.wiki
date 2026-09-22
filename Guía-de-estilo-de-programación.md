# Guía de estilo de programación

## Objetivo

El proyecto **Sync** utiliza **Laravel Pint** como herramienta principal para mantener un estilo de código PHP consistente entre todos los integrantes del equipo.

El objetivo de esta guía es evitar diferencias innecesarias de formato entre archivos y facilitar la lectura, revisión y mantenimiento del código.

Laravel Pint se utilizará para aplicar automáticamente las convenciones de estilo recomendadas para proyectos Laravel.

---

## Laravel Pint

Laravel Pint es el formateador de código utilizado en el proyecto para mantener un estilo uniforme en los archivos PHP.

Antes de ejecutar Pint es necesario haber instalado las dependencias del proyecto:

```bash
composer install
```

Para revisar y corregir automáticamente el formato del código se debe ejecutar desde la raíz del proyecto:

```bash
./vendor/bin/pint
```

En Windows, desde PowerShell:

```powershell
.\vendor\bin\pint
```

Pint revisará los archivos PHP del proyecto y corregirá automáticamente los problemas de formato que pueda solucionar.

## Verificación sin modificar archivos

Para comprobar si existen problemas de estilo sin modificar el código se puede ejecutar:

```bash
./vendor/bin/pint --test
```

En Windows:

```powershell
.\vendor\bin\pint --test
```

Este comando es útil antes de realizar un commit o un push.

## Flujo de trabajo del equipo

Antes de subir cambios al repositorio, cada integrante debe:

1. Terminar la funcionalidad asignada.
2. Comprobar que la aplicación funcione correctamente.
3. Ejecutar Laravel Pint.
4. Revisar los cambios realizados.
5. Ejecutar las pruebas del proyecto.
6. Revisar los archivos modificados.
7. Realizar el commit y push.

Comandos recomendados:

```bash
./vendor/bin/pint
php artisan test
git status
```

## Convenciones generales

### Nombres de clases

Las clases utilizan **PascalCase**.

Ejemplos:

```text
WatchController
CartController
WishlistItem
OrderItem
```

Los nombres deben describir claramente la responsabilidad de la clase.

### Nombres de métodos y variables

Los métodos y variables utilizan **camelCase**.

Ejemplos:

```php
$cartItem
$orderTotal
$availableStock
```

```php
addToCart()
removeFromCart()
checkout()
```

Se deben utilizar nombres descriptivos y evitar abreviaturas que dificulten la comprensión del código.

### Modelos

Los modelos utilizan nombres en singular y PascalCase.

Ejemplos:

```text
User
Watch
Order
OrderItem
CartItem
WishlistItem
```

Las relaciones Eloquent deben tener nombres que permitan identificar claramente qué información representan.

Ejemplo:

```php
public function orders()
{
    return $this->hasMany(Order::class);
}
```

### Controladores

Los controladores deben terminar en `Controller`.

Ejemplos:

```text
WatchController
CartController
WishlistController
```

Los métodos deben representar claramente la acción realizada.

Ejemplos:

```text
index
show
store
update
destroy
checkout
```

### Vistas

Todas las vistas de la aplicación deben utilizar Blade y tener extensión:

```text
.blade.php
```

Las vistas relacionadas con una misma funcionalidad deben mantenerse agrupadas en carpetas.

Ejemplo:

```text
resources/views/watches/
```

### Migraciones

Los cambios en la estructura de la base de datos deben realizarse mediante migraciones de Laravel.

Los nombres de las migraciones deben describir claramente el cambio realizado.

Ejemplos:

```text
create_watches_table
create_orders_table
add_is_admin_to_users_table
```

No se debe modificar manualmente la estructura de la base de datos cuando el cambio pueda registrarse mediante una migración.

### Comentarios

Los comentarios deben utilizarse únicamente cuando ayuden a explicar decisiones o comportamientos que no sean evidentes mediante el código.

Los nombres de clases, métodos y variables deben ser suficientemente descriptivos para evitar comentarios innecesarios.

## Información de autor

Cada archivo desarrollado o modificado por el equipo debe contener en la parte superior la información de su autor, de acuerdo con las instrucciones del entregable.

Ejemplo:

```php
<?php

/*
 * Author: Nombre del integrante
 */
```

Si varios integrantes realizan modificaciones significativas en un mismo archivo, se pueden registrar varios autores.

## Antes de hacer push

Cada integrante debe comprobar:

- Que el código funcione correctamente.
- Que no existan errores de sintaxis.
- Que Laravel Pint haya sido ejecutado.
- Que las pruebas continúen funcionando.
- Que no se suban archivos sensibles como `.env`.
- Que no se suban archivos temporales o innecesarios.
- Que los nombres de clases, métodos y variables sean claros.
- Que el commit corresponda a la tarea realizada.

## Responsabilidad del arquitecto

El arquitecto del equipo revisará los cambios antes de incorporarlos a la versión final del proyecto.

Si un cambio no cumple con esta guía de estilo, deberá corregirse antes de integrarse definitivamente al proyecto.

El objetivo es mantener una base de código consistente, legible y fácil de mantener.