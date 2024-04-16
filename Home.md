## **Universidad Técnica Particular de Loja**
                                         "Programación Orientada a Objetos"

-Integrantes: Santiago Rosales, Valentina Samaniego, Daniel Ludeña, Fernando Muñoz, Maria Paula Guallo.

-Fecha:10/04/2024


**a).¿Qué es POO?**

"POO" es una abreviatura comúnmente utilizada para referirse a la "Programación Orientada a Objetos". Es un paradigma de programación que se basa en el concepto de "objetos", los cuales pueden contener datos, en forma de campos, y código, en forma de procedimientos conocidos como métodos. La programación orientada a objetos se centra en la organización de software en estructuras modulares y reutilizables, lo que puede facilitar el desarrollo y mantenimiento de grandes sistemas de software.


**b).¿Cuáles son los pilares fundamentales de POO?**
1. Encapsulación
2. Herencia
3. Polimorfismo
4. Abstracción


**c).¿Cuáles son las definiciones cada pilar fundamental de POO?**
1. Encapsulación:
La encapsulación se refiere a la ocultación de los detalles internos de un objeto. Esto significa que los usuarios del objeto no necesitan saber cómo funciona el objeto internamente, solo necesitan saber cómo interactuar con él.
La encapsulación se logra mediante el uso de modificadores de acceso, que controlan qué partes del código pueden acceder a las propiedades y métodos de un objeto.

2. Herencia:
La herencia es la capacidad de una clase de heredar las propiedades y métodos de otra clase. Esto permite crear clases más específicas a partir de clases más generales.
La herencia se utiliza para crear jerarquías de clases, donde cada clase hereda de una clase padre.

3. Polimorfismo:
El polimorfismo es la capacidad de un objeto de responder a diferentes mensajes de la misma manera. Esto significa que el mismo código puede usarse para trabajar con diferentes tipos de objetos.
El polimorfismo se logra mediante el uso de métodos virtuales, que son métodos que pueden tener diferentes implementaciones en diferentes clases.

4. Abstracción:
La abstracción es el proceso de identificar las características esenciales de un objeto y omitir los detalles irrelevantes. Esto permite crear clases más generales y reutilizables.
La abstracción se logra mediante el uso de interfaces, que son definiciones de métodos que no tienen implementaciones.


**d).¿Por qué los lenguajes orientados a objetos dan soporte a la POO?**

Los lenguajes orientados a objetos brindan soporte a la Programación Orientada a Objetos (POO) porque están diseñados específicamente para facilitar la implementación de los principios y conceptos fundamentales de la POO. Esto incluye la encapsulación, la herencia y el polimorfismo, que son pilares de la POO y permiten una organización y estructuración más eficiente y modular del código. Además, los lenguajes orientados a objetos proporcionan características como clases y objetos, que son herramientas clave para trabajar con paradigmas de programación orientada a objetos.

**e).¿En que contexto es apropiada aplicar cada una de los pilares fundamentales en la POO?**

1.Encapsulamiento:

-Contexto de seguridad: es utilizada para ocultar los detalles internos de un objeto y proteger sus datos de accesos no autorizados.

-Contexto de mantenibilidad: mantiene el código más organizado y legible, facilita la modificación y la evolución del código a lo largo del tiempo.

-Aplicación: Es apropiado aplicar la encapsulación cuando deseas proteger los datos de un objeto y asegurar que solo se pueda acceder a ellos a través de métodos específicos, lo que ayuda a mantener la integridad de los datos y facilita el mantenimiento del código.

2.Herencia:

-Contexto: Imagina que estás creando un sistema de gestión de empleados para una empresa.

-Ejemplo: Puedes tener una clase base llamada Empleado que contiene atributos y métodos comunes a todos los empleados, como nombre, apellido, calcularSalario(), etc. Luego, puedes crear clases derivadas como EmpleadoTiempoCompleto y EmpleadoTiempoParcial que hereden de la clase base Empleado. De esta manera, puedes reutilizar el código común a todos los empleados y, al mismo tiempo, agregar funcionalidades específicas para cada tipo de empleado.

3.Polimorfismo:

-Contexto: Supongamos que estás desarrollando un sistema de gestión de figuras geométricas.

-Ejemplo: Puedes tener una interfaz común llamada FiguraGeometrica con un método calcularArea(). Luego, puedes tener diferentes clases que implementan esta interfaz, como Rectangulo, Circulo y Triangulo. Cada una de estas clases implementa el método calcularArea() de manera diferente según la fórmula específica para esa figura geométrica. Cuando necesitas calcular el área de una figura en tu sistema, puedes tratar todas las figuras como objetos de tipo FiguraGeometrica, lo que te permite utilizar polimorfismo para invocar el método calcularArea() independientemente del tipo específico de figura.

4.Abstracción:

-Contexto: Imagina que estás desarrollando un sistema de gestión de biblioteca.

-Ejemplo: Puedes crear una clase abstracta llamada MaterialBibliografico que representa el concepto abstracto de cualquier material en la biblioteca, como libros, revistas, etc. Esta clase puede contener métodos abstractos como prestar() y devolver(). Luego, puedes tener clases concretas como Libro y Revista que hereden de esta clase abstracta y proporcionen implementaciones específicas para los métodos prestar() y devolver(). De esta manera, puedes abstraer el concepto común de material bibliográfico y proporcionar una interfaz consistente para interactuar con cualquier tipo de material en la biblioteca.

2. Describa y ejemplifique un caso donde aplicaría los 4 pilares de la POO

**Ejemplo 1**
![POO](https://res.cloudinary.com/desh0qt8f/image/upload/v1713225996/ng30ejo6k6jzwufeionh.png)