Aqui tienes tu documentacion lista para copiar y pegar en la Wiki, con mejor formato, codigos en recuadros y todo limpio. Mantengo tu estilo chill y sin tildes.

---

`````markdown
# Metodo de Simpson 1/3

## Formula

∫ᵇₐ f(x)dx ≅ (b - a) × [f(a) + 4f(x̄) + f(b)] / 6

Esta es una forma transcrita de la formula usada en el programa y sus calculos correspondientes.

**Donde:** x̄ = (a + b) / 2

---

## Funciones de Orden Superior

Una **funcion de orden superior** es una funcion que recibe otra funcion como parametro o retorna una funcion.

La funcion `integracion` es una funcion de orden superior porque recibe la funcion matematica `f` como parametro:

---

### Funcion `integracion`

````markdown
```scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val xBarra = (a + b) / 2.0
  (b - a) * (f(a) + 4 * f(xBarra) + f(b)) / 6.0
}
`````

`````

---

## Funcion de Error

La funcion de error calcula que tan precisa es tu aproximacion midiendo la diferencia entre el valor esperado y el valor obtenido con el metodo de Simpson. Solo resta ambos valores y usa valor absoluto para evitar negativos.

**Ejemplo:**  
Si el valor esperado es **7.33** y tu resultado es **7.35**, el error es **0.02** → aproximacion bastante buena.

---

### Funcion `calcularError`

````markdown
```scala
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  Math.abs(valorEsperado - valorObtenido)
}
```
`````

---

## Ejemplo de Uso

````markdown
```scala
val f5 = (x: Double) => Math.exp(x)
val resultado5 = integracion(f5, 0, 1)
val error5 = calcularError(1.71828, resultado5)
```
````

Este ejemplo calcula la integral de **e^x** desde 0 hasta 1.
`resultado5` guarda la aproximacion y `error5` su precision.

---

**Por:** Danny Guachisaca

```

---

Si quieres puedo armarte la pagina con secciones colapsables, estilos mas pro o agregar ejemplos extra.
```
