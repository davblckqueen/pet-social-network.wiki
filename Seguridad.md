Para este proyecto se plantea hacer uso de seguridad tanto para cada peticion a los APIs, como para la autentificacion de usuarios dentro de la plataforma.
Todo esto sera proveido por **AWS COGNITO**, ya que su User pool nos dejara hospedar a los usuarios y por cada sesion o peticion, nos brindara un _TOKEN_ que se renovara cada cierto tiempo definido en la consola de AWS, lo cual nos permitira asegurar los _endpoints_ por cada petición.

![](https://docs.aws.amazon.com/es_es/cognito/latest/developerguide/images/scenario-authentication-cup2.png)