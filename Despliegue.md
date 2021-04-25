#### CI/CD
Se opta por el uso del Pipeline ofrecido en la plataforma AWS, con la finalidad de realizar despligues continuos y automatizados cada vez que se realize un cambio sobre el producto.

![CI/CD diagram](https://github.com/davblckqueen/pet-social-network/blob/main/doc/Pet's%20Social%20Network-CI_CD.png)

#### Montaje en la NUBE
Para montar toda la infraestructura hacemos uso de la nube de AWS, sobre la cuel dentro de una maquina virtual EC2 montaremos las aplicaciones API REST y en lambdas separadas dejaremos los servicios Sociales y de Mensajeria Directa

![AWS Diagram](https://github.com/davblckqueen/pet-social-network/blob/main/doc/Pet's%20Social%20Network-AWS%20arquitecture.png)