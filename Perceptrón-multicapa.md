Un problema que nos encontramos con el perceptrón simple es que las **regiones de decisión** no podrán ser muy complejas. Podremos separar nuestro dominio por una recta, o formar [[Redes con funciones de base radial|región circular]], pero no mucho más que eso. Podemos lograr regiones más complejas, que se "amolden" a nuestros datos, conectando distintas neuronas.

# Perceptrón multicapa

Al conectar las salidas de algunas neuronas con las entradas de otras, podemos lograr una mayor capacidad de generalización. Por ejemplo, en el caso del XOR, no existe una recta que lo resuelva (que incluya las regiones de salida $+1$ y excluya las de salida $-1$), pero podemos tener dos neuronas que *"encierren"* los casos de salida $+1$ y otra neurona que decida a partir de las salidas de estas dos neuronas.

![xor multicapa](https://github.com/user-attachments/assets/148c3522-c984-48bb-9a50-6f24aef1f274)

## Regiones de decisión

Las regiones de decisión que podemos generar según la arquitectura (cantidad de neuronas y capas) pueden verse en este diagrama.

![regiones decision](https://github.com/user-attachments/assets/9b873a62-c21a-4e31-825d-da19abcd1698)

## Arquitectura

Llamamos arquitectura a la cantidad de capas y de neuronas de cada capa. A las capas las podemos clasificar en

- **Capa de entrada**: sus entradas son las entradas del perceptrón.
- **Capa oculta**: las capas intermedias.
- **Capa de salida**: sus salidas son las salidas del perceptrón, por lo que tendrá **tantas neuronas como salidas tenga el perceptrón**.

Por cada capa, tendremos una matriz de pesos (entradas de la capa $\times$ neuronas en la capa) y un vector de salida (una salida por neurona).
La notación que usaremos es la siguiente:

$$
\begin{align*}
	x &: \text{vector de entradas}\\
	y &: \text{vector de salidas}\\
	W^I, W^{II}, W^{III},... &: \text{matriz de pesos de la capa I, II, III, etc}\\
	w_j^I, w_j^{II}, w_j^{III},... &: \text{vector de pesos de la neurona j de la capa I, II, III, etc.}\\
	v_j^I, v_j^{II}, v_j^{III}, ... &: \text{salida lineal de la neurona j de la capa I, II, III, etc.}\\
	y_j^I, y_j^{II}, y_j^{III}, ... &: \text{salida no lineal dada por la funcion de activacion de la neurona j de la capa I, II, III, etc.}
\end{align*}
$$

## Cálculo de las salidas

El calculo de la salida de cada neurona será igual al caso de un perceptrón simple, pero al tener una arquitectura por capas, donde cada salida de una capa se conecta a todas las neuronas de la capa siguiente, podemos calcular de una sola vez la salida de cada capa con operaciones matriciales. Para esto, se calculan en orden, comenzando por la capa de entrada, **propagando** las salidas hasta llegar a la capa de salida.

Podemos expresar la salida lineal $v$ de la neurona $j$  de la **capa de entrada** $I$ como el producto interno del vector de pesos de la neurona por el vector de entradas del perceptrón

$$
\begin{align*}
	v_j^I &= \langle w_j^I, x \rangle\\
	&= \sum_{i=0}^{N} w^I_{ji} x_i
\end{align*}
$$

Luego de usar la función de activación sigmoidea simétrica ($\pm 1$), tendremos que la salida de la neurona será

$$
\begin{align*}
	y_j^I &= \phi(v_j^I)\\
	&= \frac{2}{1+e^{-bv_j^I}} - 1
\end{align*}
$$

Siguiendo el mismo procedimiento, podemos calcular las salidas para las capas ocultas y la capa de salida (en este ejemplo solo tenemos tres capas).

$$
\begin{align*}
	v_j^{II} = \langle w_j^{II}, y^I \rangle &\rightarrow y_j^{II} = \phi(v_j^{II})\\
	v_j^{III} = \langle w_j^{III}, y^{II} \rangle &\rightarrow y_j^{III} = \phi(v_j^{III})
\end{align*}
$$

Podemos ver que las entradas de las siguientes capas son las salidas de la capa anterior

También, como habíamos adelantado, podemos calcular la salida de todas las neuronas de la misma capa en una sola operación matricial

$$
\begin{align*}
	\text{capa de entrada: }&v^I = W^Ix \rightarrow y^I = \phi(v^I)\\
	\text{capa oculta: }&v^{II} = W^{II}y^I \rightarrow y^{II} = \phi(v^{II})\\
	\text{capa de salida: }&v^{III} = W^{III}y^{II} \rightarrow y^{III} = \phi(v^{III})
\end{align*}
$$

## Backpropagation (retropropagación)

La pregunta que surge ahora es **cómo ajustar los pesos de cada neurona**.

Primero debemos establecer un **criterio de error**. Dado que tendremos un vector de salida en lugar de una salida única, no podemos usar el [error instantáneo](https://github.com/Lucasa98/Inteligencia-Computacional-2025/wiki/Perceptr%C3%B3n-simple#caso-lineal) como hacíamos con el perceptrón simple. En nuestro caso vamos a usar la **suma del error cuadrático instantáneo**:

$$
\xi(n) = \frac{1}{2}\sum_{j=1}^{M} e_j^2(n)
$$

La razón de hacer el cuadrado de los errores es la de evitar que errores negativos se compensen con errores positivos, y viceversa.

Ahora, aplicando el método del gradiente sobre $\xi$, obtenemos

<a id="custom-gradiente"></a>

$$
\Delta w_{ji}(n) = -\mu \frac{\partial \xi(n)}{\partial w_{ji}(n)}
$$

donde, aplicando regla de la cadena, tenemos que

$$
\begin{align*}
	\frac{\partial \xi(n)}{\partial w_{ji}(n)} &= \frac{\partial\xi(n)}{\partial e_j(n)} \frac{\partial e_j(n)}{\partial y_j(n)} \frac{\partial y_j(n)}{\partial v_j(n)} \frac{\partial v_j(n)}{\partial w_{ji}(n)}
\end{align*}
$$

Ahora vamos a analizar cada factor de la cadena.

Para el último factor (la derivada de la salida lineal respecto a los pesos), tenemos

$$
\begin{align*}
	\frac{\partial v_j(n)}{\partial w_{ji}(n)} &= \frac{\partial \sum_{m=0}^{N} w_{jm}(n)y_m(n)}{\partial w_{ji}(n)}\\
	&= \sum_{m=0}^Ny_m(n)\frac{\partial w_{jm}(n)}{\partial w_{ji}(n)} \quad \text{donde } \partial w_{jm}(n)/\partial w_{ji}(n) =
	\begin{cases}
		0 \text{ si }m\neq i\\
		1 \text{ si }m=i
	\end{cases}\\
	&= y_i(n)
\end{align*}
$$

El resto de la cadena es lo que se llama **gradiente de error local instantáneo**:

$$
\delta_j = -\frac{\partial \xi(n)}{\partial y_j(n)}\frac{\partial y_j(n)}{\partial v_j(n)}
$$

(fíjense que es simplemente el negativo de la regla de la cadena para $v_j$ salteándonos $e_j$)

Entonces podemos expresar el [gradiente](#custom-gradiente) como

$$
\Delta w_{ji}(n) = \mu\delta_j(n) y_i(n)
$$

(ojito con el signo $-$ que se lo comió $\delta$)

Ahora, para el anteúltimo factor, necesitamos **derivar la función de activación**. En nuestro caso, la función [sigmoidea simétrica](https://github.com/Lucasa98/Inteligencia-Computacional-2025/wiki/Perceptr%C3%B3n-simple#otras-funciones-de-activaci%C3%B3n)

$$
\begin{align*}
	\frac{\partial y_j(n)}{\partial v_j(n)} &= \frac{\partial \left[ \frac{2}{1 + e^{-v_j(n)}} - 1 \right]}{\partial v_j(n)}\\
	&= \frac{0(1+e^{-v_j(n)}) - 2\frac{\partial (1+e^{-v_j(n)})}{\partial v_j(n)}}{(1+e^{-v_j(n)})^2} - \frac{\partial 1}{\partial v_j(n)}\\
	&= 2 \frac{e^{-v_j(n)}}{(1 + e^{-v_j(n)})^2}\\
	&= 2 \frac{1}{1 + e^{-v_j(n)}} \frac{e^{-v_j(n)}}{1 + e^{-v_j(n)}}\\
	&= 2 \frac{1}{1 + e^{-v_j(n)}} \frac{-1+1+e^{-v_j(n)}}{1 + e^{-v_j(n)}}\\
	&= 2 \frac{1}{1 + e^{-v_j(n)}} \left( \frac{-1}{1 + e^{-v_j(n)}} + \frac{1 + e^{-v_j(n)}}{1 + e^{-v_j(n)}} \right)\\
	&= 2 \frac{1}{1 + e^{-v_j(n)}} \left( 1 - \frac{1}{1+e^{-v_j(n)}} \right)\\
\end{align*}
$$

y sabemos que

$$
\begin{align*}
	y_j(n) &= \phi(v_j(n)) = \frac{2}{1+e^{-v_j(n)}}-1\\
	\frac{y_j(n) + 1}{2} &= \frac{1}{1+e^{-v_j(n)}}
\end{align*}
$$

entonces

$$
\begin{align*}
	\frac{\partial y_j(n)}{\partial v_j(n)} &= 2 \frac{y_j(n)+1}{2} \left( 1 - \frac{y_j(n) + 1}{2} \right)\\
	&= (y_j(n) + 1) \left( \frac{2 - y_j(n) - 1}{2} \right)\\
	&= \frac{1}{2} (y_j(n) + 1)(1 - y_j(n))
\end{align*}
$$

y el **gradiente de error local instantáneo** queda

$$
\begin{align*}
	\delta_j &= -\frac{\partial\xi(n)}{\partial y_j(n)} \frac{\partial y_j(n)}{\partial v_j(n)}\\
	&= -\frac{\partial\xi(n)}{\partial y_j(n)} \frac{1}{2}(1+y_j(n))(1-y_j(n))\\
\end{align*}
$$

y nuestra aplicación del gradiente queda como

$$
\Delta w_{ji}(n) = \mu \delta_j(n)y_i(n)
$$

### Cálculo para cada capa

Para la **capa de salida** (en nuestro caso, capa $III$)

$$
	\Delta w_{ji}^{III} = \mu \delta_j^{III}(n) y_i^{II}(n)\\
$$

donde

$$
\begin{align*}
	\delta_j^{III} &= -\frac{\partial\xi(n)}{\partial y_j^{III}(n)}\frac{1}{2}(1+y_j^{III}(n))(1-y_j^{III}(n))\\
	&= -\frac{\partial\xi(n)}{\partial e_j(n)}\frac{\partial e_j(n)}{\partial y_j^{III}(n)}\frac{1}{2}(1+y_j^{III}(n))(1-y_j^{III}(n))\\
	&= - \frac{\partial \left[ \frac{1}{2} \sum_m e_m^2(n) \right]}{\partial e_j(n)} \frac{\partial d_j^{III}(n) - y_j^{III}(n)}{\partial y_j^{III}(n)}\frac{1}{2}(1+y_j^{III}(n))(1-y_j^{III}(n))\\
	&= -\frac{1}{2}\sum_m\frac{\partial e_m^2(n)}{\partial e_j(n)} \left( \frac{\partial d_j^{III}(n)}{\partial y_j^{III}(n)} - \frac{\partial y_j^{III}}{\partial y_j^{III}} \right) \frac{1}{2}(1+y_j^{III}(n))(1-y_j^{III}(n))\\
\end{align*}
$$

sabiendo que

$$
\frac{\partial e_m^2(n)}{\partial y_j^{III}(n)} =
\begin{cases}
	0 \quad &\text{si } m\neq j\\
	2e_m(n) \quad &\text{si }m = j
\end{cases}
$$

entonces

<a id="custom-gradiente-local-capa-iii"></a>

$$
\begin{align*}
	\delta_j^{III} &= \frac{1}{2} 2e_j(n) \left( 0 - 1 \right) \frac{1}{2}(1+y_j^{III}(n))(1-y_j^{III}(n))\\
	&= \frac{1}{2}e_j(n) (1+y_j^{III}(n))(1-y_j^{III}(n))
\end{align*}
$$

y finalmente el ajuste de la ultima capa nos queda como

$$
\Delta w_{ji}^{III}(n) = \eta e_j(n)(1+y_j^{III}(n))(1-y_j^{III}(n))y_i^{II}(n)
$$

Para las **capas ocultas** (en nuestro caso, solo la $II$), tendremos

$$
\Delta w_{ji}^{II} = \mu \delta_j^{II}y_i^{I}(n)
$$

donde

$$
\begin{align*}
	\delta_j^{II} &= - \frac{\partial\xi(n)}{\partial y_j^{II}(n)}\frac{1}{2}(1+y_j^{II}(n))(1-y_j^{II}(n))\\
	&= -\frac{\partial \left[ \frac{1}{2}\sum_ke_k^2(n) \right]}{\partial y_j^{II}(n)}\frac{1}{2}(1+y_j^{II}(n))(1-y_j^{II}(n))\\
	&= -\frac{1}{2}\sum_k\left(\frac{\partial e_k^2(n)}{\partial y_j^{II}(n)}\right)\frac{1}{2}(1+y_j^{II}(n))(1-y_j^{II}(n))\\
	&= -\sum_k\left(e_k(n)\frac{\partial e_k(n)}{\partial y_j^{II}(n)}\right)\frac{1}{2}(1+y_j^{II}(n))(1-y_j^{II}(n))\\
	&= -\sum_k\left(e_k(n) \frac{\partial e_k(n)}{\partial y_j^{III}(n)} \frac{\partial y_j^{III}(n)}{\partial v_j^{III}(n)} \frac{\partial v_j^{III}(n)}{\partial y_j^{II}(n)} \right)\frac{1}{2}(1+y_j^{II}(n))(1-y_j^{II}(n))\\
\end{align*}
$$

Uno por uno, los factores de la cadena

$$
\begin{align}
	\frac{\partial e_k(n)}{\partial y_j^{III}(n)}
		&= \frac{\partial\left[ d_k^{III}(n) - y_k^{III}(n) \right]}{\partial y_k^{III}(n)}\\
		&= -1\\
	\frac{\partial y_k^{III}(n)}{\partial v_k^{III}(n)} &= \frac{\partial \phi(v_k^{III})(n)}{\partial v_k^{III}(n)}\\
	&= \frac{1}{2}(1+y_k^{III}(n))(1-y_k^{III}(n))\\
	\frac{\partial v_k^{III}(n)}{\partial y_k^{II}(n)} &= \frac{\partial \left[ \sum_m w_{km}^{III}y_m^{II}(n) \right]}{\partial y_j^{II}(n)}\\
	&= \sum_m w_{km}^{III}\frac{\partial y_m^{II}(n)}{\partial y_j^{II}(n)}, \quad \frac{\partial y_m^{II}(n)}{\partial y_j^{II}(n)} =
	\begin{cases}
		0 \quad \text{si }m\neq j\\
		1 \quad \text{si }m = j
	\end{cases}\\
	&= w_{kj}^{III}
\end{align}
$$

entonces, volviendo, tenemos que

$$
\begin{align*}
	\delta_j^{II} &= -\sum_k\left( e_k(n) (-1) \frac{1}{2}(1+y_k^{III}(n))(1-y_k^{III}(n)) w_{kj}^{III} \right) \frac{1}{2}(1+y_j^{II}(n))(1-y_j^{II}(n))\\
	&= \sum_k\left( e_k(n)\frac{1}{2}(1+y_k^{III}(n))(1-y_k^{III}(n)) w_{kj}^{III} \right)\frac{1}{2}(1+y_j^{II}(n))(1-y_j^{II}(n))
\end{align*}
$$

donde vemos que aparece el [valor de gradiente local de la capa III](#custom-gradiente-local-capa-iii), por lo que nos queda

$$
\begin{align*}
	\delta_j^{II} = \sum_k\left(\delta_k^{III}(n)w_{kj}^{III}\right)\frac{1}{2}(1+y_j^{II}(n))(1-y_j^{II}(n))
\end{align*}
$$

por lo tanto, tenemos que el ajuste de pesos en la capa oculta $II$ es

$$
\begin{align*}
	\Delta w_{ji}^{II}(n) &= \mu\delta_j^{II}(n)y_i^I(n)\\
	\Delta w_{ji}^{II} &= \eta\left[ \sum_k\delta_k^{III}w_{kj}^{III}(n) \right]\(1+y_j^{II}(n)\)(1-y_j^{II}(n))y_i^I(n)
\end{align*}
$$

### Generalización

En general, para una capa $p$ (que no sea la de salida), tendremos que

$$
\Delta w_{ji}^{(p)}(n) = \eta \langle \delta^{(p+1)}, w_j^{(p+1)} \rangle (1+y_j^{(p)}(n))(1-y_j^{(p)}(n))y_j^{(p-1)}(n)
$$

donde

$$
\begin{align*}
	\Delta w_{ji}^{(p)}&\text{: ajuste al peso }i\text{ de la neurona }j\text{ de la capa }p\\
	\delta^{(p+1)}&\text{: vector de gradientes locales de las neuronas de la capa "siguiente" }(p+1)\\
	w_j^{(p+1)}&\text{: vector de pesos de las neuronas de la capa siguiente asignados a la salida de la capa }p\\
	y_j^{(p)}&\text{: salida de la neurona }j\text{ de capa }p\\
	y_i^{(p-1)}&\text{: salida de la neurona }i\text{ de la capa "anterior" }(p-1)\text{ (o entrada }i\text{ del perceptron, si }p=1\text{)}
\end{align*}
$$
