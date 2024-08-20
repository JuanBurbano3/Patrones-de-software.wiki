Taller patrón singleton. 
~Juan José Burbano Bolaños. 

En este caso, implementé el patrón singleton en un logger. Un objeto que envía loggs a la consola. 


Lo primero que hice fue crear una clase que se llama "Logger", y esta clase está diseñada, de manera que solo se pueda crear una instancia del objeto. Primero, hice el constructor de la clase que vendría siendo de la siguiente manera: 
![Captura de pantalla 2024-08-19 193749](https://github.com/user-attachments/assets/47b8a686-c801-4a77-a5bf-c54803982130)

Lo que hice para que no se pueda crear más de una instancia, fue poner el método privado. Al hacer eso, en otra clase ya no se puede crear un logger, porque ya no se tiene acceso al constructor. 

Lo segundo que hice fue crear una variable estática, que es constante y se va a mantener igual. Esa variable es del mismo tipo Logger, y se llama logg. Por el momento es nula, no está declarada. 

Después, creé otro método, con getInstance. Lo que hace el getInstance, es regresar un objeto de tipo log, pero va a regresar una instancia única del objeto. Esa instancia se va a estar guardando en  _**private static Logger log;**_
Esta es la forma en la que se asegura de que solo exista una instancia, y no se puedan crear más instancias del objeto, y lo implementé en el método getInstance así: 

![Captura de pantalla 2024-08-19 195312](https://github.com/user-attachments/assets/fd546700-a83c-4685-91bb-ea9eded16331)

Utilicé un if para revisar si el logg es nulo, si el logg es nulo, quiere decir que todavía no se ha instanciado, así, se que lo tengo que crear. Entonces, si el logg ya está instanciado no se va a crear ninguna instancia, sino que se va a utilizar la misma que se creó previamente, y lo regreso (return) para poderlo usar. 

Entonces, la forma en la que se accede a esa instancia, no es creando un Logger desde otra clase, sino de la siguiente forma: 
![Captura de pantalla 2024-08-19 200323](https://github.com/user-attachments/assets/5c3ed39f-2f69-4fd4-b3ba-f55a099edb53)

Y esto directamente me va a regresar un objeto de tipo Logger para guardarlo en una variable. Y ya con eso, podemos a acceder a métodos del objeto. Entonces, por ejemplo, puedo decir que recibí un mensaje, y que se puede imprimir en consola con un Sout. 

![Captura de pantalla 2024-08-19 200737](https://github.com/user-attachments/assets/8fedb39e-35dc-4fb1-bb4a-4c0253bac643)

Seguido, puedo crear un log:


![Captura de pantalla 2024-08-19 201017](https://github.com/user-attachments/assets/493f6a66-ae2e-4cfb-8834-f370b438bf54)

Si ejecuto el programa, vamos a ver en consola el "Hello world", que se está ejecutando a través de un método que tiene la instancia del log. 

![Captura de pantalla 2024-08-19 201752](https://github.com/user-attachments/assets/5c3cb801-88d5-47c3-a4c5-4926883036af)


Ahora, para demostrar que efectivamente eso se encuentra en una sola instancia, y que no existe más de una, se puede hacer lo siguiente: 
Creé otra variable de logger:

![Captura de pantalla 2024-08-19 202227](https://github.com/user-attachments/assets/842ed1b4-f590-494b-9acd-9145fae23384)

El logger 1 y 2, hacen referencia al mismo objeto, la misma instancia. Creé getters y setters para encapsular algunas variables, creé una variable privada de tipo string: 

![Captura de pantalla 2024-08-19 203140](https://github.com/user-attachments/assets/9e0049a2-0f7e-41cf-a245-38d5dab270d8)


La variable value, es nula, no tiene valor. Hice un setter, con un mensaje, y básicamente el valor,  va a ser igual al mensaje que yo coloque. Posteriormente, creé el getter, y simplemente me va a retornar el valor de la instancia. 

![Captura de pantalla 2024-08-19 203435](https://github.com/user-attachments/assets/e69a4fc0-8c59-4605-a83e-d1a64098baa8)


Una vez hecho esto, hice el setValue en el logger número 1, y luego imprimí el valor del logger número 2. Al usar el patrón singleton, el logger 1 y 2, son referencia a la misma instancia del objeto, el setValue del logger número uno, afecta directamente al logger número 2, porque es el mismo objeto.

 
![Captura de pantalla 2024-08-19 203953](https://github.com/user-attachments/assets/6bfdf769-0913-458f-86b9-05150c6d119d)

Si ejecuto el código:

![Captura de pantalla 2024-08-19 204122](https://github.com/user-attachments/assets/dbdc563b-0251-4023-b21b-73515e1c335d)



Adjunto capturas de pantalla del script completo: 

![Captura de pantalla 2024-08-19 134612](https://github.com/user-attachments/assets/6afba42b-7505-43f5-8259-27f2cf2a5d92)
![Captura de pantalla 2024-08-19 134659](https://github.com/user-attachments/assets/869966b0-26f7-42ee-ab41-4173d82883f6)










