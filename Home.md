**TRABAJO CONSULTA PROGRAMACION FUNCIONAL Y REACTIVA**

![image](https://github.com/JoseDavid-gif/PROGRAMACIONFR/assets/116086797/2a6c497f-1e62-43cd-95df-180d204e5fca)

NOMBRE: Jose David Caraguay Armijos
1. MANIFIESTO REACTIVO
2. REALICE UNA CONSULTA SOBRE LA PROGRAMACION REACTIVA

**3. PATRON OBSERVER**

![image](https://github.com/JoseDavid-gif/PROGRAMACIONFR/assets/116086797/c591a45e-e12a-4f73-bc86-a2500d6cf6e5)


El patrón Observer es un patrón de diseño de software que se utiliza en programación reactiva para establecer una relación de dependencia uno a muchos entre objetos, de modo que cuando un objeto cambia su estado, todos sus dependientes son notificados y actualizados automáticamente. Este patrón es fundamental en la programación reactiva y se utiliza ampliamente en el desarrollo de sistemas que necesitan reaccionar a cambios en tiempo real también se puede decir que es un patrón de diseño en el que hay dos tipos de objetos: observadores y sujetos observables. Un observador es un objeto que observa los cambios de uno o más sujetos; un sujeto es un objeto que mantiene una lista de sus observadores y les notifica automáticamente cuando cambia de estado.

Los componentes del Patrón Observer son los siguientes:

**IObservable: **

-Interface que deben de implementar todos los objetos que quieren ser observados, en ella se definen los métodos mínimos que se deben implementar. 
-Mantiene una lista de observadores y proporciona métodos para agregar, eliminar y notificar observadores. 

**ConcreteObservable**

-Clase que desea ser observada, ésta implementa IObservable y debe implementar sus métodos. 
- Los observadores registran su interés en el sujeto llamando a métodos proporcionados por el sujeto para registrarse y desregistrarse. 

**IObserver**

-Interfaces que deben implementar todos los objetos que desean observar los cambios de IObservable. 
- Implementa las operaciones específicas del dominio relacionadas con la gestión de observadores.

**ConcreteObserver**

-Clase concreta que está atenta de los cambios de IObserver, esta clase hereda de IObserver y debe de implementar sus métodos.
- Almacena una referencia al sujeto si necesita consultar detalles adicionales al recibir una notificación.



**4. VENTAJAS/DESVENTAJAS**

**VENTAJAS**

-Mejora la escalabilidad: La programación reactiva aprovecha los recursos de forma eficiente y puede escalar fácilmente para manejar un gran número de solicitudes.
 
-Alta disponibilidad: La programación reactiva se diseña para asegurar que los sistemas estén disponibles durante los períodos de alta demanda. 

-Mejora la eficiencia: La programación reactiva se diseña de tal manera que no se desperdicien recursos. Esto mejora la eficiencia y reduce los costos de computación. 

-Simplifica la programación de aplicaciones concurrentes: La programación reactiva simplifica la creación de aplicaciones concurrentes, lo que permite a los desarrolladores centrarse en la lógica de negocios en lugar de administrar los hilos. 

-Mejora el rendimiento: La programación reactiva se diseña para minimizar el tiempo de respuesta y mejorar el rendimiento de la aplicación. Esto permite que la aplicación responda rápidamente a las solicitudes del usuario.

**DESVENTAJAS**

-Depuración Más Complicada: En algunos casos, la depuración de sistemas reactivos puede ser más complicada debido a la naturaleza asincrónica y a la propagación de eventos.
 
-Posible Sobrecarga: En algunos casos, la introducción de una arquitectura reactiva puede resultar en un código más complejo y, en ciertos contextos, puede haber una sobrecarga de abstracción.

-Posible Problema de Recursos: En sistemas mal diseñados, especialmente cuando se trata de grandes flujos de eventos, podría haber problemas de consumo excesivo de recursos.

-Mayor curva de aprendizaje: Debido a la mayor complejidad de la programación reactiva, también hay una mayor curva de aprendizaje para los desarrolladores. Esto significa que los desarrolladores pueden necesitar pasar más tiempo aprendiendo y practicando los conceptos básicos antes de poder comenzar a escribir código. 

-Falta de soporte: Debido a que la programación reactiva es relativamente nueva, todavía hay una falta de soporte en comparación con otras formas de programación más establecidas. Esto significa que los desarrolladores pueden tener dificultades para encontrar una amplia gama de documentación y recursos útiles si necesitan ayuda para construir aplicaciones con programación reactiva.

**5. FRAMEWORKS REACTIVOS**


**6. OPERADORES**





**7. ELABORE UN EJEMPLO **

**BIBLIOGRAFIA:**

-Goette, E. (s/f). Emanuel Goette, alias Crespo. Blogspot.com. Recuperado el 15 de enero de 2024, de https://emanuelpeg.blogspot.com/2021/09/el-patron-observador-en-la-programacion.html

-Programación Reactiva: Ventajas y Desventajas. (2022, diciembre 14). Radio Michi. https://radiomichi.com/programacion-reactiva-ventajas-y-desventa/






