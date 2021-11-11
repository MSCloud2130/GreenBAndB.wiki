![](https://www.dropbox.com/s/dsd4bup6z69et5e/GreenBnB%2520-%2520Class%2520Diagram.jpg?dl=0)

En este diagrama se encuentran representados las entidades de la que se componen el sistema y las relaciones entre las mismas. 
En cuanto a los usuarios (tanto clientes como proveedores), contarán con una "Sesión" la intención de esta es gestionar la autorización y el acceso a funcionalidades. 

En este diagrama no se encuentra una entidad "Carrito" como se especifica en otras secciones, esto es porque se representa como la relación entre un usuario e ítems. 

La entidad Order actúa como una factura que incluye al menos un ítem. Los clientes tienen una relación de 0 a muchos con respecto a Orders, esta funcionará como un historial de las compras que ha realizado, por parte de lo proveedores es un historial de los servicios que ha vendido. Esta relación se tomará en cuenta con el fin de que los usuarios no puedan realizar Reviews de Servicios a los que no han accedido. 

Las entidades Client y Supplier fueron construidas teniendo en cuenta las indicaciones dadas en el enunciado del proyecto. Por su parte, la entidad Service tiene como atributos la fecha de inicio y de fin del paseo. 



