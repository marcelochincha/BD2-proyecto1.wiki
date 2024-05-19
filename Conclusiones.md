### Resumen de Hallazgos
El proyecto ha demostrado que la elección de una estructura de datos adecuada puede tener un impacto significativo en el rendimiento de un sistema de gestión de bases de datos, especialmente en aplicaciones con un volumen alto de transacciones como las ventas minoristas en línea. A través del uso de tres técnicas de organización de archivos — AVL Files, ISAM, y Extendible Hashing — se logró abordar diferentes aspectos del manejo de datos:

AVL Files proveyeron un acceso balanceado y eficiente, ideal para operaciones que requieren una gran cantidad de inserciones y eliminaciones, mientras que,ISAM fue útil por su eficiencia en las búsquedas, especialmente en entornos donde las consultas son más frecuentes que las actualizaciones. Además el Extendible Hashing destacó en entornos dinámicos donde el tamaño de los datos puede cambiar significativamente, permitiendo una escalabilidad eficiente sin rehashing costoso.
Gracias a los resultados experimentales validaron la teoría de que cada técnica tiene sus fortalezas dependiendo de la naturaleza de las operaciones y los requisitos del sistema, como se reflejó en la variación de los tiempos de operación para las diferentes técnicas.

En el extendible hashing, la técnica utilizada para las operaciones de inserción y eliminación implica un límite en la profundidad global. Al alcanzar este límite, solo se permite el desbordamiento de los buckets. Esto significa que, cuando ocurren colisiones y se supera el número máximo de registros y se incrementa la profundidad local con pocos datos hace que sea costoso el relinkeo de los punteros durante el split en una inserción y el merge en una eliminación pero eso mejor a medida que aumentan los datos.

### Reflexiones Finales y Mejoras Futuras
El análisis realizado sugiere que no existe una única solución óptima para todos los escenarios en la gestión de bases de datos. Cada técnica tiene particularidades que la hacen más adecuada para ciertos tipos de operaciones y menos para otras. Por lo tanto, la elección debe basarse en una comprensión detallada de los patrones de acceso a los datos y los requisitos específicos del sistema.

### Posibles Mejoras:

- **Implementación de Cachés**: Implementar mecanismos de caché inteligentes podría reducir significativamente los tiempos de acceso a datos, especialmente para ISAM y Extendible Hashing donde las operaciones pueden beneficiarse de un rápido acceso a los datos recientemente utilizados.
  
- **Optimización de Algoritmos de Balanceo en AVL**: Mejorar los algoritmos de rotación y balanceo en los AVL Files podría ofrecer mejoras en el rendimiento de inserción y eliminación.

- **Optimización de "Range_search" en ISAM**: Mejorar el algoritmo de búsqueda por rango en la estructura del ISAM, para que de esta manera sea mucho más efectivo, ya que el algoritmo actual utiliza una función sencilla.
  
- **Híbridos de Estructuras de Datos**: Experimentar con estructuras híbridas que combinen las fortalezas de los diferentes métodos puede ofrecer un equilibrio entre eficiencia en la inserción, eliminación y búsqueda.
  
- **Ajustes Dinámicos en Extendible Hashing**: Optimizar el proceso de división y fusión de buckets para adaptarse mejor a los patrones cambiantes de carga de datos.

- **Incremento Dinámico de la Profundidad Global**: Permitir que la profundidad global se incremente dinámicamente en lugar de tener un límite fijo. Esto reduce la frecuencia de desbordamientos de buckets, distribuye mejor los registros y evita relinkear todos los indices, (aunque la implementación de ello es más complicada). 