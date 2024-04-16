## **Universidad Técnica Particular de Loja**
                                           "Programación Orientada a Objetos"

-Integrantes: Santiago Rosales, Valentina Samaniego, Daniel Ludeña, Fernando Muñoz, Maria Paula Guallo.

-Docente: Ing. Wayner Xavier Bustamante 

-Fecha:10/04/2024


* **Pregunta 1**

a) Realizar la búsqueda de información en las fuentes bibliográficas básicas y/o complementación del plan docente acerca de los pilares fundamentales de Programación Orientada a Objetos. Y tomar los siguientes insumos para la elaboración del organizador gráfico:  

-¿Qué es POO? 

-¿Cuáles son los pilares fundamentales de la POO? 

-¿Cuáles son las definiciones cada pilar fundamental de la POO? 

-¿Por qué los lenguajes orientados a objetos dan soporte a la POO?
 
-¿En qué contextos es apropiado aplicar cada uno de los pilares fundamentales de la POO? 

![](https://res.cloudinary.com/desh0qt8f/image/upload/v1713232640/vgfdjeyzw2oq27oyuaea.png)


* **Pregunta 2**

b) Describa y ejemplifique un caso donde aplicaría los 4 pilares de la POO.

                                                       **Sistema de reserva de vuelos**

-Encapsulación: En este sistema, cada vuelo podría ser representado como un objeto, con atributos como número de vuelo, aerolínea, origen, destino, hora de salida, hora de llegada, etc. Estos detalles estarían encapsulados dentro del objeto vuelo.

-Herencia: Podría tener clases base como Vuelo que contenga los atributos y métodos comunes a todos los vuelos. Luego, podrías tener clases derivadas como Vuelo1 y Vuelo2 que hereden de la clase base Vuelo, y agreguen atributos específicos y métodos relacionados con cada tipo de vuelo.

-Polimorfismo: Si podría realizar una interfaz Reserva, con un método realizarReserva() con diferentes clases que implementen esta interfaz, como ReservaVueloNacional y ReservaVueloInternacional, cada una con su propia implementación del método realizarReserva(). Esto te permitiría manejar reservas de vuelos nacionales e internacionales de manera uniforme a través de la interfaz común Reserva.

-Abstracción: Se podria abstraer el concepto de vuelo y reserva en clases base como Vuelo y Reserva, sin preocuparte por los detalles específicos de cada tipo de vuelo o reserva. Esto te permitiría proporcionar una interfaz consistente para interactuar con cualquier tipo de vuelo o reserva en el sistema, independientemente de sus características específicas.

![POO](https://res.cloudinary.com/desh0qt8f/image/upload/v1713225996/ng30ejo6k6jzwufeionh.png)