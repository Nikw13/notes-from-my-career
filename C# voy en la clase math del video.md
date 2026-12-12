# 📘 Curso Completo de C# — Apuntes para Obsidian

  https://youtu.be/c0dD3uKN5KA?t=1734

> **Fuente:** Video-curso completo de C# desde cero  

> **Nivel:** Principiante → Intermedio → POO  

> **Tags:** #csharp #programacion #dotnet #POO

  

---

  

## Tabla de Contenido

  

- [[#1. Instalación de Visual Studio Community]]

- [[#2. Formato del Output y Comentarios]]

- [[#3. Variables en C#]]

- [[#4. Constantes en C#]]

- [[#5. Type Casting — Conversión de tipos]]

- [[#6. User Input — Entrada del usuario]]

- [[#7. Operadores Aritméticos]]

- [[#8. Clase Math]]

- [[#9. Números Aleatorios]]

- [[#10. Ejercicio — Hipotenusa de un triángulo]]

- [[#11. String Methods]]

- [[#12. If Statements]]

- [[#13. Switch Statements]]

- [[#14. Operadores Lógicos && y ||]]

- [[#15. While Loops]]

- [[#16. For Loops]]

- [[#17. Nested Loops — Bucles anidados]]

- [[#18. Arrays]]

- [[#19. Foreach Loop]]

- [[#20. Methods — Métodos]]

- [[#21. Return Keyword]]

- [[#22. Method Overloading — Sobrecarga de métodos]]

- [[#23. Params Keyword]]

- [[#24. Exception Handling — Manejo de errores]]

- [[#25. Operador Condicional Ternario]]

- [[#26. String Interpolation]]

- [[#27. Multidimensional Arrays]]

- [[#28. Clases en C#]]

- [[#29. Objetos en C#]]

- [[#30. Constructores]]

- [[#31. Static — Variables y métodos estáticos]]

- [[#32. Overloaded Constructors — Constructores sobrecargados]]

- [[#33. Herencia]]

- [[#34. Clases Abstractas]]

- [[#35. Array de Objetos]]

- [[#36. Objetos como Argumentos]]

- [[#37. Method Overriding — Sobreescritura de métodos]]

- [[#38. ToString Method]]

- [[#39. Polimorfismo]]

- [[#40. Interfaces]]

- [[#41. Lists — Listas]]

- [[#42. Lista de Objetos]]

- [[#43. Getters y Setters]]

- [[#44. Auto Implemented Properties]]

- [[#45. Enums]]

- [[#46. Generics]]

- [[#47. Multithreading]]

- [[#48. Ejercicio — Par o Impar]]

- [[#49. Ejercicio — Total a Pagar]]

- [[#50. Ejercicio — Calificación por Teclado]]

  

---

  

## 1. Instalación de Visual Studio Community

  

**IDE recomendado:** Visual Studio Community (gratuito, de Microsoft)

  

**Pasos de instalación:**

1. Descargar desde el sitio oficial de Microsoft.

2. Seleccionar el **Workload**: `.NET desktop development`.

3. Instalar y configurar: elegir tema (Dark recomendado).

4. Al abrir: `Continue without code`.

  

**Crear un nuevo proyecto:**

- `File → New Project → C# Console Application`

- Darle nombre al proyecto y hacer clic en "Crear".

  

**Ajustar tamaño de fuente:**

- `Tools → Options → Environment → Fonts and Colors`

- Tamaño recomendado: 16 o 18.

  

> [!tip] El programa por defecto imprime `Hello World` con `Console.WriteLine`. Este es el punto de entrada `Main`.

  

---

  

## 2. Formato del Output y Comentarios

  

### Métodos de salida

  

| Método | Comportamiento |

|---|---|

| `Console.WriteLine("texto")` | Imprime y salta a nueva línea |

| `Console.Write("texto")` | Imprime sin saltar de línea |

  

### Escape sequences

  

| Secuencia | Efecto |

|---|---|

| `\t` | Tabulación |

| `\n` | Nueva línea |

| `\\` | Backslash |

| `\"` | Comillas dentro de string |

  

```csharp

Console.WriteLine("Hola\tMundo\nSegunda línea");

```

  

### Comentarios

  

```csharp

// Comentario de una línea

  

/* Comentario

   de múltiples líneas */

```

  

> [!note] Los comentarios no aparecen en el output. Se usan para documentar el código.

  

**Pausar la consola:**

```csharp

Console.ReadKey();

```

  

---

  

## 3. Variables en C#

  

> **Definición:** Una variable es un contenedor que almacena un valor en memoria. Tiene un **tipo de dato**, un **nombre** y un **valor**.

  

### Tipos de datos principales

  

| Tipo | Descripción | Ejemplo |

|---|---|---|

| `int` | Número entero | `int edad = 28;` |

| `double` | Número decimal | `double peso = 68.5;` |

| `bool` | Verdadero o falso | `bool activo = true;` |

| `char` | Un solo carácter | `char letra = 'A';` |

| `string` | Cadena de caracteres | `string nombre = "César";` |

  

### Declaración e inicialización

  

```csharp

// Declaración separada

int x;

x = 20;

  

// Declaración e inicialización juntas

int y = 5;

  

// Suma de variables

int z = x + y; // z = 25

```

  

> [!important] Usa nombres **significativos** para las variables. En lugar de `x`, usa `edad`, `precio`, `total`, etc.

  

### Operaciones de actualización

  

```csharp

int gatos = 3;

gatos = gatos + 1; // Forma estándar

gatos += 4;        // Shortcut

gatos++;           // Incremento en 1

gatos--;           // Decremento en 1

gatos *= 2;        // Multiplicar

gatos /= 2;        // Dividir

gatos %= 3;        // Módulo (resto)

```

  

> [!warning] **Integer division:** Si divides dos `int`, el resultado pierde los decimales. Usa `double` para resultados decimales.

  

---

  

## 4. Constantes en C#

  

> **Definición:** Una constante es un valor que **no puede modificarse** después de ser declarado. Se usa para valores fijos como PI, gravedad, velocidad de la luz.

  

```csharp

const double gravedad = 9.8;

const double PI = 3.14159;

```

  

> [!warning] Las constantes **siempre deben tener un valor** al declararse. Si intentas modificarlas, el compilador lanzará un error.

  

**¿Por qué usarlas?** Previenen errores accidentales de modificación y mejoran la seguridad del código.

  

---

  

## 5. Type Casting — Conversión de tipos

  

> **Definición:** Type Casting es el proceso de convertir un valor de un tipo de dato a otro.

  

Se usa la clase `Convert`:

  

```csharp

double gravedad = 9.8;

  

// double → int (se pierden los decimales)

int entero = Convert.ToInt32(gravedad); // = 10

  

// double → string

string texto = Convert.ToString(gravedad);

  

// string → bool (solo acepta "true" o "false")

string verdad = "true";

bool miBool = Convert.ToBoolean(verdad);

  

// Verificar el tipo de dato

Console.WriteLine(gravedad.GetType()); // System.Double

Console.WriteLine(entero.GetType());   // System.Int32

```

  

> [!warning] Si intentas convertir un `string` con más de un carácter a `char`, o un valor que no sea `"true"`/`"false"` a `bool`, el programa lanzará un error.

  

---

  

## 6. User Input — Entrada del usuario

  

```csharp

// Capturar texto

Console.Write("¿Cuál es tu nombre? ");

string nombre = Console.ReadLine();

Console.WriteLine("Tu nombre es: " + nombre);

  

// Capturar número entero

Console.Write("¿Cuál es tu edad? ");

int edad = Convert.ToInt32(Console.ReadLine());

Console.WriteLine("Tu edad es: " + edad);

  

// Capturar número decimal

double peso = Convert.ToDouble(Console.ReadLine());

```

  

> [!note] `Console.ReadLine()` siempre devuelve un `string`. Si necesitas un número, debes convertirlo con `Convert`.

  

> [!warning] Si el usuario ingresa texto donde se espera un número, el programa lanzará una excepción. Ver [[#24. Exception Handling]] para manejar este caso.

  

---

  

## 7. Operadores Aritméticos

  

| Operador | Descripción | Ejemplo | Resultado |

|---|---|---|---|

| `+` | Suma | `5 + 3` | `8` |

| `-` | Resta | `5 - 3` | `2` |

| `*` | Multiplicación | `5 * 3` | `15` |

| `/` | División | `5 / 2` | `2` (int) o `2.5` (double) |

| `%` | Módulo (resto) | `10 % 3` | `1` |

  

**Usos del operador módulo:**

- Verificar si un número es par: `numero % 2 == 0`

- Detectar divisibilidad.

  

---

  

## 8. Clase Math

  

La clase `Math` provee métodos para operaciones matemáticas avanzadas.

  

```csharp

double x = 5;

double y = 10;

  

Math.Pow(x, 2);      // Potencia: x² = 25

Math.Sqrt(x);        // Raíz cuadrada: √5 ≈ 2.236

Math.Round(5.7);     // Redondeo: 6

Math.Floor(5.7);     // Redondeo hacia abajo: 5

Math.Ceiling(5.4);   // Redondeo hacia arriba: 6

Math.Max(x, y);      // Valor máximo: 10

Math.Min(x, y);      // Valor mínimo: 5

Math.Abs(-10);       // Valor absoluto: 10

```

  

> [!tip] Explora más métodos escribiendo `Math.` en Visual Studio y revisando el autocompletado.

  

---

  

## 9. Números Aleatorios

  

```csharp

Random aleatorio = new Random();

  

// Número entero entre 1 y 6 (dado de 6 caras)

// El máximo es EXCLUSIVO, por eso se usa 7

int dado = aleatorio.Next(1, 7);

  

// Número entero entre 1 y 100

int numero = aleatorio.Next(1, 101);

  

// Número decimal entre 0.0 y 1.0

double decimal_rand = aleatorio.NextDouble();

  

// Generar múltiples números reutilizando el mismo objeto

int n1 = aleatorio.Next(1, 100);

int n2 = aleatorio.Next(1, 100);

int n3 = aleatorio.Next(1, 100);

```

  

> [!important] Solo se necesita **instanciar `Random` una vez**. Reutiliza el mismo objeto para generar múltiples números.

  

---

  

## 10. Ejercicio — Hipotenusa de un triángulo

  

**Fórmula:** `c = √(a² + b²)`

  

```csharp

Console.Write("Ingrese el lado a: ");

double a = Convert.ToDouble(Console.ReadLine());

  

Console.Write("Ingrese el lado b: ");

double b = Convert.ToDouble(Console.ReadLine());

  

double c = Math.Sqrt((a * a) + (b * b));

Console.WriteLine("La hipotenusa es: " + c);

```

  

**Ejemplo:** a = 10, b = 5 → hipotenusa ≈ 11.18

  

---

  

## 11. String Methods

  

```csharp

string fullName = "César Gaps";

  

// Convertir a mayúsculas / minúsculas

fullName = fullName.ToUpper();   // "CÉSAR GAPS"

fullName = fullName.ToLower();   // "césar gaps"

  

// Reemplazar caracteres

string phone = "555-123-456";

phone = phone.Replace("-", "/"); // "555/123/456"

phone = phone.Replace("-", "");  // "555123456" (eliminar guiones)

  

// Insertar texto

string user = fullName.Insert(0, "@"); // "@César Gaps"

  

// Longitud del string

int len = fullName.Length; // incluye espacios

  

// Substring (extraer parte del texto)

string nombre    = fullName.Substring(0, 5);  // "César"

string apellido  = fullName.Substring(6);     // "Gaps" (hasta el final)

string inicialN  = fullName.Substring(0, 1);  // "C"

string inicialA  = fullName.Substring(6, 1);  // "G"

```

  

> [!note] Los strings en C# son **inmutables**. Cada método devuelve un nuevo string; el original no se modifica. Debes guardar el resultado en una variable.

  

> [!tip] Los índices comienzan en **0**. El primer carácter es el índice 0.

  

---

  

## 12. If Statements

  

> **Propósito:** Ejecutar un bloque de código si una condición es verdadera, y otro bloque diferente si es falsa.

  

```csharp

int edad = 30;

  

if (edad > 100) {

    Console.WriteLine("Edad máxima superada");

} else if (edad >= 18) {

    Console.WriteLine("Te has inscrito");

} else if (edad < 2) {

    Console.WriteLine("Eres un bebé");

} else {

    Console.WriteLine("Tienes que ser mayor de 18");

}

```

  

### Operadores de comparación

  

| Operador | Significado |

|---|---|

| `==` | Igual a |

| `!=` | Diferente de |

| `>` | Mayor que |

| `<` | Menor que |

| `>=` | Mayor o igual que |

| `<=` | Menor o igual que |

  

> [!warning] `=` asigna un valor. `==` compara dos valores. ¡No los confundas!

  

> [!important] El **orden** de los `else if` importa. El programa evalúa de arriba a abajo y ejecuta solo el primer bloque cuya condición sea verdadera.

  

---

  

## 13. Switch Statements

  

> **Propósito:** Alternativa a múltiples `if/else if` cuando se evalúa una sola variable contra múltiples valores posibles.

  

```csharp

Console.Write("¿Qué día es hoy? ");

string dia = Console.ReadLine();

  

switch (dia) {

    case "lunes":

        Console.WriteLine("Es lunes");

        break;

    case "martes":

        Console.WriteLine("Es martes");

        break;

    case "miércoles":

        Console.WriteLine("Es miércoles");

        break;

    // ... resto de días

    default:

        Console.WriteLine(dia + " no es un día de la semana");

        break;

}

```

  

- Cada `case` termina con `break;`.

- `default` se ejecuta si ningún `case` hace match (es opcional).

  

---

  

## 14. Operadores Lógicos `&&` y `||`

  

| Operador | Nombre | Comportamiento |

|---|---|---|

| `&&` | AND (Y) | **Ambas** condiciones deben ser verdaderas |

| `\|\|` | OR (O) | Al menos **una** condición debe ser verdadera |

  

```csharp

double temperatura = 20;

  

// AND: temperatura debe estar entre 15 y 30

if (temperatura >= 15 && temperatura <= 30) {

    Console.WriteLine("Hace calor");

}

  

// OR: temperatura extrema (menor a -30 O mayor a 50)

if (temperatura <= -30 || temperatura >= 50) {

    Console.WriteLine("Temperatura extrema");

}

```

  

---

  

## 15. While Loops

  

> **Propósito:** Repetir un bloque de código **mientras** una condición sea verdadera.

  

```csharp

string nombre = "";

  

while (nombre == "") {

    Console.Write("Ingresa tu nombre: ");

    nombre = Console.ReadLine();

}

  

Console.WriteLine("Hola " + nombre);

```

  

> [!danger] **Bucle infinito:** Si la condición nunca se vuelve falsa, el programa no terminará. Asegúrate siempre de que la condición pueda volverse falsa.

>

> ```csharp

> while (1 == 1) { // Esto es infinito

>     Console.WriteLine("Soy un loop infinito");

> }

> ```

  

---

  

## 16. For Loops

  

> **Propósito:** Repetir código un **número definido de veces**. Es más controlado que el `while`.

  

**Sintaxis:**

```csharp

for (inicialización; condición; modificación) {

    // bloque de código

}

```

  

```csharp

// Contar del 1 al 10

for (int i = 1; i <= 10; i++) {

    Console.WriteLine(i);

}

  

// Contar de 2 en 2

for (int i = 1; i <= 10; i += 2) {

    Console.WriteLine(i); // 1, 3, 5, 7, 9

}

  

// Cuenta regresiva

for (int i = 10; i > 0; i--) {

    Console.Write(i + " ");

}

Console.WriteLine("¡Despegue!");

```

  

> [!note] La variable `i` (de *index* o *iteration*) es la más usada por convención. También se usan `j`, `k`, `x`.

  

---

  

## 17. Nested Loops — Bucles anidados

  

> **Definición:** Un bucle dentro de otro bucle. El bucle **interno** se ejecuta completamente por cada iteración del bucle **externo**.

  

**Aplicaciones:** matrices, tablas, patrones visuales.

  

```csharp

// Crear un rectángulo de # (5 filas x 4 columnas)

int filas = 5;

int columnas = 4;

  

for (int i = 0; i < filas; i++) {

    for (int j = 0; j < columnas; j++) {

        Console.Write("#");

    }

    Console.WriteLine(); // nueva línea al terminar cada fila

}

```

  

```csharp

// Triángulo rectángulo con asteriscos

int n = 5;

for (int i = 1; i <= n; i++) {

    for (int j = 1; j <= i; j++) {

        Console.Write("* ");

    }

    Console.WriteLine();

}

// Resultado:

// *

// * *

// * * *

// * * * *

// * * * * *

```

  

> [!tip] Por convención, el bucle externo usa `i` y el interno usa `j`.

  

---

  

## 18. Arrays

  

> **Definición:** Estructura que almacena **múltiples valores del mismo tipo** en una única variable. Tiene tamaño **fijo**.

  

```csharp

// Declaración e inicialización

string[] colores = { "verde", "azul", "rojo" };

  

// Declaración con tamaño fijo y asignación posterior

string[] frutas = new string[3];

frutas[0] = "manzana";

frutas[1] = "naranja";

frutas[2] = "pera";

  

// Acceder a elementos (índices desde 0)

Console.WriteLine(colores[0]); // "verde"

Console.WriteLine(colores[1]); // "azul"

  

// Modificar un elemento

colores[0] = "blanco";

  

// Recorrer con for usando la propiedad Length

for (int i = 0; i < colores.Length; i++) {

    Console.WriteLine(colores[i]);

}

```

  

> [!warning] Si intentas acceder a un índice fuera del rango, obtendrás una excepción `IndexOutOfRangeException`.

  

---

  

## 19. Foreach Loop

  

> **Propósito:** Forma simplificada de iterar sobre todos los elementos de un array o colección.

  

```csharp

string[] colores = { "verde", "azul", "rojo" };

  

foreach (string color in colores) {

    Console.WriteLine(color);

}

```

  

**Comparación `for` vs `foreach`:**

  

| Característica | `for` | `foreach` |

|---|---|---|

| Flexibilidad | Alta (puede ir hacia atrás, saltar) | Baja (solo avanza secuencialmente) |

| Simplicidad | Más verboso | Más simple y legible |

| Acceso al índice | Sí | No |

  

> [!tip] Usa `foreach` cuando solo necesitas leer todos los elementos. Usa `for` cuando necesitas el índice o control del orden.

  

---

  

## 20. Methods — Métodos

  

> **Definición:** Segmento de código reutilizable que se ejecuta cuando es **llamado/invocado**.

  

```csharp

// Definición del método (fuera del Main)

static void TocToc(string amigo, int veces) {

    Console.WriteLine("Toc toc toc " + amigo);

    Console.WriteLine("Tocaste " + veces + " veces");

}

  

// Llamada al método (dentro del Main)

string nombre = "Gaps";

int numero = 3;

TocToc(nombre, numero);

TocToc(nombre, numero); // reutilizable

```

  

**Conceptos clave:**

- **Parámetros:** Variables declaradas en la firma del método que reciben valores.

- **Argumentos:** Los valores reales que se pasan al invocar el método.

- El nombre de los parámetros no importa; lo importante es el **tipo de dato y el orden**.

  

> [!note] Los métodos no pueden acceder directamente a variables de otros métodos. Usa parámetros para pasar información.

  

---

  

## 21. Return Keyword

  

> **Propósito:** Terminar la ejecución de un método y, opcionalmente, **devolver un valor** al lugar donde fue invocado.

  

```csharp

// Método que devuelve un double

static double Multiplicar(double x, double y) {

    return x * y;

}

  

// Uso en el Main

Console.Write("Primer número: ");

double x = Convert.ToDouble(Console.ReadLine());

Console.Write("Segundo número: ");

double y = Convert.ToDouble(Console.ReadLine());

  

double resultado = Multiplicar(x, y);

Console.WriteLine("Resultado: " + resultado);

```

  

**Regla:** Si el método devuelve un valor, debes reemplazar `void` con el tipo de dato que retorna (`int`, `double`, `string`, etc.).

  

| Declaración | Significado |

|---|---|

| `static void Metodo()` | No devuelve nada |

| `static int Metodo()` | Devuelve un `int` |

| `static double Metodo()` | Devuelve un `double` |

| `static string Metodo()` | Devuelve un `string` |

  

---

  

## 22. Method Overloading — Sobrecarga de métodos

  

> **Definición:** Crear múltiples métodos con el **mismo nombre** pero con **parámetros distintos**.

  

El compilador distingue cuál usar según los argumentos que recibe. La combinación de nombre + parámetros se llama **firma del método** (method signature).

  

```csharp

static double Multiplicar(double a, double b) {

    return a * b;

}

  

// Mismo nombre, diferente cantidad de parámetros

static double Multiplicar(double a, double b, double c) {

    return a * b * c;

}

  

// Uso

Console.WriteLine(Multiplicar(2, 3));       // 6

Console.WriteLine(Multiplicar(1, 2, 3));    // 6

```

  

> [!important] Cada método debe tener una **firma única**. No pueden existir dos métodos con exactamente el mismo nombre y los mismos parámetros.

  

---

  

## 23. Params Keyword

  

> **Propósito:** Permite que un método acepte un **número variable de argumentos** del mismo tipo.

  

```csharp

static double CalcularTotal(params double[] precios) {

    double total = 0;

    foreach (double precio in precios) {

        total += precio;

    }

    return total;

}

  

// Uso con cualquier cantidad de argumentos

Console.WriteLine(CalcularTotal(10.5));                  // 1 precio

Console.WriteLine(CalcularTotal(10.5, 20.0, 5.99));     // 3 precios

Console.WriteLine(CalcularTotal(1, 2, 3, 4, 5, 6));     // 6 precios

```

  

> [!tip] `params` es especialmente útil cuando no sabes de antemano cuántos argumentos recibirá el método.

  

---

  

## 24. Exception Handling — Manejo de errores

  

> **Definición:** Un `exception` es un error que ocurre durante la **ejecución** del programa. Se puede capturar y manejar para evitar que el programa se interrumpa.

  

```csharp

try {

    Console.Write("Número 1: ");

    int a = Convert.ToInt32(Console.ReadLine());

    Console.Write("Número 2: ");

    int b = Convert.ToInt32(Console.ReadLine());

    int resultado = a / b;

    Console.WriteLine("Resultado: " + resultado);

}

catch (FormatException e) {

    Console.WriteLine("Error: Solo escribe números.");

}

catch (DivideByZeroException e) {

    Console.WriteLine("Error: No puedes dividir entre cero.");

}

catch (Exception e) {

    Console.WriteLine("Algo ocurrió: " + e.Message);

}

finally {

    Console.WriteLine("Gracias por usar el programa.");

}

```

  

| Bloque | Función |

|---|---|

| `try` | Contiene el código que podría generar errores |

| `catch` | Captura y maneja un tipo específico de excepción |

| `finally` | Siempre se ejecuta, ocurra o no un error |

  

> [!tip] **Buena práctica:** Captura excepciones específicas primero y luego usa `catch (Exception e)` al final como red de seguridad general.

  

---

  

## 25. Operador Condicional Ternario

  

> **Propósito:** Simplificar un `if/else` de una sola línea.

  

**Sintaxis:**

```

condicion ? valor_si_verdadero : valor_si_falso

```

  

```csharp

int edad = 21;

  

// Con if/else (tradicional)

string mensaje;

if (edad >= 18) {

    mensaje = "Es mayor de edad";

} else {

    mensaje = "Es menor de edad";

}

  

// Con operador ternario (simplificado)

string mensaje = edad >= 18 ? "Es mayor de edad" : "Es menor de edad";

  

Console.WriteLine(mensaje);

```

  

> [!tip] Úsalo solo cuando la condición y los valores sean simples. Para lógica compleja, el `if/else` es más legible.

  

---

  

## 26. String Interpolation

  

> **Propósito:** Insertar variables o expresiones directamente dentro de un string usando `$` y `{}`.

  

```csharp

string nombre = "César";

string apellido = "Gaps";

int edad = 20;

  

// Concatenación tradicional (tedioso)

Console.WriteLine("Hola " + nombre + " " + apellido + ". Tu edad es " + edad + " años.");

  

// String Interpolation (más claro)

Console.WriteLine($"Hola {nombre} {apellido}. Tu edad es {edad} años.");

  

// Formato con espaciado

Console.WriteLine($"Tu edad es {edad,7} años.");   // espacio antes del número

Console.WriteLine($"Tu edad es {edad,-7} años.");  // espacio después del número

```

  

> [!note] Coloca `$` antes de las comillas del string y usa `{}` como placeholder para las variables.

  

---

  

## 27. Multidimensional Arrays

  

> **Definición:** Array de arrays. Permite representar **tablas** (2D), **cubos** (3D) o estructuras más complejas.

  

```csharp

// Array 2D (tabla) — estacionamiento de autos

string[,] estacionamiento = {

    { "Ford", "CRV", "Corolla" },

    { "Mustang", "HR-V", "Camry" },

    { "Bronco", "Pilot", "Prius" }

};

  

// Acceder: [fila, columna]

Console.WriteLine(estacionamiento[0, 1]); // "CRV"

  

// Modificar un elemento

estacionamiento[0, 1] = "Honda Accord";

estacionamiento[2, 2] = "Prius";

  

// Recorrer con foreach

foreach (string carro in estacionamiento) {

    Console.Write(carro + " ");

}

  

// Recorrer con bucles anidados (como grid)

for (int i = 0; i < estacionamiento.GetLength(0); i++) {   // filas

    for (int j = 0; j < estacionamiento.GetLength(1); j++) { // columnas

        Console.Write(estacionamiento[i, j] + "\t");

    }

    Console.WriteLine();

}

```

  

> [!tip] `GetLength(0)` devuelve el número de **filas**. `GetLength(1)` devuelve el número de **columnas**.

  

---

  

## 28. Clases en C#

  

> **Definición:** Una clase es un **plano** o plantilla para crear objetos. Agrupa datos y comportamientos relacionados.

  

```csharp

// Definición de una clase (fuera de Program)

class Mensajes {

    public static void Hola() {

        Console.WriteLine("Hola, bienvenido");

    }

    public static void Cargando() {

        Console.WriteLine("Cargando, por favor espera...");

    }

    public static void Adios() {

        Console.WriteLine("Gracias por ver el video");

    }

}

  

// Uso en el Main

Mensajes.Hola();

Mensajes.Cargando();

Mensajes.Adios();

```

  

**Reglas:**

- Para que los métodos sean accesibles desde fuera: `public`.

- Si la clase no necesita ser instanciada: usa `static`.

- Puedes crear clases en archivos `.cs` separados.

  

---

  

## 29. Objetos en C#

  

> **Definición:** Un objeto es una **instancia de una clase**. La clase es el plano; el objeto es la cosa construida.

  

```csharp

class Humano {

    public string nombre;

    public int edad;

  

    public void Comer() {

        Console.WriteLine(nombre + " está comiendo");

    }

    public void Estudiar() {

        Console.WriteLine(nombre + " está estudiando");

    }

}

  

// Crear instancias (objetos)

Humano humano1 = new Humano();

humano1.nombre = "Ted";

humano1.edad = 35;

humano1.Comer();     // "Ted está comiendo"

humano1.Estudiar();  // "Ted está estudiando"

  

Humano humano2 = new Humano();

humano2.nombre = "Robin";

humano2.edad = 30;

humano2.Comer();

```

  

**Conceptos:**

- **Propiedades/Campos:** Lo que el objeto **tiene** (datos).

- **Métodos:** Lo que el objeto **puede hacer** (acciones).

  

---

  

## 30. Constructores

  

> **Definición:** Método especial que se llama automáticamente al crear una instancia de una clase. Sirve para inicializar los campos del objeto.

  

```csharp

class Humano {

    public string nombre;

    public int edad;

  

    // Constructor

    public Humano(string nombre, int edad) {

        this.nombre = nombre; // 'this' se refiere al objeto actual

        this.edad = edad;

    }

  

    public void Comer() {

        Console.WriteLine(nombre + " está comiendo");

    }

}

  

// Uso: se pasan los valores en el constructor

Humano humano1 = new Humano("Ted", 35);

Humano humano2 = new Humano("Robin", 30);

humano1.Comer();

```

  

> [!note] `this` hace referencia a la instancia actual del objeto. Se usa para diferenciar entre el campo de la clase y el parámetro del constructor cuando tienen el mismo nombre.

  

---

  

## 31. Static — Variables y métodos estáticos

  

> **Definición:** Los miembros `static` pertenecen a la **clase en sí**, no a objetos individuales. Son compartidos por todas las instancias.

  

```csharp

class Carro {

    public string modelo;

    public static int numeroDeCarro = 0; // compartido por todos

  

    public Carro(string modelo) {

        this.modelo = modelo;

        numeroDeCarro++; // se incrementa con cada nuevo carro

    }

  

    public static void IniciarCarrera() {

        Console.WriteLine("¡La carrera ha comenzado!");

    }

}

  

Carro c1 = new Carro("Supra");

Carro c2 = new Carro("Civic");

Carro c3 = new Carro("Mustang");

  

Console.WriteLine(Carro.numeroDeCarro); // 3 (acceso por la clase, no por el objeto)

Carro.IniciarCarrera();                 // método estático

```

  

**Analogía:** Similar a la clase `Math`. No creamos `new Math()`, simplemente usamos `Math.Sqrt()`, `Math.Pow()`, etc.

  

---

  

## 32. Overloaded Constructors — Constructores sobrecargados

  

> **Propósito:** Tener múltiples constructores con el mismo nombre pero distintos parámetros, para mayor **flexibilidad al crear objetos**.

  

```csharp

class Libro {

    public string titulo;

    public string autor;

    public int año;

    public string genero;

  

    // Constructor completo

    public Libro(string titulo, string autor, int año, string genero) {

        this.titulo = titulo;

        this.autor = autor;

        this.año = año;

        this.genero = genero;

    }

  

    // Constructor parcial (sin género)

    public Libro(string titulo, string autor, int año) {

        this.titulo = titulo;

        this.autor = autor;

        this.año = año;

    }

  

    // Constructor mínimo (solo título y autor)

    public Libro(string titulo, string autor) {

        this.titulo = titulo;

        this.autor = autor;

    }

  

    // Constructor con solo el título

    public Libro(string titulo) {

        this.titulo = titulo;

    }

}

  

// Uso con diferentes constructores

Libro libro1 = new Libro("1984", "George Orwell", 1949, "Ficción distópica");

Libro libro2 = new Libro("El nombre del viento", "Patrick Rothfuss", 2007);

Libro libro3 = new Libro("El próximo bestseller");

```

  

---

  

## 33. Herencia

  

> **Definición:** Mecanismo por el cual una clase **hija** recibe automáticamente los campos y métodos de una clase **padre**.

  

```csharp

// Clase padre (superclase / clase base)

class Animal {

    public int edad = 0;

  

    public void Sonido() {

        Console.WriteLine("El animal está haciendo un sonido");

    }

}

  

// Clases hijas — heredan con ':'

class Perro : Animal {

    public int patas = 4;

}

  

class Pajaro : Animal {

    public int patas = 2;

}

  

class Serpiente : Animal {

    public int patas = 0;

}

  

// Uso

Perro perro = new Perro();

Console.WriteLine(perro.edad);  // heredado de Animal

Console.WriteLine(perro.patas); // propio de Perro

perro.Sonido();                 // heredado de Animal

```

  

**Ventaja:** Si necesitas agregar un método `Comer()` a todos los animales, solo lo defines una vez en la clase `Animal`.

  

---

  

## 34. Clases Abstractas

  

> **Definición:** Clase que no puede ser **instanciada directamente**. Sirve solo como base para otras clases.

  

```csharp

abstract class Animal {

    public string nombre;

  

    // Método normal (heredado tal cual)

    public void Comer() {

        Console.WriteLine(nombre + " está comiendo");

    }

}

  

class Leon : Animal {

    public int patas = 4;

}

  

// Esto genera error — no se puede instanciar una clase abstracta

// Animal a = new Animal(); ❌

  

// Esto sí funciona

Leon leon = new Leon();

leon.nombre = "Simba";

leon.Comer(); // "Simba está comiendo"

```

  

> [!important] Usar `abstract` evita crear objetos de clases "incompletas" o genéricas. Las clases hijas heredan sus métodos y pueden agregar los propios.

  

---

  

## 35. Array de Objetos

  

```csharp

class Carro {

    public string modelo;

    public Carro(string modelo) {

        this.modelo = modelo;

    }

}

  

// Forma 1: objetos separados y luego asignados al array

Carro carro1 = new Carro("Audi");

Carro carro2 = new Carro("Mustang");

Carro carro3 = new Carro("Bronco");

  

Carro[] garage = new Carro[3];

garage[0] = carro1;

garage[1] = carro2;

garage[2] = carro3;

  

// Forma 2: objetos anónimos directo en el array

Carro[] garage = {

    new Carro("Audi"),

    new Carro("Mustang"),

    new Carro("Bronco")

};

  

// Recorrer el array de objetos

foreach (Carro carro in garage) {

    Console.WriteLine(carro.modelo);

}

```

  

---

  

## 36. Objetos como Argumentos

  

```csharp

class Carro {

    public string modelo;

    public string color;

  

    public Carro(string modelo, string color) {

        this.modelo = modelo;

        this.color = color;

    }

}

  

// Método que recibe un objeto como argumento y modifica su color

static void CambiarColor(Carro carro, string nuevoColor) {

    carro.color = nuevoColor;

}

  

// Método que crea y devuelve una copia del objeto

static Carro Copiar(Carro carro) {

    return new Carro(carro.modelo, carro.color);

}

  

// Uso

Carro auto1 = new Carro("Challenger", "Rojo");

CambiarColor(auto1, "Amarillo");

Console.WriteLine(auto1.modelo + " " + auto1.color); // Challenger Amarillo

  

Carro auto2 = Copiar(auto1);

Console.WriteLine(auto2.modelo + " " + auto2.color); // Challenger Amarillo

```

  

---

  

## 37. Method Overriding — Sobreescritura de métodos

  

> **Propósito:** Redefinir un método heredado en la clase hija para darle un comportamiento específico.

  

```csharp

class Animal {

    // 'virtual' permite que las clases hijas lo sobrescriban

    public virtual void Sonido() {

        Console.WriteLine("El animal está haciendo un sonido");

    }

}

  

class Perro : Animal {

    // 'override' indica que estamos sobreescribiendo el método

    public override void Sonido() {

        Console.WriteLine("El perro hace: Guau");

    }

}

  

class Gato : Animal {

    public override void Sonido() {

        Console.WriteLine("El gato hace: Miau");

    }

}

  

// Uso

Perro perro = new Perro();

Gato gato = new Gato();

perro.Sonido(); // "El perro hace: Guau"

gato.Sonido();  // "El gato hace: Miau"

```

  

**Requisitos:**

- El método en la clase padre debe ser `virtual`, `abstract` o `override`.

- El método en la clase hija debe usar la palabra `override`.

  

---

  

## 38. ToString Method

  

> **Definición:** Método inherente de **todos los objetos** en C#. Por defecto devuelve el namespace y tipo del objeto. Se puede sobreescribir para mostrar información útil.

  

```csharp

class Carro {

    public string marca;

    public string modelo;

    public int año;

    public string color;

  

    public Carro(string marca, string modelo, int año, string color) {

        this.marca = marca;

        this.modelo = modelo;

        this.año = año;

        this.color = color;

    }

  

    // Sobreescribir ToString para mostrar info útil

    public override string ToString() {

        return $"Este es un {marca} {modelo} del año {año} color {color}";

    }

}

  

Carro carro = new Carro("Ford", "Bronco", 2024, "Amarillo");

Console.WriteLine(carro); // llama a ToString automáticamente

// Output: "Este es un Ford Bronco del año 2024 color Amarillo"

```

  

> [!tip] No necesitas escribir `carro.ToString()` explícitamente. Al pasar el objeto a `Console.WriteLine()`, C# llama a `ToString()` automáticamente.

  

---

  

## 39. Polimorfismo

  

> **Definición:** (del griego "muchas formas") Los objetos pueden ser identificados por **más de un tipo**. Un objeto de una clase hija también es del tipo de la clase padre.

  

```csharp

class Vehiculo {

    public virtual void Avanzar() {

        Console.WriteLine("El vehículo se mueve");

    }

}

  

class Carro : Vehiculo {

    public override void Avanzar() {

        Console.WriteLine("El coche se está moviendo");

    }

}

  

class Bicicleta : Vehiculo {

    public override void Avanzar() {

        Console.WriteLine("La bicicleta se está moviendo");

    }

}

  

class Barco : Vehiculo {

    public override void Avanzar() {

        Console.WriteLine("El barco se está moviendo");

    }

}

  

// El array puede ser de tipo 'Vehiculo' porque todos heredan de él

Vehiculo[] vehiculos = {

    new Carro(),

    new Bicicleta(),

    new Barco()

};

  

foreach (Vehiculo vehiculo in vehiculos) {

    vehiculo.Avanzar(); // cada uno usa su propio método

}

```

  

**Ventaja clave:** Puedes tratar objetos de distintos tipos de manera uniforme, usando la clase base como tipo común.

  

---

  

## 40. Interfaces

  

> **Definición:** Un **contrato** que define qué métodos debe implementar una clase. Una clase puede implementar **múltiples interfaces** (a diferencia de la herencia simple).

  

```csharp

// Convención: los nombres de interfaces empiezan con 'I'

interface IVehiculo {

    void Conducir(); // solo declaración, sin implementación

}

  

interface IReparable {

    void Reparar();

}

  

// Una clase puede implementar múltiples interfaces

class Carro : IVehiculo, IReparable {

    public void Conducir() {

        Console.WriteLine("El coche está conduciendo");

    }

    public void Reparar() {

        Console.WriteLine("El coche está siendo reparado");

    }

}

  

class Motocicleta : IVehiculo {

    public void Conducir() {

        Console.WriteLine("La motocicleta está siendo conducida");

    }

}

  

class Mecanico : IReparable {

    public void Reparar() {

        Console.WriteLine("El mecánico está reparando el vehículo");

    }

}

```

  

**Diferencias con Herencia:**

  

| | Herencia | Interfaz |

|---|---|---|

| Cantidad | Solo una clase padre | Múltiples interfaces |

| Implementación | Puede tener código en el padre | Solo declara, no implementa |

| Propósito | Reutilizar código | Definir contratos/comportamientos |

  

---

  

## 41. Lists — Listas

  

> **Definición:** Colección dinámica similar a un array, pero con tamaño **flexible** (puede crecer o reducirse en tiempo de ejecución).

  

```csharp

using System.Collections.Generic; // necesario para listas

  

List<string> mascotas = new List<string>();

  

// Agregar elementos

mascotas.Add("gato");

mascotas.Add("perro");

mascotas.Add("conejo");

mascotas.Add("hamster"); // puede agregar ilimitadamente

  

// Acceder por índice

Console.WriteLine(mascotas[0]); // "gato"

  

// Eliminar un elemento

mascotas.Remove("hamster");

  

// Insertar en posición específica

mascotas.Insert(1, "pez"); // inserta "pez" en el índice 1

  

// Propiedades y métodos útiles

Console.WriteLine(mascotas.Count);              // número de elementos

Console.WriteLine(mascotas.IndexOf("gato"));    // índice de "gato"

Console.WriteLine(mascotas.Contains("perro"));  // true/false

  

mascotas.Sort();    // ordenar alfabéticamente

mascotas.Reverse(); // invertir el orden

mascotas.Clear();   // vaciar la lista

  

// Convertir lista a array

string[] arr = mascotas.ToArray();

```

  

**Array vs Lista:**

  

| | Array | List |

|---|---|---|

| Tamaño | Fijo | Dinámico |

| Performance | Más rápido | Algo más lento |

| Flexibilidad | Baja | Alta |

  

---

  

## 42. Lista de Objetos

  

```csharp

class Book {

    public string titulo;

  

    public Book(string titulo) {

        this.titulo = titulo;

    }

  

    public override string ToString() {

        return titulo;

    }

}

  

// Lista de objetos Book

List<Book> libros = new List<Book>();

  

Book libro1 = new Book("El Principito");

libros.Add(libro1);

libros.Add(new Book("100 años de soledad")); // objeto anónimo

libros.Add(new Book("Don Quijote de la Mancha"));

  

// Recorrer y mostrar

foreach (Book libro in libros) {

    Console.WriteLine(libro); // llama a ToString()

}

```

  

> [!tip] Si sobreescribes `ToString()` en tu clase, puedes usar el objeto directamente en `Console.WriteLine()` y se mostrará el texto que definiste.

  

---

  

## 43. Getters y Setters

  

> **Propósito:** Controlar el **acceso y modificación** de campos privados de una clase. Parte del concepto de **encapsulación**.

  

```csharp

class Persona {

    private int edad; // campo privado

  

    // Propiedad con getter y setter

    public int Edad {

        get { return edad; } // devuelve el valor

        set {

            if (value > 120) edad = 120;      // límite superior

            else if (value < 0) edad = 0;     // límite inferior

            else edad = value;

        }

    }

  

    public Persona(int edad) {

        this.Edad = edad; // usa el setter para validar

    }

}

  

Persona p = new Persona(30);

Console.WriteLine(p.Edad); // 30

  

p.Edad = 200; // el setter lo limita a 120

Console.WriteLine(p.Edad); // 120

  

p.Edad = -5;  // el setter lo limita a 0

Console.WriteLine(p.Edad); // 0

```

  

> [!note] Por convención, el nombre de la propiedad es igual al del campo pero con la primera letra en **mayúscula** (`edad` → `Edad`).

  

---

  

## 44. Auto Implemented Properties

  

> **Propósito:** Atajo para crear propiedades simples cuando **no se necesita lógica adicional** en el getter/setter.

  

```csharp

class Carro {

    // Forma tradicional (campo + propiedad manual)

    private string _modelo;

    public string Modelo {

        get { return _modelo; }

        set { _modelo = value; }

    }

  

    // Forma simplificada: Auto-implemented property

    // C# genera el campo privado automáticamente

    public string ModeloAuto { get; set; }

  

    public Carro(string modelo) {

        this.ModeloAuto = modelo;

    }

}

  

Carro c = new Carro("Mustang");

Console.WriteLine(c.ModeloAuto); // "Mustang"

```

  

> [!tip] Usa auto-implemented properties cuando no necesitas validación ni lógica adicional. Para casos con reglas de negocio, usa getters/setters completos.

  

---

  

## 45. Enums

  

> **Definición:** Conjunto de **valores constantes con nombre**, útil para representar opciones predefinidas que no cambian.

  

```csharp

// Enum con valores por defecto (0, 1, 2...)

enum DiaSemana {

    Lunes,   // = 0

    Martes,  // = 1

    Miercoles, // = 2

    Jueves,

    Viernes,

    Sabado,

    Domingo

}

  

// Enum con valores personalizados

enum DiaSemana {

    Lunes = 1,

    Martes = 2,

    Miercoles = 3,

    Jueves = 4,

    Viernes = 5,

    Sabado = 6,

    Domingo = 7

}

  

enum Horarios {

    Mañana = 8,

    Tarde = 12,

    Noche = 18

}

  

// Acceder a un valor

Console.WriteLine(DiaSemana.Miercoles);       // "Miercoles"

int numeroDia = (int)DiaSemana.Miercoles;     // Convertir a int: 3

int horaInicio = (int)Horarios.Tarde;          // 12

  

// Usar en métodos

static void MostrarHorario(DiaSemana dia, Horarios horario) {

    Console.WriteLine($"El día {dia} el horario comienza a las {(int)horario}:00 horas");

}

  

MostrarHorario(DiaSemana.Lunes, Horarios.Mañana);

MostrarHorario(DiaSemana.Viernes, Horarios.Tarde);

```

  

---

  

## 46. Generics

  

> **Propósito:** Escribir código **reutilizable** que funciona con cualquier tipo de dato, sin duplicar métodos.

  

```csharp

int[]    intArray    = { 1, 2, 3 };

double[] doubleArray = { 1.0, 2.0, 3.0 };

string[] stringArray = { "a", "b", "c" };

  

// Sin generics: necesitarías 3 métodos diferentes

// Con generics: un solo método para todos

static void MostrarElementos<T>(T[] array) {

    foreach (T item in array) {

        Console.Write(item + " ");

    }

    Console.WriteLine();

}

  

// El mismo método funciona para los tres tipos

MostrarElementos(intArray);    // 1 2 3

MostrarElementos(doubleArray); // 1 2 3

MostrarElementos(stringArray); // a b c

```

  

**Desglose del método genérico:**

- `<T>` es el **marcador de tipo** (placeholder). `T` es una convención; puedes usar cualquier nombre.

- Cuando llamas al método, `T` se reemplaza automáticamente por el tipo del argumento.

  

> [!note] `List<T>` en C# es un ejemplo de generics integrado. Cuando escribes `List<string>` o `List<int>`, estás usando generics.

  

---

  

## 47. Multithreading

  

> **Definición:** Ejecutar **múltiples tareas simultáneamente** usando diferentes hilos (threads) de ejecución.

  

```csharp

using System.Threading;

  

// Obtener y nombrar el thread principal

Thread.CurrentThread.Name = "MainThread";

Console.WriteLine("Thread actual: " + Thread.CurrentThread.Name);

  

// Métodos que correrán en diferentes threads

static void Countdown(string timerName) {

    for (int i = 10; i > 0; i--) {

        Console.WriteLine($"{timerName}: {i} segundos");

        Thread.Sleep(1000); // pausa 1 segundo

    }

    Console.WriteLine($"{timerName} completo");

}

  

static void CountUp(string timerName) {

    for (int i = 0; i <= 10; i++) {

        Console.WriteLine($"{timerName}: {i} segundos");

        Thread.Sleep(1000);

    }

    Console.WriteLine($"{timerName} completo");

}

  

// Crear e iniciar threads con lambda expressions

Thread thread1 = new Thread(() => Countdown("Timer 1"));

Thread thread2 = new Thread(() => CountUp("Timer 2"));

  

thread1.Start(); // ambos corren simultáneamente

thread2.Start();

```

  

> [!note] `Thread.Sleep(1000)` pausa el thread actual por 1000 milisegundos (1 segundo).

  

**Lambda expression** `() => Metodo("arg")` se usa para pasar argumentos al thread, ya que el constructor de `Thread` no acepta parámetros directamente.

  

---

  

## 48. Ejercicio — Par o Impar

  

```csharp

Console.Write("Ingresa un número: ");

int numero = Convert.ToInt32(Console.ReadLine());

  

if (numero % 2 == 0) {

    Console.WriteLine($"El número {numero} es par");

} else {

    Console.WriteLine($"El número {numero} es impar");

}

```

  

**Lógica:** Si el **módulo** (resto de dividir entre 2) es 0, el número es par.

  

---

  

## 49. Ejercicio — Calcular Total a Pagar de Artículos

  

```csharp

int n;

int cantidad;

double precio;

double total = 0;

  

Console.Write("¿Cuántos artículos desea ingresar? ");

n = Convert.ToInt32(Console.ReadLine());

  

for (int i = 1; i <= n; i++) {

    Console.Write($"Ingrese la cantidad del artículo {i}: ");

    cantidad = Convert.ToInt32(Console.ReadLine());

  

    Console.Write($"Ingrese el precio del artículo {i}: ");

    precio = Convert.ToDouble(Console.ReadLine());

  

    total += cantidad * precio;

}

  

Console.WriteLine($"Total a pagar: ${total}");

```

  

**Ejemplo de ejecución:**

- Artículo 1: cantidad=5, precio=15 → subtotal=75

- Artículo 2: cantidad=10, precio=120 → subtotal=1200

- Artículo 3: cantidad=4, precio=35 → subtotal=140

- **Total: $1415**

  

---

  

## 50. Ejercicio — Calificación por Teclado

  

```csharp

int calificacion;

  

Console.Write("Ingresa tu calificación (0-10): ");

calificacion = int.Parse(Console.ReadLine());

  

if (calificacion < 0 || calificacion > 10) {

    Console.WriteLine("Error: calificación fuera del rango permitido");

} else if (calificacion == 10) {

    Console.WriteLine("Excelente");

} else if (calificacion == 9) {

    Console.WriteLine("Muy bien");

} else if (calificacion == 8) {

    Console.WriteLine("Bien");

} else if (calificacion == 7) {

    Console.WriteLine("Regular");

} else if (calificacion >= 0 && calificacion <= 6) {

    Console.WriteLine("No acreditado");

}

```

  

---

  

## Resumen — Conceptos Clave del Curso

  

### Fundamentos

- Variables, constantes, tipos de datos

- Operadores aritméticos y lógicos

- Entrada/salida de usuario

- Conversión de tipos (Type Casting)

  

### Control de flujo

- `if / else if / else`

- `switch`

- Operador ternario `? :`

  

### Bucles

- `while` — repetición condicional

- `for` — repetición controlada

- `foreach` — recorrido de colecciones

- Bucles anidados (nested loops)

  

### Métodos

- Definición, parámetros y argumentos

- `return` — devolver valores

- Method Overloading

- `params` — parámetros flexibles

  

### Manejo de datos

- Arrays (fijos)

- Listas (`List<T>`) — dinámicas

- Arrays multidimensionales

- String methods

  

### POO (Programación Orientada a Objetos)

- **Clases** — planos/plantillas

- **Objetos** — instancias de clases

- **Constructores** — inicialización automática

- **`static`** — miembros de la clase, no del objeto

- **Herencia** — reutilización de código entre clases

- **Clases abstractas** — bases no instanciables

- **Method Overriding** — redefinir métodos heredados

- **Polimorfismo** — objetos de múltiples tipos

- **Interfaces** — contratos de comportamiento

- **Encapsulación** — getters/setters

  

### Temas avanzados

- Generics `<T>` — código reutilizable para cualquier tipo

- Multithreading — ejecución paralela

- Exception Handling — manejo de errores

- Enums — conjuntos de valores constantes

- Auto-implemented properties

  

---

  

*Apuntes generados a partir del curso completo de C# desde cero.*