# Entregable #1 – Arquitectura MVC

## 1. Logo del equipo

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/a0006de2-2e7b-48ec-a6b3-9068ff04e3ac"
    alt="Logo del equipo"
    width="500"
  />
</p>

## 2. Modelo verbal definitivo

Sync es una aplicación web desarrollada en Laravel orientada a la consulta, gestión y compra de relojes. La plataforma cuenta con dos secciones principales: una dirigida al cliente de la tienda y otra destinada a la administración del sistema.

En la sección de usuario final, cualquier visitante puede explorar el catálogo de relojes disponibles, consultar la información detallada de cada producto y realizar búsquedas por nombre, marca o descripción. La página principal también permite visualizar productos recientemente incorporados al catálogo.

Los visitantes pueden registrarse e iniciar sesión para acceder a funcionalidades personalizadas. Una vez autenticados, los usuarios pueden guardar relojes en una lista de deseados, añadir productos al carrito indicando la cantidad requerida, consultar el contenido y valor total de su carrito, retirar productos y realizar el proceso de compra. Durante estas operaciones, el sistema valida la disponibilidad de los productos para evitar agregar o comprar cantidades superiores al inventario existente.

Al finalizar una compra, el sistema genera un pedido que almacena los productos seleccionados, sus cantidades, precios y valor total. La operación actualiza automáticamente el inventario descontando las unidades adquiridas, registra la compra asociada al usuario y vacía su carrito. Posteriormente, el usuario puede consultar la información del pedido generado.

La aplicación también cuenta con una sección de administración independiente, accesible únicamente por usuarios con permisos de administrador. Desde este panel se puede gestionar información del sistema mediante funcionalidades CRUD independientes de las vistas utilizadas por los clientes. En particular, el administrador podrá gestionar el catálogo de relojes y los usuarios del sistema, incluyendo operaciones de consulta, creación, modificación y eliminación o desactivación según corresponda.

Los principales actores del sistema son el visitante, el usuario registrado y el administrador. El visitante puede navegar por el catálogo, buscar productos, consultar sus detalles y registrarse o iniciar sesión. El usuario registrado dispone además de lista de deseados, carrito de compras y generación de pedidos. El administrador tiene acceso a un área restringida desde la cual puede gestionar la información necesaria para la operación de la tienda.

El alcance del proyecto comprende autenticación de usuarios, catálogo de relojes, búsqueda de productos, visualización de información detallada, lista de deseados, carrito de compras, control de inventario, generación de pedidos y administración de información mediante un panel exclusivo. La aplicación utiliza una base de datos MySQL para mantener de manera persistente la información de usuarios, productos, inventario y pedidos.

El proyecto no contempla una integración real con una pasarela de pagos externa, por lo que el proceso académico de compra se concentra en la generación del pedido y la actualización correspondiente del inventario.

El principal beneficio de Sync es centralizar en una sola aplicación el proceso básico de operación de una tienda virtual de relojes, proporcionando una experiencia diferenciada para clientes y administradores. Los clientes pueden explorar productos y gestionar sus compras de manera individual, mientras que los administradores cuentan con herramientas específicas para mantener actualizada la información de la tienda.

## 3. Diagrama de clases

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/cb2ed156-9576-45e8-8cef-bab59b1fe091"
    alt="Diagrama de clases"
    width="1000"
  />
</p>

## 4. Diagrama de arquitectura MVC

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/1e9b2e90-3936-45e8-b2e0-9dc31f8807d2"
    alt="Diagrama de arquitectura MVC"
    width="1000"
  />
</p>