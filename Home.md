-- Metodo de Simpson 1/3
-- Formula

El metodo aproxima la integral definida mediante:

∫ᵇₐ f(x) dx ≈ (b - a) * (f(a) + 4 * f((a + b) / 2) + f(b)) / 6

Esta es la formula que usa el programa.

-- Funcion de Orden Superior

La funcion principal integracion es de orden superior porque recibe otra funcion como parametro:

def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val xBarra = (a + b) / 2.0
  (b - a) * (f(a) + 4 * f(xBarra) + f(b)) / 6.0
}

-- Funcion de Error

Se usa para medir la diferencia entre el valor exacto y la aproximacion:

def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  Math.abs(valorEsperado - valorObtenido)
}

-- Funciones a integrar

El programa integra las siguientes funciones:

f1(x) = -x*x + 8*x - 12
f2(x) = 3*x*x
f3(x) = x + 2*x*x - x*x*x + 5*x*x*x*x
f4(x) = (2*x + 1) / (x*x + x)
f5(x) = e^x
f6(x) = 1 / sqrt(x - 1)
f7(x) = 1 / (1 + x*x)


Todas implementadas como funciones anonimas en formato:

val fN: Double => Double = x => ...

-- Ejemplo de uso

Ejemplo tomado directamente del programa:

val f5: Double => Double = x => Math.exp(x)
val o5 = integracion(f5, 0, 1)
val error5 = calcularError(Math.E - 1, o5)

-- Flujo del programa

El programa:

declara todas las funciones f1 ... f7

integra cada una con integracion

calcula su error con calcularError

imprime los resultados

-- Autor

Danny Guachisaca