### Lenguaje de programacion
Este proyecto se contruira utilizando **Javascript**, usando _**NodeJS**_ por sus paquetes que aportan librerias externas que facilitan el desarrollo de APIs, tanto REST como GraphQL, lo cual aportaria mucho más valor al proyecto.
### Componentes
Se plantea la creación de multiples servidores direccionados a cada area, especificamente para alivianar la carga de informacion en un solo servidor, y sea más sencillo de desarrollar y actualizar en equipos grandes o pequeños.

![Diagrama de componentes](https://github.com/davblckqueen/pet-social-network/blob/main/doc/Pet's%20Social%20Network-Components.png)
* **Identity SERVER:** Se enfoca en todo lo referente al manejo de usuarios, registro y accesos a la plataforma.
* **Pets SERVER:** Se enfoca en todo lo referente al manejo de mascotas, su historial alimenticio, su historico medico y sus propios detalles.
* **Veterinary SERVER:** Se enfoca en todo lo referente al manejo de clinicas veterinarias, historicos medicos y clientes.
* **Services SERVER:** Se enfoca en todo lo referente a tiendas y guarderias, productos y ventas.
* **Social GraphQL SERVER:** Se enfoca en todo lo referente a publicaciones, comentarios, reacciones y banners.
* **DM GraphQL SERVER:** Se enfoca en todo lo referente a mensajes directos, chats grupales y envio de informacion ecriptada.

Se manejan dos tipos de bases de datos, una documental (_noSQL_) para hospedar la informacion que se usara todo el tiempo dentro de las aplicaciones clientes y una base de datos basada en **grafos**, la cual es muy efeiciente en el manejo de datos muy dependientes de otros modelos de datos (ejemplo, usuarios con mensajes).
### Base de Datos
El modelo de base de datos estara enfoecado tambien en cada componente del proyecto, con la finalidad de que se entienda muy bien la relacion tanto dentro de cada componente, como su relacion entre estos.
#### Identity:
![Identity DB](https://github.com/davblckqueen/pet-social-network/blob/main/doc/Pet_s%20Social%20Network-Identity.png)
#### Pets
![PetsDB](https://github.com/davblckqueen/pet-social-network/blob/main/doc/Pet_s%20Social%20Network-Pets.png)
#### Services
![ServicesDB](https://github.com/davblckqueen/pet-social-network/blob/main/doc/Pet_s%20Social%20Network-Services.png)
#### Veterinary
![VeterinaryDB](https://github.com/davblckqueen/pet-social-network/blob/main/doc/Pet_s%20Social%20Network-Veterinary.png)
#### Social
![SocialDB](https://github.com/davblckqueen/pet-social-network/blob/main/doc/Pet_s%20Social%20Network-Social.png)
#### Direct Messaging
![DMDB](https://github.com/davblckqueen/pet-social-network/blob/main/doc/Pet_s%20Social%20Network-DM.png)