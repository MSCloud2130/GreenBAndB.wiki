![](https://drive.google.com/uc?id=12jHXmcLbXXfQ4FlBCPu__KKe1HGcg5mn)

Este diagrama tiene objetivo representar las funcionalidades a las que tienen acceso los actores que van a interactuar con nuestro sistema. 
Identificamos 3 actores en nuestro sistema:
* Cliente: usuario que compra los servicios publicados
* Proveedor: usuario que ofrece los servicios
* Payment Intermediary: sistema intermedio que nos permite integración con pasarelas de pago

Los casos de uso:
* Crear perfil: funcionalidad que permite tanto a clientes como proveedores crear una cuenta que les permite acceder a las demás funcionalidades del sistema
* Crear sesión: ocurre cuando los usuarios utilizan sus credenciales para autenticarse en el sistema
* Publicar servicio: funcionalidad que permite a los proveedores ofrecer sus Servicios en el marketplace 
* Consultar servicios: funcionalidad que permite a los clientes visualizar los servicios publicados por los proveedores
* Buscar servicios: funcionalidad que permite a los clientes visualizar los servicios que cumplen con una condición, por ejemplo el nombre, la fecha, la categoría.
* Ver detalle servicio: funcionalidad que permite a los clientes visualizar los atributos de cada servicio, incluyendo las reviews que se han realizado a este, y las preguntas que otros usuarios han posteado
* Consultar órdenes: representa la funcionalidad de acceder a los historiales de compras/ventas
* Gestionar carrito: funcionalidad que permite a los clientes indicar que se desea hacer la compra de servicios ofrecidos, así como eliminarlos y modificar la cantidad
* Pagar: una vez el cliente desea acceder a un servicio se realiza la integración con las pasarelas de pago para que el proveedor pueda visualizar que su servicio ha sido comprado
* Calificar servicio: funcionalidad que permite a los clientes transmitir su opinión sobre el paseo, para que otros clientes puedan visualizar la valoración que se ha dado a un servicio

