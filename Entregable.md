# Entregable #1 – Arquitectura MVC

## 1. Logo del equipo

<img width="1254" height="1254" alt="ChatGPT Image 22 sept 2026, 11_55_41" src="https://github.com/user-attachments/assets/a0006de2-2e7b-48ec-a6b3-9068ff04e3ac" />


## 2. Modelo verbal definitivo

Tienda Relojes es una aplicación web orientada a la consulta y compra de relojes. El sistema permite a cualquier visitante explorar el catálogo de relojes disponibles, consultar la información detallada de cada producto y realizar búsquedas por nombre, marca o descripción. Además, presenta en la página principal los relojes añadidos más recientemente al catálogo.

Los usuarios pueden registrarse e iniciar sesión para acceder a funcionalidades personalizadas. Una vez autenticados, pueden guardar relojes en una lista de deseados, añadir productos al carrito de compras indicando la cantidad deseada, consultar el contenido y valor total del carrito, retirar productos o vaciarlo completamente. El sistema controla la disponibilidad de los productos para evitar agregar o comprar cantidades superiores al stock disponible.

El proceso de compra permite al usuario finalizar su carrito y generar un pedido con los relojes seleccionados, sus cantidades, precios y valor total. Al confirmar la compra, el sistema registra el pedido, descuenta automáticamente del inventario las unidades adquiridas y vacía el carrito. Finalmente, el usuario puede consultar el detalle del pedido generado.

Los actores actuales del sistema son el visitante y el usuario registrado. El visitante puede navegar por el catálogo, buscar relojes, consultar sus detalles y crear una cuenta o iniciar sesión. El usuario registrado tiene, además, acceso a su lista de deseados, carrito de compras y proceso de generación de pedidos. La información del carrito, los productos deseados y los pedidos se mantiene asociada individualmente a cada usuario.

El alcance actual se concentra en la experiencia del cliente dentro de una tienda virtual de relojes. Incluye autenticación, consulta y búsqueda del catálogo, lista de deseados, carrito, validación de stock y generación de pedidos. Actualmente no incluye un panel de administración para gestionar el catálogo ni una integración con una pasarela de pagos externa, por lo que estas funcionalidades no forman parte del modelo presentado.

El principal beneficio de la aplicación es centralizar en una sola plataforma el proceso básico de exploración y compra de relojes, permitiendo que cada usuario mantenga sus productos de interés y su carrito de forma independiente, mientras el sistema controla la disponibilidad del inventario y registra de manera consistente las compras realizadas.

Para la sustentación, la idea central se puede resumir así: “Nuestra aplicación es una tienda virtual de relojes. Un visitante puede consultar y buscar productos, y al registrarse puede guardar favoritos, manejar su carrito y realizar una compra. Cuando compra, el sistema valida el stock, genera el pedido y descuenta las unidades del inventario.”

Un detalle importante para la entrega: no incluí “administrador”, CRUD de relojes, pagos en línea, filtros por precio/marca, historial general de pedidos ni otras funciones que sería razonable que tuviera un e-commerce, porque no aparecen implementadas actualmente en el proyecto. Esto evita que en la sustentación les pregunten por una funcionalidad que el código no tiene.

## 3. Diagrama de clases

[DIAGRAMA AQUÍ]

## 4. Diagrama de arquitectura MVC

[DIAGRAMA AQUÍ]