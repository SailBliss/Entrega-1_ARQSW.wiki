# Funcionalidades interesantes

Además de las operaciones tradicionales de creación, lectura, actualización y eliminación (CRUD), la aplicación Tienda de Relojes cuenta con las siguientes funcionalidades:

## 1. Búsqueda de relojes

El usuario puede buscar relojes dentro del catálogo mediante un término de búsqueda. El sistema realiza la búsqueda teniendo en cuenta el nombre, la marca y la descripción de cada reloj.

Esto permite encontrar productos específicos sin necesidad de recorrer manualmente todo el catálogo.

**Estado:** Implementada.  
**Archivos de implementación:** se actualizarán con la versión final del proyecto.  
**Línea exacta:** pendiente de actualizar cuando se cierre el código.

---

## 2. Lista de deseos personalizada

Los usuarios autenticados pueden agregar relojes a una lista de deseos personal y eliminarlos posteriormente.

La información de la lista de deseos pertenece al usuario autenticado, por lo que cada usuario únicamente puede consultar y modificar sus propios productos guardados.

**Estado:** Implementada.  
**Archivos de implementación:** se actualizarán con la versión final del proyecto.  
**Línea exacta:** pendiente de actualizar cuando se cierre el código.

---

## 3. Carrito de compras con control de inventario

Los usuarios autenticados pueden agregar relojes al carrito, seleccionar cantidades, eliminar productos y vaciar completamente el carrito.

El sistema verifica el inventario disponible antes de agregar productos y evita que la cantidad almacenada en el carrito supere el stock disponible de un reloj.

Además, cada usuario cuenta con un carrito independiente.

**Estado:** Implementada.  
**Archivos de implementación:** se actualizarán con la versión final del proyecto.  
**Línea exacta:** pendiente de actualizar cuando se cierre el código.

---

## 4. Proceso de compra con actualización automática de stock

El sistema permite convertir los productos del carrito en un pedido.

Antes de finalizar la compra se vuelve a comprobar el inventario disponible. Si existe stock suficiente, el sistema crea el pedido, registra sus productos, descuenta automáticamente las unidades compradas del inventario y vacía el carrito.

El proceso de compra se realiza mediante una transacción para evitar que una compra quede registrada parcialmente si ocurre un error.

**Estado:** Implementada.  
**Archivos de implementación:** se actualizarán con la versión final del proyecto.  
**Línea exacta:** pendiente de actualizar cuando se cierre el código.