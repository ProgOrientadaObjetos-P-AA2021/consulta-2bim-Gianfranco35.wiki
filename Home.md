# 1. Consulta a nivel de conceptos y ejemplos el uso de interfaces java

## Concepto
Una interfaz es sintácticamente similar a una clase abstracta, en la que puede especificar uno o más métodos que no tienen cuerpo. Esos métodos deben ser implementados por una clase para que se definan sus acciones.
Por lo tanto, una interfaz especifica qué se debe hacer, pero no cómo hacerlo. Una vez que se define una interfaz, cualquier cantidad de clases puede implementarla. Además, una clase puede implementar cualquier cantidad de interfaces.
Para implementar una interfaz, una clase debe proporcionar cuerpos para los métodos descritos por la interfaz. Cada clase es libre de determinar los detalles de su propia implementación. Dos clases pueden implementar la misma interfaz de diferentes maneras, pero cada clase aún admite el mismo conjunto de métodos. Por lo tanto, el código que tiene conocimiento de la interfaz puede usar objetos de cualquier clase, ya que la interfaz con esos objetos es la misma
## Ejemplo
### ![](https://cdn.discordapp.com/attachments/511027578744602624/865324198711787550/Captura.PNG)
# 2. Consultar a nivel de concepto y ejemplos la implementación del principio de interfaces segregation
## Concepto
El principio de segregación de interfaces nos ayuda a no obligar a ninguna clase a implementar métodos que no utiliza. Esto nos evitará problemas que nos pueden llevar a errores inesperados y a dependencias no deseadas. Además nos ayuda a reutilizar código de forma más inteligente. Las interfaces nos ayudan a desacoplar módulos entre sí. Esto es así porque si tenemos una interfaz que explica el comportamiento que el módulo espera para comunicarse con otros módulos, nosotros siempre podremos crear una clase que lo implemente de modo que cumpla las condiciones.
## Ejemplo 
Imagina que hay una aplicación sobre este blog en la que se persisten los artículos para poder leerlos offline. Para ello, he hecho una abstracción de la capa de persistencia mediante un protocolo llamado Database:

![](https://cdn.discordapp.com/attachments/511027578744602624/865327819160158208/1.PNG)

Ahora podría utilizar el objeto Database en el PostListViewController para mostrar una lista de artículos:

![](https://cdn.discordapp.com/attachments/511027578744602624/865327825061412874/2.PNG)

Suponiendo que la aplicación sobre el blog utiliza CoreData como motor de persistencia, lo único que tendríamos que hacer es que crear una implementación del protocolo Database que, por debajo, utilice CoreData e inyectar esta implementación en el PostListViewController a través de su método init.
