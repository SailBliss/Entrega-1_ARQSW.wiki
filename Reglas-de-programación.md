# Reglas de programación

Estas reglas definen cómo se deben utilizar los principales componentes de Laravel dentro del proyecto **Tienda Relojes**. Fueron definidas tomando como referencia los lineamientos trabajados en clase y los requisitos del **Entregable #1 – Arquitectura MVC**.

Todo integrante del equipo debe seguir estas reglas antes de realizar un `commit` o `push`.

---

## Rutas

Las rutas web deben definirse en:

```text
routes/web.php
```

### Reglas

- Las rutas deben encargarse únicamente de dirigir la solicitud hacia un método de un controlador.
- No debe existir lógica de negocio dentro de `routes/web.php`.
- No se deben realizar consultas directas a modelos desde una ruta.
- Se debe utilizar una única forma consistente para asociar rutas con controladores.
- Los controladores deben importarse y referenciarse mediante `Controller::class`.
- Las rutas que requieran autenticación deben utilizar middleware.
- Las rutas administrativas deben agruparse bajo `/admin/*`.
- Las rutas administrativas deben estar protegidas para impedir el acceso de usuarios normales.

### Correcto

```php
use App\Http\Controllers\WatchController;

Route::get('/watches', [WatchController::class, 'index']);
```

### Incorrecto

```php
Route::get('/watches', function () {
    $watches = Watch::all();

    return view('watches.index', compact('watches'));
});
```

### Rutas administrativas

La sección administrativa debe utilizar una estructura similar a:

```php
Route::prefix('admin')
    ->middleware(['auth', 'admin'])
    ->group(function () {
        // Rutas administrativas
    });
```

Ejemplos de rutas:

```text
/admin/watches
/admin/watches/create
/admin/users
/admin/users/create
```

---

## Controladores

Los controladores deben ubicarse en:

```text
app/Http/Controllers/
```

Su responsabilidad es recibir la solicitud, coordinar las operaciones necesarias y retornar una respuesta.

### Reglas

- Todo controlador debe extender la clase base `Controller`.
- Nunca se debe utilizar `echo` dentro de un controlador.
- Los controladores no deben contener HTML, CSS ni elementos visuales.
- No se debe dejar `dd()`, `dump()` u otro código de depuración en la versión final.
- Los datos recibidos desde formularios deben validarse.
- Se deben declarar tipos en argumentos y retornos cuando sea posible.
- Los datos enviados hacia una vista deben organizarse de forma consistente.
- Los controladores administrativos deben ser independientes de los controladores utilizados por el usuario final.
- El controlador debe coordinar la solicitud, pero no mezclar responsabilidades de las vistas o las rutas.

### Datos enviados a vistas

Para este proyecto se utilizará un único arreglo asociativo llamado `viewData`.

Ejemplo:

```php
public function index(): View
{
    $viewData = [];
    $viewData['title'] = 'Watch catalog';
    $viewData['watches'] = Watch::all();

    return view('watches.index')->with('viewData', $viewData);
}
```

### Validación

Todo formulario debe validar la información recibida antes de utilizarla.

Ejemplo:

```php
$request->validate([
    'name' => 'required|string|max:255',
    'price' => 'required|numeric|min:0',
    'stock' => 'required|integer|min:0',
]);
```

### Tipos

Cuando corresponda, los métodos deben declarar explícitamente los tipos de sus parámetros y retornos.

Ejemplo:

```php
public function show(int $id): View
{
    // ...
}
```

También se puede utilizar Route Model Binding:

```php
public function show(Watch $watch): View
{
    // ...
}
```

### Separación entre usuario y administrador

La lógica administrativa no debe mezclarse con los controladores del cliente.

Ejemplo de estructura:

```text
app/Http/Controllers/
├── WatchController.php
├── CartController.php
├── WishlistController.php
└── Admin/
    ├── WatchController.php
    └── UserController.php
```

El controlador `WatchController` de usuario se encarga de la consulta del catálogo.

El controlador `Admin/WatchController` se encarga de las operaciones administrativas sobre los relojes.

---

## Modelos

Los modelos deben ubicarse en:

```text
app/Models/
```

Los modelos representan las entidades del dominio y sus relaciones con otros elementos del sistema.

Los modelos actuales del proyecto incluyen:

```text
User
Watch
CartItem
WishlistItem
Order
OrderItem
```

### Reglas

- Un modelo debe representar una entidad del dominio de la aplicación.
- Los nombres de los modelos deben estar en singular y utilizar `PascalCase`.
- Cada modelo debe documentar sus atributos principales.
- Se deben definir correctamente los atributos permitidos mediante `$fillable`.
- Las relaciones Eloquent deben estar declaradas de forma explícita.
- Las relaciones deben coincidir con el diagrama de clases.
- Si existe una asociación entre dos clases en el diagrama, debe existir la relación correspondiente en ambos modelos.
- Se deben declarar tipos de retorno en las relaciones cuando sea posible.
- Los modelos no deben contener elementos correspondientes a la interfaz visual.

### Documentación de atributos

Ejemplo:

```php
/**
 * WATCH ATTRIBUTES
 *
 * $this->attributes['id'] - int - contains the watch primary key
 * $this->attributes['name'] - string - contains the watch name
 * $this->attributes['brand'] - string - contains the watch brand
 * $this->attributes['price'] - numeric - contains the watch price
 * $this->attributes['stock'] - int - contains the available stock
 */
```

### Fillable

Ejemplo:

```php
protected $fillable = [
    'name',
    'brand',
    'description',
    'price',
    'stock',
    'image',
];
```

---

## Relaciones entre modelos

Las relaciones de Eloquent deben ser consistentes con el diagrama de clases del proyecto.

### Regla principal

Cada asociación representada en el diagrama debe convertirse en relaciones implementadas en las dos clases involucradas.

Por ejemplo:

```text
User 1 -------- * Order
```

En `User`:

```php
public function orders(): HasMany
{
    return $this->hasMany(Order::class);
}
```

En `Order`:

```php
public function user(): BelongsTo
{
    return $this->belongsTo(User::class);
}
```

No se debe implementar solamente uno de los extremos de una relación.

### Tipos de relaciones

Según corresponda, se utilizarán relaciones estándar de Eloquent:

```text
hasOne
hasMany
belongsTo
belongsToMany
```

### Tipos de retorno

Ejemplo:

```php
use Illuminate\Database\Eloquent\Relations\BelongsTo;

public function watch(): BelongsTo
{
    return $this->belongsTo(Watch::class);
}
```

### Consistencia

Las siguientes tres partes siempre deben ser consistentes:

```text
Diagrama de clases
        ↕
Modelos Eloquent
        ↕
Migraciones / claves foráneas
```

Si se modifica una relación, se deben revisar las tres.

---

## Vistas

Las vistas deben almacenarse en:

```text
resources/views/
```

### Reglas

- Todas las vistas deben utilizar Blade.
- Los archivos deben utilizar la extensión `.blade.php`.
- Las vistas deben extender un layout.
- No se debe abrir y cerrar PHP manualmente dentro de una vista.
- Las vistas no deben realizar consultas a la base de datos.
- Las vistas no deben contener lógica de negocio.
- Se pueden utilizar directivas Blade para lógica simple de presentación.
- Las vistas administrativas deben ser independientes de las vistas del usuario final.
- Los textos visibles deben obtenerse desde `resources/lang/*`.

### Layout

Ejemplo:

```blade
@extends('layouts.app')

@section('content')

    ...

@endsection
```

### Directivas Blade

Utilizar:

```blade
@if(...)
@endif
```

```blade
@foreach(...)
@endforeach
```

```blade
@auth
@endauth
```

```blade
@guest
@endguest
```

### No utilizar PHP manual

Evitar:

```php
<?php
    // lógica
?>
```

### No consultar modelos desde Blade

Incorrecto:

```blade
@php
    $watches = Watch::all();
@endphp
```

Los datos deben ser obtenidos antes de renderizar la vista.

---

## Separación de vistas de usuario y administrador

La interfaz administrativa debe ser independiente de la interfaz utilizada por los clientes.

La estructura propuesta es:

```text
resources/views/
├── layouts/
│   ├── app.blade.php
│   └── admin.blade.php
│
├── watches/
│   ├── index.blade.php
│   └── show.blade.php
│
└── admin/
    ├── watches/
    │   ├── index.blade.php
    │   ├── create.blade.php
    │   └── edit.blade.php
    │
    └── users/
        ├── index.blade.php
        ├── create.blade.php
        └── edit.blade.php
```

Las vistas del administrador deben permitir identificar claramente que se está trabajando dentro del panel administrativo.

---

## Textos e internacionalización

Todos los textos visibles para los usuarios deben almacenarse dentro de:

```text
resources/lang/*
```

No se deben escribir textos directamente en controladores o vistas cuando formen parte de la interfaz.

### Incorrecto

```blade
<h1>Carrito de compras</h1>
```

### Correcto

```blade
<h1>{{ __('messages.cart_title') }}</h1>
```

Ejemplo de archivo:

```text
resources/lang/es/messages.php
```

Contenido:

```php
return [
    'cart_title' => 'Carrito de compras',
    'wishlist' => 'Lista de deseados',
    'checkout' => 'Finalizar compra',
];
```

Esta regla se aplica a:

- títulos;
- botones;
- enlaces;
- mensajes de éxito;
- mensajes de error;
- etiquetas de formularios;
- navegación;
- textos de usuario;
- textos administrativos.

---

## Base de datos

El sistema debe utilizar:

```text
MySQL
```

### Reglas

- Todo cambio en la estructura de la base de datos debe realizarse mediante migrations.
- No se deben realizar cambios estructurales permanentes únicamente desde phpMyAdmin.
- Las asociaciones deben utilizar claves foráneas cuando corresponda.
- Los datos ficticios deben poder generarse mediante factories o seeders.
- Las migraciones deben poder ejecutarse en una instalación limpia del proyecto.

### Migraciones

Ejemplo:

```bash
php artisan make:migration add_is_admin_to_users_table
```

Luego:

```bash
php artisan migrate
```

### Claves foráneas

Ejemplo:

```php
$table->foreignId('user_id')
    ->constrained()
    ->cascadeOnDelete();
```

---

## Datos ficticios

Se deben mantener datos de prueba mediante:

```text
Factories
Seeders
```

El proyecto debe poder ser poblado utilizando Laravel sin depender de insertar manualmente cada registro desde phpMyAdmin.

Ejemplo:

```bash
php artisan db:seed
```

Para el Entregable #1 también se debe exportar el SQL correspondiente a los datos ficticios y subirlo al repositorio.

---

## Autenticación

La aplicación distingue tres tipos de interacción:

```text
Visitante
Usuario registrado
Administrador
```

### Visitante

Puede acceder a funcionalidades públicas como:

- página principal;
- catálogo de relojes;
- búsqueda;
- información detallada de un reloj;
- registro;
- inicio de sesión.

### Usuario registrado

Debe iniciar sesión para acceder a funcionalidades personales como:

- lista de deseados;
- carrito;
- proceso de compra;
- pedidos.

### Administrador

Debe iniciar sesión y tener permisos administrativos para entrar en:

```text
/admin/*
```

Ocultar un botón en la interfaz no es suficiente.

La autorización debe comprobarse en el servidor.

Un usuario registrado normal no debe poder entrar directamente a una URL administrativa.

---

## Panel administrativo

El sistema debe tener una sección administrativa independiente.

Para **Tienda Relojes** los dos CRUD administrativos definidos son:

```text
CRUD de relojes
CRUD de usuarios
```

Los CRUD deben permitir las operaciones correspondientes de:

```text
Create
Read
Update
Delete / Deactivate
```

según la entidad.

### Separación

La sección:

```text
/watches
```

corresponde a la consulta del catálogo por parte del usuario final.

La sección:

```text
/admin/watches
```

corresponde a la gestión de relojes por parte del administrador.

No deben reutilizarse los mismos controladores y vistas para ambos contextos.

---

## Lógica de negocio

La lógica propia del negocio no debe ubicarse arbitrariamente dentro de rutas o vistas.

En el proyecto existen reglas como:

- no permitir agregar al carrito más unidades que las disponibles;
- no permitir comprar una cantidad superior al stock;
- descontar del inventario los productos comprados;
- asociar el carrito al usuario autenticado;
- asociar la lista de deseos al usuario autenticado;
- asociar cada pedido con el usuario que lo creó;
- impedir que un usuario acceda a información privada perteneciente a otro usuario.

Estas reglas deben mantenerse en los componentes apropiados de la aplicación.

---

## Principio DRY

El proyecto debe aplicar:

> **DRY — Don't Repeat Yourself**

Se debe evitar duplicar código o conocimiento innecesariamente.

Ejemplos:

- utilizar layouts para estructuras visuales repetidas;
- utilizar parciales o componentes cuando varias vistas compartan contenido;
- no repetir la misma regla de negocio en distintos lugares;
- no copiar la misma validación innecesariamente;
- reutilizar relaciones y métodos existentes.

Si cambiar una misma regla obliga a editar múltiples lugares que contienen exactamente la misma lógica, se debe revisar el diseño.

---

## Principio ETC

El proyecto debe aplicar:

> **ETC — Easy To Change**

La arquitectura debe facilitar modificaciones futuras.

Ejemplos:

- mantener responsabilidades separadas;
- utilizar migrations para cambios de base de datos;
- no mezclar administración y usuario final;
- mantener relaciones claramente definidas;
- evitar lógica de negocio dentro de vistas;
- utilizar archivos de idioma para centralizar textos.

---

## Separación MVC

Se debe respetar la arquitectura MVC.

Flujo general:

```text
Cliente
   ↓
Route
   ↓
Controller
   ↓
Model
   ↓
MySQL
```

Para generar la respuesta:

```text
Model
   ↓
Controller
   ↓
Blade View
   ↓
Cliente
```

### Responsabilidades

| Componente | Responsabilidad |
|---|---|
| Route | Asociar una URL con un método de un controlador |
| Controller | Recibir y coordinar una solicitud |
| Model | Representar entidades y relaciones del dominio |
| View | Presentar información al usuario |
| Migration | Registrar cambios en la estructura de la base de datos |
| Middleware | Controlar acceso a determinadas solicitudes |

Las responsabilidades de una capa no deben trasladarse a otra sin una justificación arquitectónica.

---

## Archivos sensibles

El archivo:

```text
.env
```

nunca debe subirse a GitHub.

Debe estar incluido en `.gitignore`.

El archivo:

```text
.env.example
```

sí debe formar parte del repositorio y debe contener las variables necesarias para configurar el proyecto, sin incluir contraseñas o información privada.

---

## Información del autor

Todo archivo de código creado o modificado debe incluir la información del autor en la parte superior mediante un comentario.

Ejemplo:

```php
<?php

/*
 * Author: Nombre del integrante
 */
```

Si más de un integrante realizó cambios significativos sobre el mismo archivo, se pueden registrar varios autores.

---

## Git y trabajo colaborativo

Cada integrante debe subir sus propios cambios al repositorio mediante commits.

Los commits deben describir claramente lo realizado.

### Buenos ejemplos

```text
Add admin watch CRUD
Add admin authorization middleware
Complete Order model relationships
Move interface texts to lang files
```

### Evitar

```text
changes
cosas
fix
final
final final
```

Antes de realizar un push se debe comprobar:

```bash
./vendor/bin/pint
php artisan test
git status
```

En Windows:

```powershell
.\vendor\bin\pint
```

---

## Laravel Pint

Antes de subir código al repositorio se debe ejecutar Laravel Pint para mantener un estilo consistente.

```bash
./vendor/bin/pint
```

En Windows:

```powershell
.\vendor\bin\pint
```

Para comprobar el estilo sin modificar los archivos:

```bash
./vendor/bin/pint --test
```

---

## Código de depuración

No debe quedar código temporal de desarrollo dentro de la entrega final.

Antes de realizar push se deben eliminar elementos como:

```php
dd(...)
dump(...)
var_dump(...)
echo ...
```

cuando se hayan utilizado únicamente para depurar.

---

## Consistencia entre código y diagramas

El **diagrama de clases** y el **diagrama de arquitectura MVC** representan las decisiones arquitectónicas del equipo.

Si un integrante necesita:

- crear una nueva clase;
- eliminar una clase;
- modificar una asociación;
- modificar una cardinalidad;
- cambiar significativamente una responsabilidad;
- cambiar la arquitectura acordada;

debe informar primero al arquitecto.

El código y los diagramas deben mantenerse consistentes.

No se debe modificar la arquitectura silenciosamente para resolver un problema puntual.

---

## Revisión de cambios

El arquitecto debe revisar los cambios enviados al repositorio.

Si un commit incumple las reglas establecidas en esta página o en la guía de estilo, se deberá corregir antes de incorporarlo definitivamente.

El hecho de que una funcionalidad funcione no significa automáticamente que esté correctamente implementada.

Una funcionalidad se considera terminada cuando:

1. Funciona correctamente.
2. Respeta MVC.
3. Respeta estas reglas.
4. Es consistente con los diagramas.
5. No introduce duplicación innecesaria.
6. Es comprensible para el resto del equipo.
7. Puede ser explicada durante la sustentación.

---

## Checklist antes de hacer push

Antes de subir cualquier funcionalidad, el desarrollador debe comprobar:

- [ ] La ruta únicamente dirige la solicitud a un controlador.
- [ ] No hay lógica de negocio en `routes/web.php`.
- [ ] El controlador no contiene HTML.
- [ ] No hay `echo` dentro de controladores.
- [ ] No quedaron `dd()` o `dump()` de depuración.
- [ ] Los datos de formularios están validados.
- [ ] Los métodos tienen tipos cuando corresponde.
- [ ] Los datos enviados a las vistas siguen la estructura acordada.
- [ ] Las vistas utilizan Blade.
- [ ] Las vistas utilizan layouts.
- [ ] No se abre PHP manualmente en las vistas.
- [ ] Las vistas no consultan directamente modelos.
- [ ] Los textos visibles utilizan `resources/lang/*`.
- [ ] Los modelos representan entidades del dominio.
- [ ] Las relaciones Eloquent son consistentes con el diagrama de clases.
- [ ] Cada asociación está implementada en ambos modelos relacionados.
- [ ] Los cambios de base de datos tienen su migration.
- [ ] Las claves foráneas son consistentes con las relaciones.
- [ ] Las rutas administrativas están protegidas.
- [ ] Las vistas y controladores administrativos están separados de los del usuario final.
- [ ] No se subió el archivo `.env`.
- [ ] El archivo contiene la información del autor.
- [ ] Se ejecutó Laravel Pint.
- [ ] Se ejecutaron las pruebas.
- [ ] El código puede ser explicado por quien lo desarrolló.

---

## Referencias del curso

Estas reglas fueron definidas de acuerdo con los lineamientos trabajados en:

- **Entregable #1 – Arquitectura MVC**
- **Presentación 05-A – Laravel: Vista y Controlador**
- **Tutorial 05-B – Modelos**
- **Presentación 01-A – Presentación del Curso**

y con las decisiones arquitectónicas establecidas específicamente para el proyecto **Tienda Relojes**.