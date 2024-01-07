TRABAJO CONSULTA PROGRAMACION FUNCIONAL Y REACTIVA
NOMBRE: Jose David Caraguay Armijos
1. MANIFIESTO REACTIVO
2. REALICE UNA CONSULTA SOBRE LA PROGRAMACION REACTIVA
3. PATRON OBSERVER

El patrón de diseño Observer, Observer Pattern o patrón observador es uno de los patrones de diseño de software más populares. Esta herramienta ofrece la posibilidad de definir una dependencia uno a uno entre dos o más objetos para transmitir todos los cambios de un objeto concreto de la forma más sencilla y rápida posible. Para conseguirlo, puede registrarse en un objeto (observado) cualquier otro objeto, que funcionará como observador. El primer objeto, también llamado sujeto, informa a los observadores registrados cada vez que es modificado.

4. VENTAJAS/DESVENTAJAS

-VENTAJAS
1.La principal ventaja es que proporciona un diseño ligeramente acoplado entre los objetos que interactúan. Esto quiere decir que los objetos no conocen mucho del otro. El observado sólo conoce la interfaz que implementan los observadores, para agregar o quitar observadores no hay que modificar al observado y ambas clases pueden utilizarse de manera independiente (observado y observador).
2.Los observadores son notificados automáticamente cuando el estado del sujeto cambia. Esto facilita la actualización y sincronización de múltiples componentes en respuesta a cambios en el estado del sujeto.

-DESVENTAJAS
1.La fuga de memoria es gran y capaz que única desventaja. Esto se debe a que para agregar o quitar observadores se tiene que hacer de manera explícita. Aunque no se utilicen más los observadores sigue quedando la referencia para notificarlo y esto hace que el recolector de basura no lo elimine.
2.Pueden surgir problemas de sincronización si los observadores están mal gestionados. Por ejemplo, si un observador está en medio de una operación cuando se notifica un cambio de estado, esto podría causar comportamientos inesperados.
5. FRAMEWORKS REACTIVOS
6. OPERADORES
7. ELABORE UN EJEMPLO 

BIBLIOGRAFIA:
-Patrón Observer: ¿en qué consiste este patrón de diseño? (2020, octubre 19). IONOS Digital Guide; IONOS. https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/que-es-el-patron-observer/



