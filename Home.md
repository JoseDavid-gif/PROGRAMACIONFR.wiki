**TRABAJO CONSULTA PROGRAMACION FUNCIONAL Y REACTIVA**

![image](https://github.com/JoseDavid-gif/PROGRAMACIONFR/assets/116086797/2a6c497f-1e62-43cd-95df-180d204e5fca)

NOMBRE: Jose David Caraguay Armijos
1. MANIFIESTO REACTIVO
2. REALICE UNA CONSULTA SOBRE LA PROGRAMACION REACTIVA

**3. PATRON OBSERVER**

El patrón de diseño Observer, Observer Pattern o patrón observador es uno de los patrones de diseño de software más populares. Esta herramienta ofrece la posibilidad de definir una dependencia uno a uno entre dos o más objetos para transmitir todos los cambios de un objeto concreto de la forma más sencilla y rápida posible. Para conseguirlo, puede registrarse en un objeto (observado) cualquier otro objeto, que funcionará como observador. El primer objeto, también llamado sujeto, informa a los observadores registrados cada vez que es modificado. El patrón Observer trabaja con dos tipos de actores: por un lado, el sujeto, es decir, el objeto cuyo estado quiere vigilarse a largo plazo. Por otro lado, están los objetos observadores, que han de ser informados de cualquier cambio en el sujeto.

**4. VENTAJAS/DESVENTAJAS**

-VENTAJAS
1.La principal ventaja es que proporciona un diseño ligeramente acoplado entre los objetos que interactúan. Esto quiere decir que los objetos no conocen mucho del otro. El observado sólo conoce la interfaz que implementan los observadores, para agregar o quitar observadores no hay que modificar al observado y ambas clases pueden utilizarse de manera independiente (observado y observador).

2.Los observadores son notificados automáticamente cuando el estado del sujeto cambia. Esto facilita la actualización y sincronización de múltiples componentes en respuesta a cambios en el estado del sujeto.

-DESVENTAJAS
1.La fuga de memoria es gran y capaz que única desventaja. Esto se debe a que para agregar o quitar observadores se tiene que hacer de manera explícita. Aunque no se utilicen más los observadores sigue quedando la referencia para notificarlo y esto hace que el recolector de basura no lo elimine.

2.Pueden surgir problemas de sincronización si los observadores están mal gestionados. Por ejemplo, si un observador está en medio de una operación cuando se notifica un cambio de estado, esto podría causar comportamientos inesperados.

**5. FRAMEWORKS REACTIVOS**

Los frameworks reactivos son herramientas de desarrollo de software que se centran en la programación reactiva, un paradigma de programación que se basa en el flujo de datos asíncrono y la propagación automática de cambios

Caracteristicas de los frameworks reactivos

-Asincronía: Manejan eventos y cambios de manera asíncrona.

-Flujo de Datos: Permiten el flujo de datos de manera eficiente.

-Manejo de Eventos: Proporcionan mecanismos para manejar eventos de forma sencilla.

-Declarativo: Se enfocan en declarar cómo deben comportarse los programas en lugar de especificar paso a paso el flujo de control.

**6. OPERADORES**

En programación funcional y reactiva, los operadores son funciones especializadas que se utilizan para manipular y transformar datos de manera declarativa. Estos operadores permiten realizar operaciones sobre colecciones de datos de una manera funcional y expresiva. Aplica una función a cada elemento de una colección, generando una nueva colección con los resultados. Es útil para transformar cada elemento de una colección según una regla especificada. Algunos ejemplos de operadores son: Map, Filter, Reduce, FlatMap



**7. ELABORE UN EJEMPLO **

**BIBLIOGRAFIA:**

-Patrón Observer: ¿en qué consiste este patrón de diseño? (2020, octubre 19). IONOS Digital Guide; IONOS. https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/que-es-el-patron-observer/

-Ortega Mateo, E. (2020, marzo 27). Patrón de comportamiento - Observer. Somos PNT - Desarrollamos Software. https://somospnt.com/blog/155-patron-de-comportamiento-observer

-Martin, M. (2023, junio 22). SolidJS: El Framework reactivo. Adictos al trabajo. https://www.adictosaltrabajo.com/2023/06/22/solidjs/







