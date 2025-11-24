Denominaciones:

- Computación evolutiva: habla de los algoritmos genéticos/evolutivos.
- Inteligencia de colonias.
- Inteligencia de enjambres.
- Inteligencia colaborativa.
- Inteligencia social.

Algunas características generales de los modelos de inteligencia colectiva son:
- La **auto-organización**: por ejemplo en SOM la topología se formaba por la capacidad de auto-organización del modelo, no porque nosotros la "implantemos".
- **Estigmergía**: "colaboración a través del medio físico".
- **Comportamiento emergente**: es un comportamiento que no definimos de antemano, sino que surge (emerge) de la interacción de los agentes. Es crucial para la inteligencia distribuida (la inteligencia no se acumula en un individuo, sino en todos) y la robustez (si se muere un individuo, no muere todo el sistema).
- **Fuerte interacción local**: los individuos cercanos interaccionan más fuertemente con los vecinos cercanos (cercanía puede variar en definición).
- **Organización social** altamente estructurada.
- **Colaboración** versus **competencia**
- Componentes **estocásticas**: aparecen muchos elementos aleatorios.
- **Bio-inspiración**: ejemplos
	- Bandadas de pájaros
	- Colonias de hormigas
	- Paneles/enjambres de abejas
	- Cardúmenes de peces
	- Rebaños de ovejas
	- Manadas de predadores

Algunos algoritmos:
- Algoritmos evolutivos
- Colonias de hormigas
- Enjambre de partículas
- Difusión estocástica
- Formación de ríos
- Búsqueda gravitacional
- Sistema inmune artificial
- Algoritmos meméticos
- otros...

Algunas aplicaciones:
- **Optimización**: aproximación de funciones, para entrenar, estimación, identificación, planificación
- **Búsqueda**, ruteo.
- Agrupamiento no supervisado, **clasificación**.

# Introducción

## Autómatas

Es una estructura con **entradas** $X$, **salidas** $Y$, un **conjunto de estado** $E$ y un **conjunto de reglas** $D$ (que permiten cambiar de estados).

$$
A= < X,Y,E,D >
$$

Existe una extensión de esta estructura que nos permite definir una función $y = \lambda(x, E)$, que a partir de una entrada $x$ y el estado $E$ del autómata, obtenemos la salida del autómata.

Existen otros casos en los que la salida es simplemente la salida es el estado actual o ni siquiera hay salida.

Reglas de transición:

- Determinísticas: se evalúa un número, un rango, etc. y permite la transición.
- Probabilísticas: al estar en un estado, hay una probabilidad de transicionar a un estado u otro.

### Autómatas celulares

Son una estructura con un **conjunto de autómatas** $A$, una **topología** $T$ (la forma en que se organizan) y una **conectividad** $C$ (cómo se conectan uno con otros).

$$
R = < A,T,C >
$$

Existen distintas topologías, como en los mapas autoorganizativos.  En una **topología** ($T$) triangular, cada autómata tendrá tres vecinos, en una cuadrada tendrán cuatro, en una hexagonal tendrán seis.

**Conectividad/acoplamiento**: definen qué autómata esta conectado con su vecino y hasta dónde llega esa conexión

- Tipos y tamaños de vecindades: Von Neumann (distancia manhattan), Moore (cuadradas), otras.
- Tipos de conexiones: Definen si las conexiones se dan en un sentido en particular y si en todos los sentidos son igual de fuertes.
	- Isotrópicas: todas las conexiones son iguales en todas las direcciones.
	- Anisotrópicas: hay una dirección preferencial en cada conexión.

## Agentes

Los agentes son un sistema en un ambiente que pueden realizar acciones y deben cumplir objetivos. Es una definición bastante amplia. Es todo aquello que percibe su ambiente mediante sensores y responde o actúa sobre el ambiente mediante efectores.
Todo agente debe poseer **autonomía**, o sea, poder:

- aprender de la experiencia
- modificar su comportamiento en tiempo de ejecución

Un **agente racional** es aquel que realiza acciones **correctas**.
Y un **agente racional ideal** es capaz de

- percibir
- conocer
- decidir
- actuar

Un **agente inteligente** ser

- proactivo (realiza acciones sin darle un requerimiento específico),
- reactivo (**reaccionar** a cambios en el ambiente), y tener
- habilidad social (**interactuar** con otros agentes).

### Sistemas multi-agente

Los sistemas multi-agente se destacan por la **cooperación**:

- por interacción
- por contratos
- por negociación

Además posee **racionalidad social** si

- puede realizar acciones que generan un beneficio a todos
- y ese beneficio es más grande que las pérdidas.

Para esto último podemos representar un poco más formalmente que

$$
\text{utilidad esperada} = f(\text{utilidad individual}) + f(\text{utilidad social})
$$

# Algoritmos genéticos

Se basan en las ideas de la evolución (tal como las plantea Darwin, no Lamarck), en donde quienes tienen más chance de reproducirse son quienes están mejor adaptados para el ambiente en donde viven. Estos al reproducirse crean a su vez variaciones de ellos mismos, que se supone que también estarán adaptados. A su vez, habrá pequeñas mutaciones (variaciones aleatorias) que podrán introducir nuevas características a la población que, en caso de resultar beneficiosas, lograrán transferir a su descendencia también.

Entonces un algoritmo que se puede implementar es el siguiente:
1. **Inicializar** la población: un conjunto de *potenciales* soluciones al problema (individuos). Esta inicialización es al azar.
2. **Evaluar** la población: evaluaremos la población con una *función de aptitud* para saber cuáles son los *mejores*.
3. **Iterar**: mientras la aptitud del mejor individuo sea menor a la requerida.
	1. Selección natural: elegir los progenitores de la próxima generación. Quienes mejor resuelven el problema (más aptos) deben tener más chances de ser elegidos, pero también debe haber probabilidad de elegir otros individuos menos aptos.
	2. Reproducción: combinamos el material genético de los progenitores para crear los nuevos individuos (hijos). Además, haremos algunas modificaciones (mutaciones) a ese material genético para que los hijos no salgan igual a los padres.
	3. Evaluar la población: volvemos a evaluar qué tan bien resuelven el problema los individuos de la población.

Entonces vemos que para este algoritmo necesitaremos:
- **Representación de los individuo**s: debemos poder codificar las soluciones (individuos) del problema. En nuestro caso lo haremos de forma binaria.
- **Función de aptitud**: cómo mediremos qué tan bueno es un individuo, un número que sea más alto para los mejores.
- **Mecanismo de selección**: cómo elegir los progenitores de la siguiente generación, teniendo en cuenta de que los mejores tengan más posibilidades, pero que puedan aparecer otros también.
- **Operadores de variación**: cómo cruzar el material genético y cómo hacer variaciones en el mismo.
- **Reproducción y reemplazo generacional**: esto puede ser reemplazando todos los individuos entre una generación y otra, o manteniendo algunos de los progenitores para que "convivan" con su descendencia.

## Representación

Los **genotipos** biológicos tienen nucleótidos, pero en nuestro caso usaremos bits (`0` y `1`). Por otro lado, los **fenotipos** (la expresión de los genotipos) biológicamente representan características como la forma de una hoja, etc., mientras que en nuestro caso será la solución al problema que queremos resolver (pesos, neuronas, etc.).

![genotipo fenotipo](https://github.com/user-attachments/assets/5f948a3d-3fe9-42ec-b3c3-8c5af18558dc)

Necesitamos también definir el proceso de decodificación para convertir del espacio del genotipo al dominio del fenotipo. La codificación no se usa normalmente, pero se puede definir también de ser necesario.

### Ejemplo: figuras en un lienzo

Si debemos recortar figuras de un lienzo de tela de manera de desperdiciar el menor espacio posible, encontrar una solución algorítmica exacta sería muy complejo. Para esto se puede usar un algoritmo evolutivo.
Tendremos muchos individuos, donde cada individuo tendrá un cromosoma (una cadena de 0's y 1's), y cada individuo representa una solución del problema. Una solución a este problema estaría representada como una lista indicando la posición de cada figura en la tela:

```
T 3 7 (triangulo en la posicion 3,7)
C 2 2 (circulo)
Q 5 1 (cuadrado)
```

El identificador de la figura podría representarse con dos bits

- `00`: triangulo
- `01`: circulo
- `10`: cuadrado

y cada coordenada podría expresarse en 4 bits, teniendo en total 10 bits por cada figura (identificador y dos coordenadas). Supongamos que hay que ubicar cuatro figuras, en ese caso tendremos que el cromosoma de cada individuo serán 40 bits.

## Función de aptitud

Esta función es la que medirá qué tan bien un individuo soluciona un problema. Y se requiere que cumpla ciertas características:

- Monotonicidad: la función puede ser lineal o no lineal, pero de ser monótonamente creciente. Cuanto mejor resuelve el problema, mayor aptitud.
- Precisión: una mala función de precisión me daría 2 valores distintos (bueno y malos, por ejemplo). Una buena función de aptitud debe tener buena granularidad y así poder distinguir individuos parecidos pero distintos
- Suavidad regulable: puede cumplirse como no, no es estrictamente necesaria. La idea es que, mediante un parámetro, pueda cambiar la suavidad de la función, como por ejemplo en la sigmoidea
- Penalización de la complejidad: queremos que ante dos soluciones válidas, se elija la más simple. En el caso de una red neuronal, querríamos la que tenga menos neuronas.

Algunos ejemplos de funciones de aptitud son:

- Promedios de error: en un clasificador podemos medir la tasa de aciertos, cuadrados medios, desviación media absoluta, error relativo medio, etc.
- Estadísticas: podemos usar la varianza, la esperanza, etc.
- Medidas de información: un poco más complejas, miden la cantidad de información de las soluciones, para medir la complejidad de la solución.
- Otras: correlaciones, distancias,... dependen del problema.

### Ejemplos

Para el caso de las figuras en la tela, podríamos tener una función

$$
f = - A_0 - A_1 - A_2
$$

donde

$$
\begin{align*}
	A_0&\text{: area de la tela sin usar}\\
	A_1&\text{: area donde las figuras se solaparon}\\
	A_2&\text{: area donde las figuras quedaron fuera de la tela}\\
\end{align*}
$$

y además podemos agregar coeficientes, dando mayor importancia a algunos términos por sobre otros.

Para el caso de un algoritmo que deba encontrar la mejor red neuronal para reconocer rostros, podríamos medir la cantidad de aciertos.

## Operadores genéticos

Estos elementos, a diferencia de los anteriores, no dependen tan fuertemente de la definición del problema, no suelen hacerse de forma particular para el problema. 

### Operadores de selección

Los métodos para seleccionar a los progenitores de la siguiente generación. Deben cumplir ciertas características
- Deben darle la posibilidad de ser elegidos a todos los individuos de la población.
- Deben darle más posibilidad a los individuos buenos.

#### Método de la ruleta

En una ruleta, cada individuo tendrá una porción proporcional a su aptitud (más aptitud, mayor porción), por lo que tendrán más posibilidades los mejores.
Este método tiene dos problemas:

- El mar de mediocres: si en una población hay un individuo muy bueno, y el resto (supongamos que muchísimos) son muy malos. Al girar la ruleta, el individuo muy bueno tendrá pocas posibilidades de ser elegido contra todos los individuos malos que, por su cantidad, están copando la ruleta.
- El mar de virtuosos: en otro caso, si tenemos individuos buenos pero con poca diferencia entre ellos (uno con 51.1, otro con 51.0, otro con 50.9, etc), lo que la ruleta terminará haciendo es, prácticamente, elegir al azar.

Estos dos problemas se resumen en que, si la distribución de la función de aptitud para la población es muy "picuda" (alta concentración de individuos en un valor), el método falla.

#### Método de ventanas

Este método
1. ordena los individuos de mayor a menor.
2. Toma una ventana con todos los individuos y toma uno al azar
3. Reduce la ventana y toma otro al azar
4. Repite *3* hasta tener todos los progenitores necesarios.

#### Método por competencia

Es un método simple. Elige dos individuos al azar, los hace competir y se queda con el mejor (el de mayor aptitud). 

### Operadores de variación

Son necesarios para cruzar los cromosomas de los progenitores para generar el de los hijos, y luego mutar levemente el de los hijos.
La idea de *cruzar* es intentar que se combinen las mejores partes de los mejores individuos, dando un mejor individuo.
En cambio, la función de la *mutación* es la de aumentar la diversidad y lograr explorar zonas más alejadas del espacio de soluciones. Si nos quedamos siempre en una zona correspondiente a los mismos progenitores, podemos perdernos soluciones mejores.

#### Mutación

Para la **mutación**, simplemente tomaremos un bit al azar y lo cambiaremos (de 0 a 1 o de 1 a 0). En caso de haber una tasa de mutación, hay que saber si es una tasa a nivel de individuos, de cromosomas o de genes.
Por ejemplo: con una tasa de mutación del 10%, 100 individuos y 10 genes por individuo. Si la tasa es sobre los individuos, debería tomar 10 individuos, y cambiarles un gen al azar a cada uno. Si en cambio la tasa es sobre los genes, debo tomar $(100 * 10)*0.1 = 100$ genes de entre todos los genes y cambiarlos, por lo que es probable estar cambiando varios genes de un mismo individuo.

#### Cruza simple

Para la **cruza simple**, tomamos un punto de cruza al azar, a partir del cual intercambiaremos las cadenas de genes de los progenitores, dando como resultado dos hijos con su material genético intercambiado a partir de ese punto.

### Operadores de reemplazo

Una vez que tenemos los progenitores y sus hijos, tenemos distintas alternativas:
- Reemplazo total: reemplazamos toda la población por los hijos que acabamos de generar.
- Reemplazo con brecha generacional: dejamos "vivos" algunos progenitores, y el resto de la población será conformada por lo hijos,
- Elitismo: se toma el mejor individuo y se pasa a la siguiente generación, como un "inmortal". Como consecuencia, podríamos ver una gráfica `fitsess vs generaciones` como escalonada.

## Particularidad de los algoritmos evolutivos

- La búsqueda se hace sobre el espacio codificado: si bien vamos midiendo la función de aptitud (sobre el espacio "real"), la búsqueda se hace sobre el espacio de vectores binarios. La ventaja de esto es que, según el Teorema de los Esquemas, la convergencia en este espacio, con los operadores de cruza, mutación y reemplazo que definimos, está asegurada. Mientras que cuando se usan los parámetros verdaderos, la convergencia no está asegurada o requiere más esfuerzo.
- La búsqueda se hace en múltiples puntos a la vez: en cada generación estaremos buscando en tantos puntos como individuos tengamos. Para problemas donde hay muchos mínimos locales o las regiones son "planas" (gradiente nulo o pequeño), esto es una gran ventaja.
- Pocos requerimientos sobre la función objetivo: no necesitamos saber la derivada o, ni siquiera, la forma analítica de la función. Hay problemas sobre los que no tendremos una fórmula analítica, y no importará mientras podamos cumplir los otros requisitos propios del método.
- Naturaleza estocástica: combina elementos aleatorios con deterministas.
- Los operadores son aptos para búsquedas globales: las propiedades de los mismo hacen que no solo busquen en una región, si no que en muchas opciones del espacio de soluciones. ^d38abd
- Múltiples objetivos: pueden perseguir distintos objetivos a la vez. Por ejemplo: ubicar figuras *y* aprovechas lo máximo posible la tela. ^3ff9a7
- Desventajas: son lentos. Requieren mucho costo computacional, sobre todo evaluar la función de aptitud.
- Altamente paralelizables:
	- como lo más costoso suele ser la función de fitness, puedo hacer todas las operaciones de cruza, mutación, etc. en un procesador "maestro", mientras que la evaluación de las aptitudes se repartirán en forma paralela por cada nodo de un cluster, hilo de cpu, o lo que sea que tenga.
	- otra forma de paralelizarlo es evaluar colonias distintas en nodos distintos y cada cierto tiempo estas colonias realizan "intercambios".

# Variantes a los algoritmos genéticos

Otras variantes variantes dentro de la computación evolutiva.

## Estrategias de evolución

Podríamos pensar que los parámetros que controlan la evolución podemos hacerlo **adaptables**. Esto quiere decir que podrían variar a lo largo de la evolución, o variar según los individuos o según el cromosoma. Podríamos incluso pensar en que se modifiquen automáticamente, *evolucionando* a su vez.

Los parámetros que podemos variar son los ya vistos:
- Probabilidad de mutaciones
- Probabilidad de cruzas
- Tamaño de la población
- Brecha generacional
- Elitismo

La primera diferencia con lo que vimos antes es que ahora las representaciones serán **fenotípicas**, es decir en el cromosoma pondremos directamente los parámetros, sin codificar. Dentro de estas tendremos:
- Variables objetivo: las que ya teníamos.
- Variables estratégicas: son las variables que controlan la evolución (como la probabilidad de mutación)

La función de aptitud seguirá igual.

El operador de mutación cambia también, ya que en el caso de que empeore la aptitud, directamente se elimina el individuo mutado. En el caso del operador de cruza, puede o no cambiar.

La selección es igual, combinada con la nueva mutación

En el caso de la reproducción, existe dos esquemas:
- Mecanismo $\mu + \lambda$-ES: $\mu$ padres producen $\lambda \geq 1$  hijos. De la combinación entre los padres e hijos, se eliminan los peores, generando la próxima generación.
- Mecanismo $(\mu,\lambda)$-ES: $\mu$ padres producen $\lambda > \mu$ hijos. En este caso se generan mucho mas hijos que padres. De estos se eligen los mejores, generando la próxima generación.

## Genético vs Evolutivo

La distinción se hace entre los algoritmos. Los algoritmos genéticos tratan los cromosomas como cadenas binarias, mientras que en los evolutivos tendremos una representación fenotípica, o valores reales.

En cuanto a los genéticos:
- El Teorema de Esquemas nos asegura la convergencia.
- Epítasis: fenómeno por cual, al mutar un bit, podemos por error invalidar todo el individuo.
- Representación lejana: tengo que estar transformando y pensando en ambos dominios (codificado y real).
- Soluciones inválidas en la población: dependiendo de la representación que definamos, puede haber muchas soluciones inválidas en el dominio y, por lo tanto, en nuestra población.
En cuanto a los evolutivos:
- No tenemos un teorema que nos asegure la convergencia en el caso general.
- Redefinición de operadores no biológicos: los operadores de cruza y mutación ya no funcionarán igual, ya que no tendremos una cadena bits, sino parámetros reales.

## Programación genética

Trata sobre la generación automática de programas. Debemos entonces codificar los elementos básicos de un programa:
- variables y constantes
- Operadores aritméticos y lógicos.
- Funciones matemáticas.
- Condicionales.
- Bucles
- Recursiones.
- etc...

![arbol programacion genetica](https://github.com/user-attachments/assets/ee78e289-4432-4543-b92e-c76656741df0)

Vemos que puede pensarse en términos de árboles. Esto hace podamos entonces pensar también la cruza y las mutaciones en operaciones de árboles.
Para una cruza, podemos seleccionar dos nodos al azar de cada árbol (cada individuo) e intercambiar las ramas por debajo de esos nodos.

Para la mutación, se selecciona una rama a mutar, se **genera un árbol al azar** y se reemplaza la rama por este árbol generado. Esto nos requiere el poder generar un árbol al azar, elemento que antes no teníamos.

# Restricciones del dominio

Algunas veces el problema requiere que restrinjamos el dominio de las soluciones, como veíamos en el ejemplo de las figuras en el lienzo donde las figuras no podías salir del lienzo. Hay distintas formas de considerar estas restricciones:
- Redefinición de la representación: podemos encontrar una representación de forma que siempre una codificación sea válida. Por ejemplo, si nuestra solución es un número entre 0 y 100, y lo representamos por 7 bits (128 combinaciones), entonces podemos "mapear" por regla de tres simple que `0` sea equivalente a $0$ y que `127` equivalga a $100$. De esta forma nuestras soluciones quedan acotadas al dominio deseado, sin posibilidad de dar soluciones inválidas.
- Rechazo o eliminación de inválidos: se valida el individuo y, en caso de ser inválidas, se descarta y se vuelve a generar. Esto trae como problema que podemos necesitar regenerar muchas veces los individuos, sobre todo en casos donde existen muchas soluciones inválidas en el dominio. Es más viable su aplicación en casos donde las soluciones invalidas posibles son bajas y la cantidad de individuos también es baja.
- Reparación de material genético: suponiendo que podamos detectar y corregir problemas en el material genético cambiando algún bit. Una vez más, no es recomendable para casos donde tengamos muchos individuos, por el alto costo.
- Modificación de operadores de variación: consiste en redefinir los operadores de cruza y mutación para que no generen individuos inválidos. Esto puede hacerse restringiendo los bits modificables.
- Esquemas de penalización: lo vimos un poco [antes](#Ejemplo figuras en un lienzo), consiste en penalizar el valor de aptitud en caso de estar cometiendo un error (-1000 si se sale del lienzo, por ejemplo).
- Otros...