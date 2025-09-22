# **Uso de las Redes Neuronales Recurrentes (RNNS) en la práctica**

Las RNNs (Recurrent Neural Networks) son un tipo de red neuronal diseña para procesar secuencia de datos, donde el orden importa. A diferencia de las redes neuronales tradicionales las RNNs tienen memoria, es decir, pueden recordar información de pasos anteriores.

**Por ejemplo:**

*Imaginemos que estamos leyengo un libro. Para entender una oración, no solo se necesita las palabras actuales, sino también el contexto de las oraciones anteriores. Así funciona una RNNs.*


## Arquitectura básica de una RNN

La neurona recurrente tiene las siguiente estructura matemática:

**Estado oculto en el tiempo `t`**

$$
h_t = \tanh\!\left(W_{hh} \cdot h_{t-1} + W_{xh} \cdot x_t + b_h\right)
$$

**La salida en el tiempo `t`**

$$
y_t = W_{hy} \cdot h_t + b_y
$$

Donde:

- $h_t$: Estado oculto en el tiempo `t` (la memoria).
- $x_t$: Entrada en el tiempo `t`.
- $y_t$: Salida en el tiempo `t`.
- $W_{hh}$: Peso de estado oculto a estado oculto.
- $W_{xh}$: Peso de entrada a estado oculto.
- $W_{hy}$: Peso de estado oculto a salida.
- $b_h, b_y$: Sesgo.

### Ejemplo: *Predicción de la siguiente palabra*

Este ejemplo consiste en que queremos que la RNN aprenda a completar la secuencia: "Me gusta el ..."

**Paso 1:** Codificación de palabras.

+ "Me"    = [1,0,0,0]
+ "gusta" = [0,1,0,0]
+ "el"    = [0,0,1,0]
+ "café"  = [0,0,0,1]

**Paso 2:** Inicialización de parámetros.

+ $W_{hh} = 0.5, W_{xh} = 0.3, W_{hy} = 0.7$
+ $b_h = 0.1, b_y = 0.0$
+ $h_0 = 0 \ (estado \ inicial)$




