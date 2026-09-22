# Reglas de programación

Estas reglas deben seguirse en todo el proyecto **Tienda Relojes** para mantener una arquitectura MVC consistente.

## Rutas

- Las rutas solo deben invocar métodos de controladores.
- No debe existir lógica de negocio en `routes/web.php`.
- Las rutas protegidas deben utilizar middleware.
- La administración debe utilizar rutas bajo `/admin/*`.

Ejemplo:

```php
Route::get('/watches', [WatchController::class, 'index']);
```

---

## Controladores

- Todos los controladores deben extender `Controller`.
- Nunca utilizar `echo` dentro de un controlador.
- No incluir HTML ni elementos visuales.
- Validar siempre los datos recibidos de formularios.
- No dejar `dd()` o `dump()` en la versión final.
- Los datos enviados a una vista deben agruparse en un único arreglo asociativo, por ejemplo `viewData`.
- Los controladores administrativos deben ser independientes de los controladores del usuario final.

---

## Modelos

- Los modelos deben representar entidades del dominio.
- Las relaciones deben implementarse con Eloquent.
- Toda relación mostrada en el diagrama de clases debe existir en ambos modelos relacionados.
- Los atributos permitidos deben declararse mediante `$fillable`.
- Los modelos deben mantenerse consistentes con las migraciones y el diagrama de clases.

---

## Vistas

- Todas las vistas deben utilizar Blade (`.blade.php`).
- Las vistas deben extender un layout.
- No abrir ni cerrar PHP manualmente dentro de las vistas.
- No realizar consultas a la base de datos desde las vistas.
- Las vistas deben contener únicamente lógica de presentación.
- Las vistas administrativas deben ser independientes de las vistas del usuario final.

Ejemplo:

```blade
@extends('layouts.app')
```

---

## Base de datos

- El proyecto utiliza MySQL.
- Todo cambio en la estructura de la base de datos debe realizarse mediante migrations.
- Las relaciones deben utilizar claves foráneas cuando corresponda.
- Los datos ficticios deben generarse mediante factories y/o seeders.

---

## Textos

- Todos los textos visibles de la aplicación deben almacenarse en `resources/lang/*`.
- No deben existir textos de interfaz quemados directamente en controladores o vistas.

Ejemplo:

```blade
{{ __('messages.cart_title') }}
```

---

## Administración

- Solo un administrador puede acceder a `/admin/*`.
- El panel administrativo debe tener controladores y vistas independientes.
- Se implementarán dos CRUD administrativos:
  - Relojes.
  - Usuarios.
- Un usuario normal no puede crear, editar ni eliminar relojes.

---

## Código

- Aplicar los principios DRY y ETC.
- Ejecutar Laravel Pint antes de realizar `push`.
- Eliminar código de depuración antes de entregar.
- Cada archivo debe indicar su autor en un comentario al inicio.
- El código debe mantenerse consistente con los diagramas del proyecto.

---

## Git

Antes de realizar `push`:

```bash
./vendor/bin/pint
php artisan test
git status
```

- No subir `.env`.
- Utilizar commits descriptivos.
- Cada integrante debe realizar commits correspondientes a su propio trabajo.
- Los cambios que afecten la arquitectura deben informarse al arquitecto antes de integrarse.