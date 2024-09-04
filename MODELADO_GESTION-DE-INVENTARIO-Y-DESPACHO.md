**Caso Práctico: Sistema de Gestión de Inventarios y Despachos**
**Contexto**
Una empresa de distribución de productos electrónicos gestiona un almacén central desde donde se despachan productos a distintas tiendas minoristas. La empresa necesita un sistema para gestionar su inventario y los despachos de productos de manera eficiente, asegurando que los niveles de stock se mantengan dentro de los parámetros adecuados y que los despachos se realicen a tiempo.

**Requerimientos del Sistema**

**Productos y Proveedores**

La empresa gestiona un catálogo de productos electrónicos que se almacenan en su almacén central.
Cada producto tiene un proveedor específico.
Se debe llevar un control del stock disponible en el almacén.

**Órdenes de Compra**

La empresa realiza órdenes de compra a sus proveedores para reabastecer el stock.
Cada orden de compra debe registrar la fecha de pedido, fecha de entrega esperada, y los productos solicitados con sus respectivas cantidades.

**Despachos**

Cuando una tienda minorista solicita productos, se genera una orden de despacho.
La orden de despacho debe registrar la tienda solicitante, los productos solicitados, las cantidades, la fecha del pedido y la fecha de envío.
Los productos despachados deben ser descontados del stock del almacén.

**Tiendas**

La empresa tiene varias tiendas minoristas que solicitan productos del almacén central.
Es necesario llevar un registro de cada tienda con su ubicación y los productos que ha solicitado en el pasado.


**Tareas Prácticas**

**Creación de Tablas:** Define las tablas en una base de datos relacional según el diagrama ER.

**Poblar la Base de Datos:** Inserta datos ficticios para productos, proveedores, tiendas, órdenes de compra y despacho.

**Consultas SQL:**

Consulta 1: Obtener el stock disponible de todos los productos.

Consulta 2: Listar las órdenes de despacho pendientes de envío.

Consulta 3: Calcular el valor total de una orden de compra específica.

Consulta 4: Listar las tiendas que han realizado más pedidos.