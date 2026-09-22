# Funcionalidades interesantes

Además de las operaciones tradicionales CRUD, Sync cuenta con las siguientes funcionalidades:

## 1. Búsqueda de relojes

El usuario puede buscar relojes del catálogo utilizando un término de búsqueda. La búsqueda se realiza sobre el nombre, la marca y la descripción de los productos.

**Implementación principal:**  
`app/Models/Watch.php` — línea 14

El controlador utiliza esta búsqueda para obtener los productos que coinciden con el término ingresado.

`app/Http/Controllers/WatchController.php` — línea 11

---

## 2. Lista de deseos personalizada

Los usuarios autenticados pueden consultar su lista de deseos, agregar relojes y eliminarlos posteriormente. Cada lista de deseos pertenece únicamente al usuario autenticado.

**Implementación principal:**  
`app/Http/Controllers/WishlistController.php` — línea 12

- Consultar lista: línea 12
- Agregar reloj: línea 21
- Eliminar reloj: línea 28

---

## 3. Carrito de compras con control de inventario

Los usuarios autenticados pueden agregar relojes al carrito y seleccionar cantidades. El sistema valida el inventario disponible y evita agregar cantidades superiores al stock existente.

También permite eliminar productos y vaciar completamente el carrito.

**Implementación principal:**  
`app/Http/Controllers/CartController.php` — línea 27

La validación de productos agotados comienza en la línea 34 y el límite de cantidad según el stock disponible se aplica en la línea 38.

---

## 4. Proceso de compra y actualización automática del inventario

El sistema permite convertir el carrito del usuario en un pedido.

Durante el proceso de compra se verifica nuevamente el inventario disponible, se crea el pedido, se registran sus productos, se descuentan automáticamente las unidades compradas del stock y finalmente se vacía el carrito.

La operación se realiza dentro de una transacción de base de datos para evitar que una compra quede registrada parcialmente en caso de error.

**Implementación principal:**  
`app/Http/Controllers/CartController.php` — línea 62

La transacción comienza en la línea 66, la validación de inventario en la línea 73, la creación del pedido en la línea 81 y la disminución del stock en la línea 89.