# Bienvenido a la wiki de Augmait4!
## ¿Qué es una wiki? y ¿Para que suele usarse?
- El término wiki alude al nombre que recibe una comunidad virtual, cuyas páginas son editadas directamente desde el navegador, donde los mismos usuarios crean, modifican, corrigen eliminan contenidos que, habitualmente, son compartidos por cualquier otro usuario. No tiene por qué ser necesariamente un sitio en la web.

## Diferencia entre memoria dinámica y estática en C. ¿Cuáles son las características de cada una? ¿En que casos se debe usar cada una?
- la memoria estática es más rápida y se utiliza para datos fijos, mientras que la memoria dinámica es más flexible y se utiliza para estructuras de datos cuyo tamaño puede cambiar durante la ejecución.
1. Memoria Estática:
* Características:
  * Asignada en tiempo de compilación antes de que el programa se ejecute.
  * Tamaño fijo y predeterminado.
  * Se almacena en el segmento de la pila.
  * Eficiente en términos de velocidad y uso de memoria.
  * No se puede cambiar de tamaño durante la ejecución.
* Casos de Uso:
  * Variables globales y estáticas.
  * Cachés y registros de CPU.
  * Datos que no cambian durante la ejecución.
2. Memoria Dinámica:
* Características:
  * Asignada en tiempo de ejecución utilizando funciones como malloc(), calloc(), realloc() y liberada con free().
  * Tamaño flexible y ajustable según las necesidades del programa.
  * Se almacena en el segmento del montón (heap).
  * Menos eficiente en términos de velocidad y uso de memoria debido a la sobrecarga de gestión.
  * Esencial para estructuras de datos cuyo tamaño se determina en tiempo de ejecución.
* Casos de Uso:
  * Arreglos dinámicos (vectores, listas enlazadas, árboles, etc.).
  * Matrices cuyo tamaño no se conoce de antemano.
  * Almacenamiento temporal de datos durante la ejecución.