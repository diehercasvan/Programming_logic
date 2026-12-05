# 📝 TRES PARCIALES REDISEÑADOS — 120 MINUTOS / 100 PUNTOS

**Ajustes aplicados:**

- ⏱️ **Duración: 2 h 00 min** (no 2 horas).
- 🎯 **Puntaje total: 100 puntos** con valor asignado por sección.
- 🔁 **Ciclos más cortos:** 3 iteraciones (Parical 1), 4 (Parcial 2), 4 (Parcial 3).
- 📊 **Vectores más pequeños:** 3–4 elementos.
- ✅ **Tablas de verdad con valores ya indicados:** el estudiante solo completa la columna de resultado (V/F), no inventa los datos.
- 🧪 **Prueba de escritorio acotada:** se dan los datos de entrada exactos y se pide completar la tabla.
- 📐 **Diagrama de flujo simplificado:** solo se exige el flujo principal (sin ramas internas menores).

---

## ⏱️ DISTRIBUCIÓN DEL TIEMPO (90 MINUTOS)

| Actividad                                      |  Tiempo sugerido  |    Puntos    |
| :--------------------------------------------- | :---------------: | :-----------: |
| Lectura y análisis del enunciado              |       5 min       |      —      |
| Declaración de variables y tipos              |       5 min       |      10      |
| Pseudocódigo (ciclo + vector + condicionales) |      25 min      |      30      |
| Diagrama de flujo (flujo principal)            |      25 min      |      15      |
| Prueba de escritorio (tabla de 4–5 filas)     |      25 min      |      20      |
| Tablas de verdad (valores ya dados)            |      25 min      |      15      |
| Verificación y conclusión                    |      10 min      |      10      |
| **Total**                                | **120 min** | **100** |

---

## 📋 RÚBRICA COMÚN (100 PUNTOS)

| Sección                                           |    Puntos    | Criterio                                                                                                                     |
| :------------------------------------------------- | :-----------: | :--------------------------------------------------------------------------------------------------------------------------- |
| **1. Análisis y declaración de variables** | **10** | Declara todas las variables con tipo correcto (Entero, Real, Cadena, Lógico) y describe el objetivo.                        |
| **2. Pseudocódigo**                         | **30** | Estructura correcta con `Inicio`/`Fin`, ciclo, vector, condicionales anidados, operadores lógicos Y/O/NO. Indentación. |
| **3. Diagrama de flujo**                     | **15** | Símbolos correctos (inicio/fin, proceso, decisión, E/S), flujo coherente con el pseudocódigo.                             |
| **4. Prueba de escritorio**                  | **20** | Tabla completa (paso, instrucción, memoria, pantalla), ejecución autómata y conclusión.                                  |
| **5. Tablas de verdad**                      | **15** | Completa correctamente las columnas de resultado (V/F) con los valores dados.                                                |
| **6. Verificación**                         | **10** | Concluye correctamente si el algoritmo cumple el objetivo.                                                                   |
| **Total**                                    | **100** |                                                                                                                              |

---

# 🟢 PARCIAL 1 — GRUPO A (Salario Bajo: < 2 SMMLV)

## "Control de Notas por Estudiante" — 90 min / 100 pts

---

### 📄 HOJA DEL ESTUDIANTE

**Nombre:** _________________________ **Documento:** _______________ **Fecha:** _________

**Tiempo:** 90 minutos · **Puntaje total:** 100 puntos

**Enunciado:**
Se desea procesar las notas de un estudiante en **3 asignaturas** (vector de 3). Para cada asignatura se lee: **nombre** (Cadena), **nota final** (Real, 0.0 a 5.0) y si **entregó el trabajo final** (Lógico: V/F). El algoritmo debe:

1. Leer los 3 registros en vectores.
2. Recorrer con un **ciclo `Para i = 1 Hasta 3`** y para cada asignatura:
   - **Aprueba** si `(nota >= 3.0) Y (entrego = Verdadero)`.
   - Si **NO aprueba** pero `nota >= 3.0` y `entrego = Falso` → **"Aprueba por nota, pero debe trabajo final"**.
   - En caso contrario → **"Reprobado"**.
3. Calcular el **promedio** de las 3 notas.
4. Contar **aprobadas** y **reprobadas**.
5. Mostrar si **perdió el semestre**: `(reprobadas >= 2) O (promedio < 3.0)`.

**Datos de entrada para prueba de escritorio:**

| Asignatura   | Nota | ¿Entregó? |
| :----------- | :--: | :---------: |
| Matemáticas | 4.5 |      V      |
| Física      | 2.8 |      F      |
| Química     | 3.2 |      F      |

---

### ✅ RESPUESTAS — PARCIAL 1

#### 1. ANÁLISIS Y DECLARACIÓN DE VARIABLES (10 pts)

**Objetivo:** Procesar 3 asignaturas, determinar aprobación por nota **Y** trabajo, calcular promedio y decidir si pierde el semestre.

| Variable                      | Tipo    | Uso                    |
| :---------------------------- | :------ | :--------------------- |
| `nombres[3]`                | Cadena  | Nombres de asignaturas |
| `notas[3]`                  | Real    | Notas finales          |
| `entrego[3]`                | Lógico | Entrega del trabajo    |
| `i`                         | Entero  | Índice del ciclo      |
| `suma`                      | Real    | Acumulador de notas    |
| `promedio`                  | Real    | Promedio               |
| `aprobadas`, `reprobadas` | Entero  | Contadores             |

---

#### 2. PSEUDOCÓDIGO (30 pts)

```text
Algoritmo Control_Notas
Variables
    Carácter: nombres[3][30]
    Real: notas[3], suma, promedio
    Lógico: entrego[3]
    Entero: i, aprobadas, reprobadas
Inicio
    suma = 0; aprobadas = 0; reprobadas = 0
    Para i = 1 Hasta 3 Hacer
        Escriba "Nombre asignatura ", i, ":"
        Lea nombres[i]
        Escriba "Nota (0.0 a 5.0):"
        Lea notas[i]
        Escriba "¿Entregó trabajo? (V/F):"
        Lea entrego[i]
        suma = suma + notas[i]
    Fin_Para
    Para i = 1 Hasta 3 Hacer
        Si (notas[i] >= 3.0) Y (entrego[i] = Verdadero) Entonces
            Escriba nombres[i], ": APROBADA"
            aprobadas = aprobadas + 1
        Sino
            Si (notas[i] >= 3.0) Y (entrego[i] = Falso) Entonces
                Escriba nombres[i], ": Aprueba por nota, pero debe trabajo final"
                reprobadas = reprobadas + 1
            Sino
                Escriba nombres[i], ": REPROBADA"
                reprobadas = reprobadas + 1
            Fin_Si
        Fin_Si
    Fin_Para
    promedio = suma / 3
    Escriba "Promedio: ", promedio
    Escriba "Aprobadas: ", aprobadas, " Reprobadas: ", reprobadas
    Si (reprobadas >= 2) O (promedio < 3.0) Entonces
        Escriba "El estudiante PERDIÓ el semestre."
    Sino
        Escriba "El estudiante GANÓ el semestre."
    Fin_Si
Fin
```

---

#### 3. DIAGRAMA DE FLUJO — FLUJO PRINCIPAL (15 pts)

> **Instrucción al estudiante:** Dibuje solo el flujo principal (lectura con ciclo, evaluación con decisión y mensaje final). No es necesario detallar cada rama interna menor.

```text
┌─────────────┐
│   INICIO    │
└──────┬──────┘
       ▼
┌──────────────────────┐
│ suma=0, aprob=0,     │
│ reprob=0             │
└──────────┬───────────┘
           ▼
      ╔════════╗
      ║ i = 1  ║◄──────────────────────┐
      ╚════╤═══╝                       │
           ▼                           │
    ┌──────────────┐                   │
    │ ¿i <= 3?     │──NO──┐            │
    └──────┬───────┘      │            │
           │SÍ            │            │
           ▼              │            │
   ┌──────────────────┐   │            │
   │ Leer nombres[i]  │   │            │
   │ Leer notas[i]    │   │            │
   │ Leer entrego[i]  │   │            │
   │ suma=suma+notas[i]│  │            │
   └────────┬─────────┘   │            │
            ▼             │            │
      ┌───────────┐       │            │
      │ i = i + 1 │───────┘            │
      └───────────┘                    │
                                       │
   ┌───────────────────────────────────┘
   ▼
╔════════╗
║ i = 1  ║◄──────────────────────────┐
╚════╤═══╝                           │
     ▼                               │
┌──────────────┐                     │
│ ¿i <= 3?     │──NO──┐              │
└──────┬───────┘      │              │
       │SÍ            │              │
       ▼              │              │
┌────────────────────┐│              │
│ ¿(nota>=3.0) Y     ││              │
│  (entrego=V)?      ││              │
└───┬──────────┬─────┘│              │
    │SÍ        │NO     │              │
    ▼          ▼       │              │
┌────────┐ ┌──────────┐│              │
│APROBADA│ │¿nota>=3.0││              │
│aprob++ │ │Y entrego ││              │
└───┬────┘ │=Falso?   ││              │
    │      └──┬────┬──┘│              │
    │         │SÍ  │NO │              │
    │         ▼    ▼   │              │
    │   ┌────────┐┌─────────┐         │
    │   │"Debe   ││REPROBADA│         │
    │   │trabajo"││reprob++ │         │
    │   │reprob++│└────┬────┘         │
    │   └───┬────┘     │              │
    └───────┴──────────┘              │
            ▼                         │
      ┌───────────┐                   │
      │ i = i + 1 │───────────────────┘
      └───────────┘
            ▼
   ┌────────────────────┐
   │ promedio = suma / 3│
   │ Escribir promedio  │
   │ Escribir contadores│
   └─────────┬──────────┘
             ▼
   ┌──────────────────────┐
   │ ¿(reprob>=2) O       │
   │ (promedio < 3.0)?    │
   └───┬──────────────┬───┘
       │SÍ            │NO
       ▼              ▼
┌────────────┐ ┌────────────┐
│"PERDIÓ el  │ │"GANÓ el    │
│ semestre"  │ │ semestre"  │
└─────┬──────┘ └─────┬──────┘
      └──────┬───────┘
             ▼
       ┌───────────┐
       │    FIN    │
       └───────────┘
```

---

#### 4. PRUEBA DE ESCRITORIO (20 pts)

**Datos de entrada (ya dados):**

- nombres = ["Matemáticas", "Física", "Química"]
- notas = [4.5, 2.8, 3.2]
- entrego = [V, F, F]

**Tabla de memoria y pantalla:**

| Paso | Instrucción                          | i | notas[i] | entrego[i] |      suma      |    aprob    |   reprob   | Pantalla                                              |
| :--- | :------------------------------------ | :-: | :------: | :--------: | :------------: | :---------: | :---------: | :---------------------------------------------------- |
| 1    | Inicio                                | - |    -    |     -     |       0       |      0      |      0      | (vacía)                                              |
| 2    | i=1, ¿1<=3? V                        | 1 |    -    |     -     |       0       |      0      |      0      | -                                                     |
| 3    | Leer nombres[1], notas[1], entrego[1] | 1 |   4.5   |     V     |       0       |      0      |      0      | "Nombre...", "Nota...", "¿Entregó?"                 |
| 4    | suma=0+4.5                            | 1 |   4.5   |     V     | **4.5** |      0      |      0      | -                                                     |
| 5    | i=2, ¿2<=3? V                        | 2 |    -    |     -     |      4.5      |      0      |      0      | -                                                     |
| 6    | Leer nombres[2], notas[2], entrego[2] | 2 |   2.8   |     F     |      4.5      |      0      |      0      | "Nombre...", "Nota...", "¿Entregó?"                 |
| 7    | suma=4.5+2.8                          | 2 |   2.8   |     F     | **7.3** |      0      |      0      | -                                                     |
| 8    | i=3, ¿3<=3? V                        | 3 |    -    |     -     |      7.3      |      0      |      0      | -                                                     |
| 9    | Leer nombres[3], notas[3], entrego[3] | 3 |   3.2   |     F     |      7.3      |      0      |      0      | "Nombre...", "Nota...", "¿Entregó?"                 |
| 10   | suma=7.3+3.2                          | 3 |   3.2   |     F     | **10.5** |      0      |      0      | -                                                     |
| 11   | i=4, ¿4<=3? F → sale                | 4 |    -    |     -     |      10.5      |      0      |      0      | -                                                     |
| 12   | i=1, evalúa (4.5>=3.0)Y(V=V) → V    | 1 |   4.5   |     V     |      10.5      | **1** |      0      | "Matemáticas: APROBADA"                              |
| 13   | i=2, evalúa (2.8>=3.0)Y(F=V) → F    | 2 |   2.8   |     F     |      10.5      |      1      |      0      | -                                                     |
| 14   | i=2, evalúa (2.8>=3.0)Y(F=F) → F    | 2 |   2.8   |     F     |      10.5      |      1      | **1** | "Física: REPROBADA"                                  |
| 15   | i=3, evalúa (3.2>=3.0)Y(F=V) → F    | 3 |   3.2   |     F     |      10.5      |      1      |      1      | -                                                     |
| 16   | i=3, evalúa (3.2>=3.0)Y(F=F) → V    | 3 |   3.2   |     F     |      10.5      |      1      | **2** | "Química: Aprueba por nota, pero debe trabajo final" |
| 17   | promedio = 10.5/3                     | - |    -    |     -     |      10.5      |      1      |      2      | **3.5**                                         |
| 18   | Escribir contadores                   | - |    -    |     -     |      10.5      |      1      |      2      | "Promedio: 3.5", "Aprobadas: 1", "Reprobadas: 2"      |
| 19   | ¿(2>=2) O (3.5<3.0)? → V O F = V    | - |    -    |     -     |      10.5      |      1      |      2      | "El estudiante PERDIÓ el semestre."                  |
| 20   | Fin                                   | - |    -    |     -     |      10.5      |      1      |      2      | -                                                     |

**Conclusión:** Promedio 3.5, 1 aprobada, 2 reprobadas → **PERDIÓ** el semestre (reprobadas ≥ 2). ✅

---

#### 5. TABLAS DE VERDAD (15 pts)

> **Instrucción:** Complete la columna de resultado (V/F). Los valores de las condiciones ya están dados.

**Tabla A: Aprobación por asignatura — `(nota >= 3.0) Y (entrego = V)`** (5 pts)

| nota >= 3.0 | entrego = V | Resultado (Y) |
| :---------: | :---------: | :-----------: |
|      F      |      F      |     ____     |
|      F      |      V      |     ____     |
|      V      |      F      |     ____     |
|      V      |      V      |     ____     |

**Tabla B: "Aprueba por nota pero debe trabajo" — `(nota >= 3.0) Y (entrego = F)`** (5 pts)

| nota >= 3.0 | entrego = F | Resultado (Y) |
| :---------: | :---------: | :-----------: |
|      F      |      F      |     ____     |
|      F      |      V      |     ____     |
|      V      |      F      |     ____     |
|      V      |      V      |     ____     |

**Tabla C: ¿Pierde el semestre? — `(reprobadas >= 2) O (promedio < 3.0)`** (5 pts)

| reprobadas >= 2 | promedio < 3.0 | Resultado (O) |
| :-------------: | :------------: | :-----------: |
|        F        |       F       |     ____     |
|        F        |       V       |     ____     |
|        V        |       F       |     ____     |
|        V        |       V       |     ____     |

---

#### 6. VERIFICACIÓN (10 pts)

| Aspecto                          | Resultado                                                                         |
| :------------------------------- | :-------------------------------------------------------------------------------- |
| ¿Usó tipos de datos variados?  | ✅ Cadena, Real, Lógico, Entero                                                  |
| ¿Usó ciclo?                    | ✅ `Para i = 1 Hasta 3`                                                         |
| ¿Usó vector?                   | ✅ 3 vectores de 3 elementos                                                      |
| ¿Usó operadores lógicos Y, O? | ✅ Y (aprobación), O (pierde semestre)                                           |
| ¿Cumple el objetivo?            | ✅ **SÍ** — el algoritmo procesa las 3 asignaturas y decide correctamente |

---

### 🔑 CLAVE DE RESPUESTAS — TABLAS DE VERDAD (PARCIAL 1)

**Tabla A:**

| nota >= 3.0 | entrego = V | Resultado (Y) |
| :---------: | :---------: | :-----------: |
|      F      |      F      |  **F**  |
|      F      |      V      |  **F**  |
|      V      |      F      |  **F**  |
|      V      |      V      |  **V**  |

**Tabla B:**

| nota >= 3.0 | entrego = F | Resultado (Y) |
| :---------: | :---------: | :-----------: |
|      F      |      F      |  **F**  |
|      F      |      V      |  **F**  |
|      V      |      F      |  **V**  |
|      V      |      V      |  **F**  |

**Tabla C:**

| reprobadas >= 2 | promedio < 3.0 | Resultado (O) |
| :-------------: | :------------: | :-----------: |
|        F        |       F       |  **F**  |
|        F        |       V       |  **V**  |
|        V        |       F       |  **V**  |
|        V        |       V       |  **V**  |

---

---

# 🟡 PARCIAL 2 — GRUPO B (Salario Medio: 2–4 SMMLV)

## "Inventario de Tienda" — 90 min / 100 pts

---

### 📄 HOJA DEL ESTUDIANTE

**Nombre:** _________________________ **Documento:** _______________ **Fecha:** _________

**Tiempo:** 90 minutos · **Puntaje total:** 100 puntos

**Enunciado:**
Una tienda registra **4 productos** en vectores. Para cada producto se lee: **nombre** (Cadena), **precio unitario** (Real) y **cantidad en stock** (Entero). El algoritmo debe:

1. Leer los 4 registros en vectores.
2. Recorrer con un **ciclo `Mientras i <= 4`** y para cada producto clasificar su estado:
   - **"Agotado"** si `cantidad = 0`.
   - **"Stock bajo"** si `(cantidad > 0) Y (cantidad < 5)`.
   - **"Stock suficiente"** si `cantidad >= 5`.
3. Acumular el **valor total del inventario**: `valor_total = valor_total + (precio * cantidad)`.
4. Contar **agotados** y **requieren reposición** (agotados + stock bajo).
5. Mostrar si se **requiere pedido urgente**: `(agotados >= 2) O (valor_total < 50000)`.
6. Buscar un **producto por nombre** (Cadena) e indicar su posición o "no encontrado".

**Datos de entrada para prueba de escritorio:**

| Producto | Precio | Cantidad |
| :------- | :----: | :------: |
| Arroz    |  2500  |    10    |
| Leche    |  3200  |    3    |
| Pan      |  1500  |    0    |
| Café    |  8500  |    7    |

**Buscar:** "Café"

---

### ✅ RESPUESTAS — PARCIAL 2

#### 1. ANÁLISIS Y DECLARACIÓN DE VARIABLES (10 pts)

**Objetivo:** Procesar 4 productos, clasificar stock, calcular valor total, contar agotados/reposición, decidir pedido urgente y buscar un producto.

| Variable                     | Tipo    | Uso                  |
| :--------------------------- | :------ | :------------------- |
| `nombres[4]`               | Cadena  | Nombres de productos |
| `precios[4]`               | Real    | Precio unitario      |
| `cantidades[4]`            | Entero  | Stock                |
| `buscar`                   | Cadena  | Producto a buscar    |
| `i`                        | Entero  | Índice del ciclo    |
| `valor_total`              | Real    | Acumulador           |
| `agotados`, `reposicion` | Entero  | Contadores           |
| `encontrado`               | Lógico | Bandera de búsqueda |

---

#### 2. PSEUDOCÓDIGO (30 pts)

```text
Algoritmo Inventario_Tienda
Variables
    Carácter: nombres[4][30], buscar[30]
    Real: precios[4], valor_total
    Entero: cantidades[4], i, agotados, reposicion
    Lógico: encontrado
Inicio
    valor_total = 0; agotados = 0; reposicion = 0; encontrado = Falso
    Para i = 1 Hasta 4 Hacer
        Escriba "Nombre producto ", i, ":"
        Lea nombres[i]
        Escriba "Precio:"
        Lea precios[i]
        Escriba "Cantidad:"
        Lea cantidades[i]
    Fin_Para
    i = 1
    Mientras i <= 4 Hacer
        valor_total = valor_total + (precios[i] * cantidades[i])
        Si cantidades[i] = 0 Entonces
            Escriba nombres[i], ": AGOTADO"
            agotados = agotados + 1
        Sino
            Si (cantidades[i] > 0) Y (cantidades[i] < 5) Entonces
                Escriba nombres[i], ": STOCK BAJO"
                reposicion = reposicion + 1
            Sino
                Escriba nombres[i], ": STOCK SUFICIENTE"
            Fin_Si
        Fin_Si
        i = i + 1
    Fin_Mientras
    reposicion = reposicion + agotados
    Escriba "Valor total: ", valor_total
    Escriba "Agotados: ", agotados, " Reposición: ", reposicion
    Si (agotados >= 2) O (valor_total < 50000) Entonces
        Escriba "PEDIDO URGENTE"
    Sino
        Escriba "No se requiere pedido urgente"
    Fin_Si
    Escriba "Producto a buscar:"
    Lea buscar
    Para i = 1 Hasta 4 Hacer
        Si nombres[i] = buscar Entonces
            Escriba "Encontrado en posición ", i
            encontrado = Verdadero
        Fin_Si
    Fin_Para
    Si NO encontrado Entonces
        Escriba "Producto no encontrado"
    Fin_Si
Fin
```

---

#### 3. DIAGRAMA DE FLUJO — FLUJO PRINCIPAL (15 pts)

> **Instrucción:** Dibuje el flujo principal: lectura con ciclo `Para`, recorrido con `Mientras`, clasificación con decisión, pedido urgente y búsqueda.

```text
┌─────────────┐
│   INICIO    │
└──────┬──────┘
       ▼
┌──────────────────────────┐
│ valor_total=0, agot=0,   │
│ repos=0, encontrado=F    │
└────────────┬─────────────┘
             ▼
        ╔════════╗
        ║ i = 1  ║◄─────────────────────┐
        ╚════╤═══╝                       │
             ▼                           │
      ┌──────────────┐                   │
      │ ¿i <= 4?     │──NO──┐            │
      └──────┬───────┘      │            │
             │SÍ            │            │
             ▼              │            │
   ┌──────────────────┐     │            │
   │ Leer nombres[i]  │     │            │
   │ Leer precios[i]  │     │            │
   │ Leer cantidades[i]│    │            │
   └────────┬─────────┘     │            │
            ▼               │            │
      ┌───────────┐         │            │
      │ i = i + 1 │─────────┘            │
      └───────────┘                      │
                                         │
   ┌─────────────────────────────────────┘
   ▼
╔════════╗
║ i = 1  ║◄──────────────────────────┐
╚════╤═══╝                           │
     ▼                               │
┌──────────────┐                     │
│ ¿i <= 4?     │──NO──┐              │
└──────┬───────┘      │              │
       │SÍ            │              │
       ▼              │              │
┌────────────────────┐│              │
│ valor_total =      ││              │
│ valor_total +      ││              │
│ precios[i]*cant[i] ││              │
└────────┬───────────┘│              │
         ▼            │              │
   ┌───────────┐      │              │
   │¿cant[i]=0?│      │              │
   └──┬─────┬──┘      │              │
      │SÍ   │NO       │              │
      ▼     ▼         │              │
┌─────────┐ ┌──────────────────┐    │
│"AGOTADO"│ │¿(cant>0)Y(cant<5)│    │
│agot++   │ └───┬──────────┬───┘    │
└────┬────┘     │SÍ        │NO      │
     │          ▼          ▼        │
     │   ┌──────────┐ ┌───────────┐ │
     │   │"STOCK    │ │"STOCK     │ │
     │   │BAJO"     │ │SUFICIENTE"│ │
     │   │repos++   │ └─────┬─────┘ │
     │   └────┬─────┘       │       │
     └────────┴─────────────┘       │
              ▼                     │
        ┌───────────┐               │
        │ i = i + 1 │───────────────┘
        └───────────┘
              ▼
   ┌─────────────────────┐
   │ repos = repos+agot  │
   │ Escribir resumen    │
   └──────────┬──────────┘
              ▼
   ┌──────────────────────┐
   │ ¿(agot>=2) O         │
   │ (valor_total<50000)? │
   └───┬──────────────┬───┘
       │SÍ            │NO
       ▼              ▼
┌──────────────┐ ┌──────────────────┐
│"PEDIDO       │ │"No se requiere   │
│URGENTE"      │ │pedido urgente"   │
└──────┬───────┘ └────────┬─────────┘
       └──────────┬───────┘
                  ▼
          ┌──────────────┐
          │ Leer buscar  │
          └──────┬───────┘
                 ▼
            ╔════════╗
            ║ i = 1  ║◄──────────────────┐
            ╚════╤═══╝                   │
                 ▼                       │
          ┌──────────────┐               │
          │ ¿i <= 4?     │──NO──┐        │
          └──────┬───────┘      │        │
                 │SÍ            │        │
                 ▼              │        │
        ┌──────────────────┐    │        │
        │ ¿nombres[i] =    │    │        │
        │ buscar?          │    │        │
        └───┬──────────┬───┘    │        │
            │SÍ        │NO      │        │
            ▼          │        │        │
     ┌─────────────┐   │        │        │
     │"Encontrado  │   │        │        │
     │pos. i,      │   │        │        │
     │encontrado=V"│   │        │        │
     └──────┬──────┘   │        │        │
            └──────┬───┘        │        │
                   ▼            │        │
             ┌───────────┐      │        │
             │ i = i + 1 │──────┘        │
             └───────────┘               │
                                         │
   ┌─────────────────────────────────────┘
   ▼
┌──────────────────┐
│ ¿NO encontrado?  │
└───┬──────────┬───┘
    │SÍ        │NO
    ▼          ▼
┌──────────┐ ┌────────┐
│"Producto │ │(nada)  │
│no encon."│ └───┬────┘
└────┬─────┘     │
     └─────┬─────┘
           ▼
     ┌───────────┐
     │    FIN    │
     └───────────┘
```

---

#### 4. PRUEBA DE ESCRITORIO (20 pts)

**Datos de entrada (ya dados):**

- nombres = ["Arroz", "Leche", "Pan", "Café"]
- precios = [2500, 3200, 1500, 8500]
- cantidades = [10, 3, 0, 7]
- buscar = "Café"

**Tabla de memoria y pantalla:**

| Paso | Instrucción                                     | i | precios[i] | cant[i] |   valor_total   |    agot    |    repos    | encontrado | Pantalla                                              |
| :--- | :----------------------------------------------- | :-: | :--------: | :-----: | :-------------: | :---------: | :---------: | :---------: | :---------------------------------------------------- |
| 1    | Inicio                                           | - |     -     |    -    |        0        |      0      |      0      |      F      | (vacía)                                              |
| 2    | i=1, ¿1<=4? V                                   | 1 |    2500    |   10   |        0        |      0      |      0      |      F      | -                                                     |
| 3    | valor_total=0+25000                              | 1 |    2500    |   10   | **25000** |      0      |      0      |      F      | -                                                     |
| 4    | ¿10=0? F; ¿(10>0)Y(10<5)? F                    | 1 |    2500    |   10   |      25000      |      0      |      0      |      F      | "Arroz: STOCK SUFICIENTE"                             |
| 5    | i=2, ¿2<=4? V                                   | 2 |    3200    |    3    |      25000      |      0      |      0      |      F      | -                                                     |
| 6    | valor_total=25000+9600                           | 2 |    3200    |    3    | **34600** |      0      |      0      |      F      | -                                                     |
| 7    | ¿3=0? F; ¿(3>0)Y(3<5)? V                       | 2 |    3200    |    3    |      34600      |      0      | **1** |      F      | "Leche: STOCK BAJO"                                   |
| 8    | i=3, ¿3<=4? V                                   | 3 |    1500    |    0    |      34600      |      0      |      1      |      F      | -                                                     |
| 9    | valor_total=34600+0                              | 3 |    1500    |    0    | **34600** |      0      |      1      |      F      | -                                                     |
| 10   | ¿0=0? V                                         | 3 |    1500    |    0    |      34600      | **1** |      1      |      F      | "Pan: AGOTADO"                                        |
| 11   | i=4, ¿4<=4? V                                   | 4 |    8500    |    7    |      34600      |      1      |      1      |      F      | -                                                     |
| 12   | valor_total=34600+59500                          | 4 |    8500    |    7    | **94100** |      1      |      1      |      F      | -                                                     |
| 13   | ¿7=0? F; ¿(7>0)Y(7<5)? F                       | 4 |    8500    |    7    |      94100      |      1      |      1      |      F      | "Café: STOCK SUFICIENTE"                             |
| 14   | i=5, ¿5<=4? F → sale                           | 5 |     -     |    -    |      94100      |      1      |      1      |      F      | -                                                     |
| 15   | repos = 1 + 1                                    | - |     -     |    -    |      94100      |      1      | **2** |      F      | -                                                     |
| 16   | Escribir resumen                                 | - |     -     |    -    |      94100      |      1      |      2      |      F      | "Valor total: 94100", "Agotados: 1", "Reposición: 2" |
| 17   | ¿(1>=2) O (94100<50000)? → F O F = **F** | - |     -     |    -    |      94100      |      1      |      2      |      F      | "No se requiere pedido urgente"                       |
| 18   | Leer buscar="Café"                              | - |     -     |    -    |      94100      |      1      |      2      |      F      | "Producto a buscar:"                                  |
| 19   | i=1, ¿Arroz="Café"? F                          | 1 |     -     |    -    |      94100      |      1      |      2      |      F      | -                                                     |
| 20   | i=2, ¿Leche="Café"? F                          | 2 |     -     |    -    |      94100      |      1      |      2      |      F      | -                                                     |
| 21   | i=3, ¿Pan="Café"? F                            | 3 |     -     |    -    |      94100      |      1      |      2      |      F      | -                                                     |
| 22   | i=4, ¿Café="Café"? **V**                | 4 |     -     |    -    |      94100      |      1      |      2      | **V** | "Encontrado en posición 4"                           |
| 23   | ¿NO V? → F                                     | - |     -     |    -    |      94100      |      1      |      2      |      V      | -                                                     |
| 24   | Fin                                              | - |     -     |    -    |      94100      |      1      |      2      |      V      | -                                                     |

**Conclusión:** Valor total 94100, 1 agotado, 2 requieren reposición, **NO** hay pedido urgente, "Café" encontrado en posición 4. ✅

---

#### 5. TABLAS DE VERDAD (15 pts)

> **Instrucción:** Complete la columna de resultado (V/F). Los valores ya están dados.

**Tabla A: Stock bajo — `(cantidad > 0) Y (cantidad < 5)`** (5 pts)

| cantidad > 0 | cantidad < 5 | Resultado (Y) |
| :----------: | :----------: | :-----------: |
|      F      |      F      |     ____     |
|      F      |      V      |     ____     |
|      V      |      F      |     ____     |
|      V      |      V      |     ____     |

**Tabla B: Pedido urgente — `(agotados >= 2) O (valor_total < 50000)`** (5 pts)

| agotados >= 2 | valor_total < 50000 | Resultado (O) |
| :-----------: | :-----------------: | :-----------: |
|       F       |          F          |     ____     |
|       F       |          V          |     ____     |
|       V       |          F          |     ____     |
|       V       |          V          |     ____     |

**Tabla C: `NO encontrado`** (5 pts)

| encontrado | NO encontrado |
| :--------: | :-----------: |
|     V     |     ____     |
|     F     |     ____     |

---

#### 6. VERIFICACIÓN (10 pts)

| Aspecto                              | Resultado                                                      |
| :----------------------------------- | :------------------------------------------------------------- |
| ¿Usó tipos de datos variados?      | ✅ Cadena, Real, Entero, Lógico                               |
| ¿Usó ciclo?                        | ✅ `Mientras i <= 4` (+ `Para` en lectura y búsqueda)     |
| ¿Usó vector?                       | ✅ 3 vectores de 4 elementos                                   |
| ¿Usó operadores lógicos Y, O, NO? | ✅ Y (stock bajo), O (pedido urgente), NO (búsqueda)          |
| ¿Cumple el objetivo?                | ✅ **SÍ** — clasifica, acumula, cuenta, decide y busca |

---

### 🔑 CLAVE DE RESPUESTAS — TABLAS DE VERDAD (PARCIAL 2)

**Tabla A:**

| cantidad > 0 | cantidad < 5 | Resultado (Y) |
| :----------: | :----------: | :-----------: |
|      F      |      F      |  **F**  |
|      F      |      V      |  **F**  |
|      V      |      F      |  **F**  |
|      V      |      V      |  **V**  |

**Tabla B:**

| agotados >= 2 | valor_total < 50000 | Resultado (O) |
| :-----------: | :-----------------: | :-----------: |
|       F       |          F          |  **F**  |
|       F       |          V          |  **V**  |
|       V       |          F          |  **V**  |
|       V       |          V          |  **V**  |

**Tabla C:**

| encontrado | NO encontrado |
| :--------: | :-----------: |
|     V     |  **F**  |
|     F     |  **V**  |

---

---

# 🔴 PARCIAL 3 — GRUPO C (Salario Alto: > 4 SMMLV)

## "Reservas de Hotel" — 90 min / 100 pts

---

### 📄 HOJA DEL ESTUDIANTE

**Nombre:** _________________________ **Documento:** _______________ **Fecha:** _________

**Tiempo:** 90 minutos · **Puntaje total:** 100 puntos

**Enunciado:**
Un hotel registra **4 reservas** en vectores. Para cada reserva se lee: **nombre del huésped** (Cadena), **número de noches** (Entero) y **tarifa por noche** (Real). El algoritmo debe:

1. Leer los 4 registros en vectores.
2. Recorrer con un **ciclo `Para i = 1 Hasta 4`** y calcular:
   - `costo = noches * tarifa`.
   - **Descuento del 15%** si `(noches >= 5) Y (tarifa > 200000)`.
   - **Descuento del 10%** si `(noches >= 3) O (tarifa > 150000)` (solo si no aplicó el 15%).
   - **Sin descuento** en caso contrario.
3. Mostrar por reserva: nombre, costo, descuento, costo final.
4. Acumular el **ingreso total** (suma de costos finales) y contar **reservas con descuento**.
5. Determinar si el hotel **cumplió la meta**: `(ingreso_total >= 1000000) Y NO (con_descuento > 2)`.

**Datos de entrada para prueba de escritorio:**

| Huésped | Noches | Tarifa |
| :------- | :----: | :----: |
| Ana      |   6   | 250000 |
| Luis     |   2   | 180000 |
| Pedro    |   4   | 160000 |
| María   |   1   | 100000 |

---

### ✅ RESPUESTAS — PARCIAL 3

#### 1. ANÁLISIS Y DECLARACIÓN DE VARIABLES (10 pts)

**Objetivo:** Procesar 4 reservas, calcular costos con descuentos según reglas lógicas (Y/O), acumular ingreso, contar reservas con descuento y verificar meta con NO.

| Variable                                  | Tipo    | Uso              |
| :---------------------------------------- | :------ | :--------------- |
| `nombres[4]`                            | Cadena  | Huéspedes       |
| `noches[4]`                             | Entero  | Noches           |
| `tarifas[4]`                            | Real    | Tarifa por noche |
| `i`                                     | Entero  | Índice          |
| `costo`, `descuento`, `costo_final` | Real    | Cálculos        |
| `ingreso_total`                         | Real    | Acumulador       |
| `con_descuento`                         | Entero  | Contador         |
| `cumplio_meta`                          | Lógico | Bandera          |

---

#### 2. PSEUDOCÓDIGO (30 pts)

```text
Algoritmo Reservas_Hotel
Variables
    Carácter: nombres[4][30]
    Entero: noches[4], i, con_descuento
    Real: tarifas[4], costo, descuento, costo_final, ingreso_total
    Lógico: cumplio_meta
Inicio
    ingreso_total = 0; con_descuento = 0
    Para i = 1 Hasta 4 Hacer
        Escriba "Nombre huésped ", i, ":"
        Lea nombres[i]
        Escriba "Noches:"
        Lea noches[i]
        Escriba "Tarifa:"
        Lea tarifas[i]
    Fin_Para
    Para i = 1 Hasta 4 Hacer
        costo = noches[i] * tarifas[i]
        Si (noches[i] >= 5) Y (tarifas[i] > 200000) Entonces
            descuento = costo * 0.15
            con_descuento = con_descuento + 1
        Sino
            Si (noches[i] >= 3) O (tarifas[i] > 150000) Entonces
                descuento = costo * 0.10
                con_descuento = con_descuento + 1
            Sino
                descuento = 0
            Fin_Si
        Fin_Si
        costo_final = costo - descuento
        ingreso_total = ingreso_total + costo_final
        Escriba nombres[i], " Costo: ", costo, " Desc: ", descuento, " Final: ", costo_final
    Fin_Para
    Escriba "Ingreso total: ", ingreso_total
    Escriba "Con descuento: ", con_descuento
    cumplio_meta = (ingreso_total >= 1000000) Y NO (con_descuento > 2)
    Si cumplio_meta Entonces
        Escriba "El hotel CUMPLIÓ la meta."
    Sino
        Escriba "El hotel NO cumplió la meta."
    Fin_Si
Fin
```

---

#### 3. DIAGRAMA DE FLUJO — FLUJO PRINCIPAL (15 pts)

> **Instrucción:** Dibuje el flujo principal: lectura con ciclo `Para`, cálculo y descuentos con decisión anidada, acumulación y verificación de meta.

```text
┌─────────────┐
│   INICIO    │
└──────┬──────┘
       ▼
┌──────────────────────┐
│ ingreso_total=0      │
│ con_descuento=0      │
└──────────┬───────────┘
           ▼
      ╔════════╗
      ║ i = 1  ║◄──────────────────────┐
      ╚════╤═══╝                       │
           ▼                           │
    ┌──────────────┐                   │
    │ ¿i <= 4?     │──NO──┐            │
    └──────┬───────┘      │            │
           │SÍ            │            │
           ▼              │            │
   ┌──────────────────┐   │            │
   │ Leer nombres[i]  │   │            │
   │ Leer noches[i]   │   │            │
   │ Leer tarifas[i]  │   │            │
   └────────┬─────────┘   │            │
            ▼             │            │
      ┌───────────┐       │            │
      │ i = i + 1 │───────┘            │
      └───────────┘                    │
                                       │
   ┌───────────────────────────────────┘
   ▼
╔════════╗
║ i = 1  ║◄──────────────────────────┐
╚════╤═══╝                           │
     ▼                               │
┌──────────────┐                     │
│ ¿i <= 4?     │──NO──┐              │
└──────┬───────┘      │              │
       │SÍ            │              │
       ▼              │              │
┌────────────────────┐│              │
│ costo = noches[i]  ││              │
│        * tarifas[i]││              │
└────────┬───────────┘│              │
         ▼            │              │
┌─────────────────────────┐           │
│ ¿(noches>=5) Y          │           │
│  (tarifa>200000)?       │           │
└───┬──────────────┬──────┘           │
    │SÍ            │NO                │
    ▼              ▼                  │
┌──────────┐ ┌──────────────────────┐ │
│desc=costo│ │¿(noches>=3) O        │ │
│   *0.15  │ │(tarifa>150000)?      │ │
│con_desc++│ └───┬────────────┬─────┘ │
└────┬─────┘     │SÍ          │NO     │
     │           ▼            ▼       │
     │    ┌──────────┐  ┌──────────┐  │
     │    │desc=costo│  │desc = 0  │  │
     │    │  *0.10   │  └────┬─────┘  │
     │    │con_desc++│       │        │
     │    └────┬─────┘       │        │
     └─────────┴─────────────┘        │
               ▼                      │
     ┌──────────────────┐             │
     │ costo_final =    │             │
     │ costo - descuento│             │
     │ ingreso_total =  │             │
     │ ingreso_total +  │             │
     │ costo_final      │             │
     │ Escribir detalle │             │
     └────────┬─────────┘             │
              ▼                       │
        ┌───────────┐                 │
        │ i = i + 1 │─────────────────┘
        └───────────┘
              ▼
   ┌─────────────────────────┐
   │ Escribir ingreso_total  │
   │ Escribir con_descuento  │
   │ cumplio_meta =          │
   │ (ingreso>=1000000) Y    │
   │ NO(con_descuento>2)     │
   └───────────┬─────────────┘
               ▼
      ┌─────────────────┐
      │ ¿cumplio_meta?  │
      └───┬─────────┬───┘
          │SÍ       │NO
          ▼         ▼
   ┌───────────┐ ┌────────────┐
   │"CUMPLIÓ   │ │"NO cumplió │
   │la meta"   │ │la meta"    │
   └─────┬─────┘ └─────┬──────┘
         └──────┬──────┘
                ▼
          ┌───────────┐
          │    FIN    │
          └───────────┘
```

---

#### 4. PRUEBA DE ESCRITORIO (20 pts)

**Datos de entrada (ya dados):**

- nombres = ["Ana", "Luis", "Pedro", "María"]
- noches = [6, 2, 4, 1]
- tarifas = [250000, 180000, 160000, 100000]

**Tabla de memoria y pantalla:**

| Paso | i | noches | tarifa |       costo       | ¿(n>=5)Y(t>200k)? | ¿(n>=3)O(t>150k)? |       desc       |    costo_final    |          ingreso_total          |  con_desc  | Pantalla                                                                      |
| :--- | :-: | :----: | :----: | :---------------: | :-----------------: | :-----------------: | :--------------: | :---------------: | :------------------------------: | :---------: | :---------------------------------------------------------------------------- |
| 1    | - |   -   |   -   |         -         |          -          |          -          |        -        |         -         |                0                |      0      | (vacía)                                                                      |
| 2    | 1 |   6   | 250000 | **1500000** | V Y V = **V** |    (no evalúa)    | **225000** | **1275000** |        **1275000**        | **1** | "Ana Costo:1500000 Desc:225000 Final:1275000"                                 |
| 3    | 2 |   2   | 180000 | **360000** | F Y V = **F** | F O V = **V** | **36000** | **324000** | 1275000+324000=**1599000** | **2** | "Luis Costo:360000 Desc:36000 Final:324000"                                   |
| 4    | 3 |   4   | 160000 | **640000** | F Y F = **F** | V O V = **V** | **64000** | **576000** | 1599000+576000=**2175000** | **3** | "Pedro Costo:640000 Desc:64000 Final:576000"                                  |
| 5    | 4 |   1   | 100000 | **100000** | F Y F = **F** | F O F = **F** |   **0**   | **100000** | 2175000+100000=**2275000** |      3      | "María Costo:100000 Desc:0 Final:100000"                                     |
| 6    | - |   -   |   -   |         -         |          -          |          -          |        -        |         -         |             2275000             |      3      | "Ingreso total: 2275000", "Con descuento: 3"                                  |
| 7    | - |   -   |   -   |         -         |          -          |          -          |        -        |         -         |             2275000             |      3      | cumplio_meta = (2275000>=1000000) Y NO(3>2) = V Y NO(V) = V Y F = **F** |
| 8    | - |   -   |   -   |         -         |          -          |          -          |        -        |         -         |             2275000             |      3      | "El hotel NO cumplió la meta."                                               |

**Conclusión:** Ingreso total 2,275,000 (≥ 1,000,000 ✅), pero 3 reservas con descuento (> 2) → `NO(3>2) = F` → **NO cumplió la meta**. ✅

---

#### 5. TABLAS DE VERDAD (15 pts)

> **Instrucción:** Complete la columna de resultado (V/F). Los valores ya están dados.

**Tabla A: Descuento 15% — `(noches >= 5) Y (tarifa > 200000)`** (5 pts)

| noches >= 5 | tarifa > 200000 | Resultado (Y) |
| :---------: | :-------------: | :-----------: |
|      F      |        F        |     ____     |
|      F      |        V        |     ____     |
|      V      |        F        |     ____     |
|      V      |        V        |     ____     |

**Tabla B: Descuento 10% — `(noches >= 3) O (tarifa > 150000)`** (5 pts)

| noches >= 3 | tarifa > 150000 | Resultado (O) |
| :---------: | :-------------: | :-----------: |
|      F      |        F        |     ____     |
|      F      |        V        |     ____     |
|      V      |        F        |     ____     |
|      V      |        V        |     ____     |

**Tabla C: Meta cumplida — `(ingreso_total >= 1000000) Y NO (con_descuento > 2)`** (5 pts)

| ingreso >= 1000000 | con_desc > 2 | NO (con_desc > 2) | Resultado (Y) |
| :----------------: | :----------: | :---------------: | :-----------: |
|         F         |      F      |       ____       |     ____     |
|         F         |      V      |       ____       |     ____     |
|         V         |      F      |       ____       |     ____     |
|         V         |      V      |       ____       |     ____     |

---

#### 6. VERIFICACIÓN (10 pts)

| Aspecto                              | Resultado                                                       |
| :----------------------------------- | :-------------------------------------------------------------- |
| ¿Usó tipos de datos variados?      | ✅ Cadena, Entero, Real, Lógico                                |
| ¿Usó ciclo?                        | ✅ `Para i = 1 Hasta 4`                                       |
| ¿Usó vector?                       | ✅ 3 vectores de 4 elementos                                    |
| ¿Usó operadores lógicos Y, O, NO? | ✅ Y (15%), O (10%), NO (meta)                                  |
| ¿Cumple el objetivo?                | ✅ **SÍ** — calcula, descuenta, acumula y verifica meta |

---

### 🔑 CLAVE DE RESPUESTAS — TABLAS DE VERDAD (PARCIAL 3)

**Tabla A:**

| noches >= 5 | tarifa > 200000 | Resultado (Y) |
| :---------: | :-------------: | :-----------: |
|      F      |        F        |  **F**  |
|      F      |        V        |  **F**  |
|      V      |        F        |  **F**  |
|      V      |        V        |  **V**  |

**Tabla B:**

| noches >= 3 | tarifa > 150000 | Resultado (O) |
| :---------: | :-------------: | :-----------: |
|      F      |        F        |  **F**  |
|      F      |        V        |  **V**  |
|      V      |        F        |  **V**  |
|      V      |        V        |  **V**  |

**Tabla C:**

| ingreso >= 1000000 | con_desc > 2 | NO (con_desc > 2) | Resultado (Y) |
| :----------------: | :----------: | :---------------: | :-----------: |
|         F         |      F      |    **V**    |  **F**  |
|         F         |      V      |    **F**    |  **F**  |
|         V         |      F      |    **V**    |  **V**  |
|         V         |      V      |    **F**    |  **F**  |

---

## 💡 CONSEJOS DEL AUTOR (incluir en la hoja del examen)

> *"Siempre que vaya a desarrollar un algoritmo, primero debe clarificar el objetivo para que sepa hacia dónde va y hasta dónde debe llegar."*

> *"No se olvide que lo único que necesita para realizar una buena prueba de escritorio es que usted, mientras la esté realizando, no 'razone', o sea, que actúe como si usted fuera un computador (que no piensa) y de manera autómata realice y obedezca una a una las órdenes establecidas en el algoritmo."*
