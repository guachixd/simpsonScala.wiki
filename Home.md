```markdown
## Método de Simpson 1/3

## Fórmula

∫ᵇₐ f(x)dx ≅ (b - a) × [f(a) + 4f(x̄) + f(b)] / 6

Esta es una forma transcrita de la fórmula usada en el programa y sus cálculos correspondientes.

**Donde:** x̄ = (a + b) / 2

---

## Funciones de Orden Superior

Una **función de orden superior** es una función que recibe otra función como parámetro o retorna una función.

La función `integracion` es una función de orden superior, porque recibe la función matemática `f` como parámetro:

```scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val xBarra = (a + b) / 2.0
  (b - a) * (f(a) + 4 * f(xBarra) + f(b)) / 6.0
}
```

> **Nota:** Esta función es aplicable a cada una de las integrales

---

## Función de Error

La función de error calcula qué tan precisa es tu aproximación midiendo la diferencia entre el valor esperado y el valor que obtuviste con el método de Simpson. Simplemente resta ambos valores y toma el valor absoluto para que siempre sea positivo, sin importar si te pasaste o te quedaste corto. 

**Ejemplo:** Si el valor esperado es 7.33 y tu resultado es 7.35, el error sería 0.02, lo que indica que tu aproximación fue bastante buena porque el error es pequeño.

```scala
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  Math.abs(valorEsperado - valorObtenido)
}
```

---

## Ejemplo de Uso

```scala
val f5 = (x: Double) => Math.exp(x)
val resultado5 = integracion(f5, 0, 1)
val error5 = calcularError(1.71828, resultado5)
```

Este ejemplo calcula la integral de la función exponencial **eˣ** desde 0 hasta 1. Primero define la función `f5` como una lambda que usa `Math.exp(x)` para calcular eˣ, luego llama a `integracion` con esta función y los límites 0 y 1 para obtener el resultado aproximado, y finalmente calcula el error comparando el resultado obtenido con el valor esperado 1.71828. Las variables `resultado5` y `error5` almacenan la aproximación y su precisión respectivamente.

---

**Por:** Danny Guachisaca
```