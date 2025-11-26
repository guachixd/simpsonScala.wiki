```markdown
# Método de Simpson 1/3
## Fórmula
∫ba f(x)dx ≅ (b - a) × [f(a) + 4f(x̄) + f(b)] / 6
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
