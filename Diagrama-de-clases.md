![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/2d648e97-5b1d-42a3-868a-0b66771b3fb1/GreenBnB_-_Class_Diagram.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210926%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210926T231822Z&X-Amz-Expires=86400&X-Amz-Signature=460755be092c48ecc17fa849a490e077605f5fdf780d3e150f2ef97242823d95&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22GreenBnB%2520-%2520Class%2520Diagram.jpg%22)

En este diagrama se encuentran representados las entidades de la que se componen el sistema y las relaciones entre las mismas. 
En cuanto a los usuarios (tanto clientes como proveedores), contarán con una "Sesión" la intención de esta es gestionar la autorización y el acceso a funcionalidades. 

En este diagrama no se encuentra una entidad "Carrito" como se especifica en otras secciones, esto es porque se representa como la relación entre un usuario e ítems. 

La entidad Order actúa como una factura que incluye al menos un ítem. Los clientes tienen una relación de 0 a muchos con respecto a Orders, esta funcionará como un historial de las compras que ha realizado, por parte de lo proveedores es un historial de los servicios que ha vendido. Esta relación se tomará en cuenta con el fin de que los usuarios no puedan realizar Reviews de Servicios a los que no han accedido. 

Las entidades Client y Supplier fueron construidas teniendo en cuenta las indicaciones dadas en el enunciado del proyecto. Por su parte, la entidad Service tiene como atributos la fecha de inicio y de fin del paseo. 



