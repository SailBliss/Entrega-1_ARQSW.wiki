# Funcionalidades interesantes

Además de las operaciones tradicionales CRUD, Sync cuenta con las siguientes funcionalidades:

## 1. Búsqueda de relojes

El usuario puede buscar relojes del catálogo utilizando un término de búsqueda. La búsqueda se realiza sobre el nombre, la marca y la descripción de los productos.

**Implementación principal:**  
[Watch::scopeSearch()](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Models/Watch.php#L37)

El controlador utiliza esta búsqueda para obtener los productos que coinciden con el término ingresado.

[WatchController::index()](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Http/Controllers/WatchController.php#L13)

---

## 2. Lista de deseos personalizada

Los usuarios autenticados pueden consultar su lista de deseos, agregar relojes y eliminarlos posteriormente. Cada lista de deseos pertenece únicamente al usuario autenticado.

**Implementación principal:**  
- [Consultar lista](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Http/Controllers/WishlistController.php#L14)
- [Agregar reloj](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Http/Controllers/WishlistController.php#L23)
- [Eliminar reloj](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Http/Controllers/WishlistController.php#L30)

---

## 3. Carrito de compras con control de inventario

Los usuarios autenticados pueden agregar relojes al carrito y seleccionar cantidades. El sistema valida el inventario disponible y evita agregar cantidades superiores al stock existente.

También permite eliminar productos y vaciar completamente el carrito.

**Implementación principal:**  
[CartController::add()](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Http/Controllers/CartController.php#L47)

El método comprueba si el reloj está agotado y limita la cantidad a las existencias disponibles.

---

## 4. Proceso de compra y actualización automática del inventario

El sistema permite convertir el carrito del usuario en un pedido.

Durante el proceso de compra se verifica nuevamente el inventario disponible, se crea el pedido, se registran sus productos, se descuentan automáticamente las unidades compradas del stock y finalmente se vacía el carrito.

La operación se realiza dentro de una transacción de base de datos para evitar que una compra quede registrada parcialmente en caso de error.

**Implementación principal:**  
[CartController::checkout()](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Http/Controllers/CartController.php#L83)

Consulta [Entregable 2](Entregable-2) para conocer el obsequio, los certificados, la conversión de moneda y las preferencias de idioma.
