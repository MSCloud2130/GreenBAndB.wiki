![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c3fbfaa7-773a-4163-9bdc-3757c8c47d7e/GreenBnB_-_Use_Case_Diagram.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210926%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210926T232012Z&X-Amz-Expires=86400&X-Amz-Signature=df9ed45a814519ddbd6032e67cded0a9a9219fb444201bf8e1fb579e1c5cf70d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22GreenBnB%2520-%2520Use%2520Case%2520Diagram.jpg%22)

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

