## La neurona biológica

El cerebro humano es una computadora (sistema que procesa información) altamente compleja, no-lineal y de procesamiento paralelo. Tiene la capacidad de organizar su estructura (neuronas) para realizar determinado procesamiento, como puede ser el reconocimiento de patrones o el control motriz. Esto lo logra rápida y con grandes resultados gracias a la **plasticidad**, que permite al sistema nervioso en desarrollo de un recién nacido adaptarse a su entorno. Esta misma plasticidad es importante para las redes neurales formadas por neuronas artificiales.

Para lograr un buen rendimiento, las redes neuronales hacen uso de simples nodos de procesamiento llamados **neuronas** masivamente interconectados.

![Neurona biológica](https://raw.githubusercontent.com/Lucasa98/Inteligencia-Computacional-2025/refs/heads/main/rsc/neurona-biologica.png)

La neurona biológica está formada por las **dendritas**, que sirven como conexiones de entrada y forman el **árbol dendrítico**. En el otro extremo tenemos los **botones sinápticos**, donde se produce la **sinápsis**. En el centro de todo tenemos el **cuerpo neuronal** y la **membrana sináptica**, que puede cambiar su polaridad. Algunas conexiones pueden exitar la neurona, mientras que otras pueden inhibirla; al acumular suficiente carga, se despolariza la membrana y se emite un pulso por el **axón**.

# Perceptrón simple

Nombre que se le da a este modelo matemático de la neurona biológica.

- Producto interno y umbral: es nuestro promedio ponderado.
- Entrada extendida: es ese sesgo/umbral/bias tomado como una entrada mas con peso $-1$. De esta forma tenemos una sola sumatoria, que puede expresarse como un producto interno.
- [Función de activación](https://github.com/Lucasa98/Inteligencia-Computacional-2025/wiki/Perceptr%C3%B3n-simple#otras-funciones-de-activaci%C3%B3n): $\phi(z)$ el valor de la salida de la neurona en función de la entrada (sumatoria). Hay varias funciones de activación.
	- Una función de activación realiza una linealización de la zona de transición (donde se salva la discontinuidad de $-1$ a $1$).
	- La función sigmoidea también salva la discontinuidad con una pendiente no lineal. Permite variar un parámetro para definir la suavidad de la transición.
	- Función Sigmoidea.
	- Función gaussiana.
	- Función sinusoidal.

## Modelo simplificado de una neurona

El modelo de una neurona, que forma la base del diseño de redes neuronales, está formado por tres elementos:

- Un **conjunto de sinapsis o conexiones**, caracterizados por un **peso**. Una señal $x_i$ en la entrada de la sinapsis $j$ conectada a la neurona $k$ es multiplicada por el **peso sináptico** $w_{jk}$. A diferencia de en una neurona biológica, aquí el peso sináptico puede tener valores negativos.
- Un **combinador lineal**, que es un sumador de las señales de entrada, pesadas por sus respectivos *pesos sinápticos*.
- Una **función de activación** que limita la amplitud de la salida de la neurona. También se la puede encontrar como *squashing function*. Normalmente la amplitud normalizada varía en el rango unitario $[0,1]$ o $[-1, 1]$ (nosotros usaremos este último).

Este modelo incluye además un **umbral o sesgo** (*bias*), denotado por $b_k$, que tiene el efecto de aumentar o disminuir la suma neta para la función de activación.

Matemáticamente podríamos describir la neurona $k$ como el siguiente par de ecuaciones:

$$
\begin{align*}
	u_k &= \sum_{j=1}^{m}w_{kj}x_j\\
	y_k &= \phi(u_k - b_k)
\end{align*}
$$

donde:

- $x_1, x_2, ..., x_m$: son las señales de entrada,
- $w_{k1}, w_{k2}, ..., w_{km}$: son los pesos sinápticos de la neurona $k$,
- $u_k$: es la salida del combinador lineal (salida lineal),
- $b_k$: es el sesgo/bias,
- $\phi()$: es la función de activación, y
- $y_k$: es la señal de salida de la neurona.

![Modelo de neurona](https://github.com/user-attachments/assets/aece10c1-d76f-4733-847e-fe7806fa1fae)

El sesgo $b_k$ es un parámetro externo de la neurona $k$, y podríamos combinar las ecuaciones tal que:

$$
\begin{align*}
	u_k &= u_k - b_k\\
	u_k &= \sum_{j=1}^{m} \left( w_{jk}x_j \right) - b_k\\
	u_k &= \sum_{j=0}^{m} w_{jk}x_j
\end{align*}
$$

donde $x_0 = -1$ y $w_{0k} = b_k$. De esta forma el sesgo/umbral/bias se trata como un peso mas (lo cual computacionalmente nos conviene).

Hay que tener en cuenta que en este modelo hay ciertas simplificaciones:

- Suponemos que todas las entradas llegan de forma simultanea.
- Se pasa el valor umbral a la propia fórmula, por lo que el valor a superar es 0. Aún más, se agrega el umbral como término de la sumatoria, siendo el primer término el valor umbral y su peso $-1$.

## Ejemplo - Perceptrón simple de 2 entradas

Entradas $x_1$ y $x_2$, con pesos $w_1$ y $w_2$. La salida será, dada una función de activación sigmoide, $y = sig(x_1 w_1 + x_2 w_2)$

Esta interesante representar la entrada ($x_1$ y $x_2$) en un plano. Podemos representar la zona donde $x_1 w_1 + x_2 w_2 = 0$, que podemos representarla como una recta $x_2 = -\frac{w_1}{w_2}x_1$, donde la pendiente va a estar dada por los pesos de las entradas. Además, vemos que la zona por encima de la recta va a dar salida +1, y por debajo salida -1. Es decir, hay regiones donde la neurona se activa y regiones en las que no.

Ejemplo: el caso del problema OR. No importa como pongamos los pesos, la recta que pasa por cero no va a abarcar todos los casos. La solución a este problema es introducir el valor umbral, que "moverá" la recta hacia abajo.

¿Cómo hacer que aprenda sola? Hasta ahora le damos nosotros los pesos
## Hacer que el perceptrón aprenda

Se inicializan los pesos sinápticos con un valor al azar pequeño. La idea es que el algoritmo encuentre los valores piolas sin importar el inicio.

El **entrenamiento por corrección de error** consiste en:
- Inicializar los pesos al azar.
- Se muestran ejemplos y sus salidas esperadas.
	- En caso de la salida ser correcta, no se hace nada (**principio de mínima perturbación**).
	- En caso de salida incorrecta, se **penaliza**. Se modifican los pesos sinápticos en el sentido opuesto al que contribuyeron para el error
		- Si contribuyeron de forma negativa, se hace que den más positivo. Los pesos en la siguiente iteración serán los pesos actuales mas un valor proporcional de las entradas $w(n+1) = w(n) + \delta x(n)$.
		- Si contribuyeron de forma positiva, se hace que den más negativa. Los pesos en la siguiente iteración serán los pesos actuales menos un valor proporcional de las entradas $w(n+1) = w(n) - \delta x(n)$.
	- Se puede simplificar como
$$w(n+1) = w(n) + \frac{\sigma}{2} \left[ y_d(n) - y(n) \right] x(n)$$

Este coeficiente $\frac{\sigma}{2}$ (o $\mu$) por el que se multiplica el _error_, llamado **tasa de aprendizaje o velocidad de aprendizaje**, nos dará una idea de, justamente, la velocidad a la que va a aprender la neurona. Pero **ojo**, si tenemos un coeficiente muy grande, la neurona se va a aprender fuertemente el ejemplo que le estamos dando en ese instante, y se va a olvidar de los otros. Por el contrario, si le damos un coeficiente muy bajo, va a tardar mucho en aprender y va a haber que mostrarle muchísimos ejemplos o repetirlos varias veces.
## Otras funciones de activación

Existen otras funciones de activación que afectarán el modo en que aprende la neurona y el tipo de [[Perceptrón Multicapa#Regiones de decisión|regiones de decisión]].

Algunas funciones de activación son:
- Función signo:

$$
sgn(z) =
\begin{cases}
	-1 \quad \text{si }z < 0\\
	+1 \quad \text{si }z \geq 0
\end{cases}
$$

- Función signo lineal:

$$
sln(z) =
\begin{cases}
	-1 \quad \text{si }z < -a\\
	\alpha z \quad \text{si }-a < z < 0\\
	+1 \quad \text{si }z \geq a
\end{cases}
$$

- Función sigmoidea:

$$
sig(x) = \frac{1}{1 + e^{-ax}}
$$

- Funcion sigmoidea simétrica:

$$
sig(x) = \frac{2}{1 + e^{-ax}} - 1
$$

- Gaussiana
- Senoidal
- ReLu
- etc...

# Método del gradiente

En el entrenamiento que vimos (**entrenamiento por corrección del error**), ajustábamos los pesos según si habían contribuido de forma positiva o negativa respecto al error. El concepto detrás del método del gradiente no se aleja mucho de esto, consiste en **mover los pesos en la dirección en que se reduce el error, la cual es la dirección opuesta a su gradiente respecto a los pesos**. De esta forma, nuestro ajuste sería:

<a id="ecu-ajuste"></a>

$$
w(n+1) = w(n) - \mu \nabla_w\xi(w(n))
$$

Luego se verá, pero su principal aplicación es en [[Perceptrón Multicapa#Backpropagation (retropropagación)|back-propagation]].

## Caso lineal

Bajo el criterio del **error instantáneo**

$$
\begin{align*}
	e^2(n) &= [d(n) - y(n)]^2\\
	&= [d(n) - \langle w(n), x(n) \rangle]^2
\end{align*}
$$

El gradiente del error respecto a los pesos en la iteración $n$ nos queda como

$$
\begin{align*}
	\nabla_we^2(n) &= 2\[d(n) - \langle w(n),x(n) \rangle \]\(-x(n)\) \quad \text{, donde } \frac{\partial \langle w(n), x(n) \rangle }{\partial w} = -x(n)\\
	&= 2e(n)(-x(n))
\end{align*}
$$

si esto lo reemplazamos en la [ecuación de ajuste](#ecu-ajuste) para $w(n+1)$, tenemos que

$$
w(n+1) = w(n) + 2\mu e(n) x(n)
$$
