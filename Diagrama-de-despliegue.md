![](https://drive.google.com/uc?id=1x2nHh0bKa0ibo2Ay4M2bxWBLl2hXMMs7)

En este diagrama se representa la forma en la que es desplegado nuestro sistema. 

* Client Server: representa los dispositivos que van a hacer uso de las funcionalidades que provee el sistema. Es un cliente capaz de realizar consultas a través de HTTP/REST
* Eureka Server: corresponde a nuestro balanceador de carga para los microservicios que conforman el sistema. Este recibe las peticiones del Client Server y se encarga de distribuir la carga según el servicio que se desea consultar en las instancias del mismo.
* Billing Server: microservicio dedicado a procesar las solicitudes realizadas con respecto al historial de compras/ventas de los usuarios, y la integración con el intermediario que provee la pasarela de pagos.
* Users Server: microservicio que se encarga de atender las solicitudes realizadas con respecto a la sesión/autorización tanto para los usuarios cliente como para los proveedores.
* Services server: microservicio que responde a las peticiones de gestión de los servicios y sus propiedades. En este se encuentra un servicio de tipo SOAP que va a realizar la conexión con la base de datos correspondiente a los servicios, y este es a su vez consumido por un servicio de tipo REST que recibe las peticiones de los usuarios y actúa como un Wrapper para las funcionalidades que ofrece el servicio SOAP.

En cuanto a las bases de datos estamos utilizando una instancia cloud de MongoDB, por cada microservicio se tiene una colección dedicada a almacenar los datos pertinentes del mismo.