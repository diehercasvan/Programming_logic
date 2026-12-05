# 📝 TRES PARCIALES REDISEÑADOS — 120 MINUTOS / 100 PUNTOS

**Ajustes aplicados:**

- ⏱️ **Duración: 2 h 00 min** .
- 🎯 **Puntaje total: 100 puntos** con valor asignado por sección.
- 🔁 **Ciclos más cortos:** 3 iteraciones (Parical 1), 4 (Parcial 2), 4 (Parcial 3).
- 📊 **Vectores más pequeños:** 3–4 elementos.
- ✅ **Tablas de verdad con valores ya indicados:** el estudiante solo completa la columna de resultado (V/F), no inventa los datos.
- 🧪 **Prueba de escritorio acotada:** se dan los datos de entrada exactos y se pide completar la tabla.
- 📐 **Diagrama de flujo simplificado:** solo se exige el flujo principal (sin ramas internas menores).

---

## ⏱️ DISTRIBUCIÓN DEL TIEMPO (90 MINUTOS)

| Actividad                                      | Tiempo sugerido |    Puntos    |
| :--------------------------------------------- | :--------------: | :-----------: |
| Lectura y análisis del enunciado              |      5 min      |      —      |
| Declaración de variables y tipos              |      5 min      |      10      |
| Pseudocódigo (ciclo + vector + condicionales) |      20 min      |      30      |
| Diagrama de flujo (flujo principal)            |      15 min      |      15      |
| Prueba de escritorio (tabla de 4–5 filas)     |      15 min      |      20      |
| Tablas de verdad (valores ya dados)            |      10 min      |      15      |
| Verificación y conclusión                    |      5 min      |      10      |
| **Total**                                | **90 min** | **100** |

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

## "Control de Notas por Estudiante" — 120 min / 100 pts

---

### 📄 HOJA DEL ESTUDIANTE

**Nombre:** _________________________ **Documento:** _______________ **Fecha:** _________

**Tiempo:** 120 minutos · **Puntaje total:** 100 puntos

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

| Variable                      | Tipo | Uso |
| :---------------------------- | :--- | :-- |
| `nombres[3]`                |      |     |
| `notas[3]`                  |      |     |
| `entrego[3]`                |      |     |
| `i`                         |      |     |
| `suma`                      |      |     |
| `promedio`                  |      |     |
| `aprobadas`, `reprobadas` |      |     |

---

#### 2. PSEUDOCÓDIGO (30 pts)

```text
Algoritmo Control_Notas
Variables
  
  
Inicio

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

| Paso | Instrucción                          | i | notas[i] | entrego[i] | suma | aprob | reprob | Pantalla |
| :--- | :------------------------------------ | :-: | :------: | :--------: | :--: | :---: | :----: | :------- |
| 1    | Inicio                                | - |    -    |     -     |  0  |   0   |   0   | (vacía) |
| 2    | i=1, ¿1<=3? V                        | 1 |    -    |     -     |  0  |   0   |   0   | -        |
| 3    | Leer nombres[1], notas[1], entrego[1] |  |          |            |      |      |        |          |
| 4    | suma=0+4.5                            |  |          |            |      |      |        |          |
| 5    | i=2, ¿2<=3? V                        |  |          |            |      |      |        |          |
| 6    | Leer nombres[2], notas[2], entrego[2] |  |          |            |      |      |        |          |
| 7    | suma=4.5+2.8                          |  |          |            |      |      |        | -        |
| 8    | i=3, ¿3<=3? V                        |  |          |            |      |      |        |          |
| 9    | Leer nombres[3], notas[3], entrego[3] |  |          |            |      |      |        |          |
| 10   | suma=7.3+3.2                          |  |          |            |      |      |        |          |
| 11   | i=4, ¿4<=3? F → sale                |  |          |            |      |      |        |          |
| 12   | i=1, evalúa (4.5>=3.0)Y(V=V) → V    |  |          |            |      |      |        |          |
| 13   | i=2, evalúa (2.8>=3.0)Y(F=V) → F    |  |          |            |      |      |        |          |
| 14   | i=2, evalúa (2.8>=3.0)Y(F=F) → F    |  |          |            |      |      |        |          |
| 15   | i=3, evalúa (3.2>=3.0)Y(F=V) → F    |  |          |            |      |      |        |          |
| 16   | i=3, evalúa (3.2>=3.0)Y(F=F) → V    |  |          |            |      |      |        |          |
| 17   | promedio = 10.5/3                     |  |          |            |      |      |        |          |
| 18   | Escribir contadores                   |  |          |            |      |      |        |          |
| 19   | ¿(2>=2) O (3.5<3.0)? → V O F = V    |  |          |            |      |      |        |          |
| 20   | Fin                                   |  |          |            |      |      |        |          |

**Conclusión:** Promedio 3.5, 1 aprobada, 2 reprobadas →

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

# 🟡 PARCIAL 2 — GRUPO B (Salario Medio: 2–4 SMMLV)

## "Inventario de Tienda" — 120 min / 100 pts

---

### 📄 HOJA DEL ESTUDIANTE

**Nombre:** _________________________ **Documento:** _______________ **Fecha:** _________

**Tiempo:** 120 minutos · **Puntaje total:** 100 puntos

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

| Variable                     | Tipo | Uso                  |
| :--------------------------- | :--- | :------------------- |
| `nombres[4]`               |      | Nombres de productos |
| `precios[4]`               |      | Precio unitario      |
| `cantidades[4]`            |      |                      |
| `buscar`                   |      |                      |
| `i`                        |      |                      |
| `valor_total`              |      |                      |
| `agotados`, `reposicion` |      |                      |
| `encontrado`               |      |                      |

---

#### 2. PSEUDOCÓDIGO (30 pts)

```text
Algoritmo Inventario_Tienda
Variables
   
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

| Paso | Instrucción                                     | i | precios[i] | cant[i] | valor_total | agot | repos | encontrado | Pantalla                    |
| :--- | :----------------------------------------------- | :-: | :--------: | :-----: | :---------: | :--: | :---: | :---------: | :-------------------------- |
| 1    | Inicio                                           | - |     -     |    -    |      0      |  0  |   0   |      F      | (vacía)                    |
| 2    | i=1, ¿1<=4? V                                   | 1 |            |        |            |      |      |            | -                           |
| 3    | valor_total=0+25000                              | 1 |            |        |            |      |      |            | -                           |
| 4    | ¿10=0? F; ¿(10>0)Y(10<5)? F                    | 1 |            |        |            |      |      |            |                             |
| 5    | i=2, ¿2<=4? V                                   | 2 |            |        |            |      |      |            |                             |
| 6    | valor_total=25000+9600                           |  |            |        |            |      |      |            |                             |
| 7    | ¿3=0? F; ¿(3>0)Y(3<5)? V                       |  |            |        |            |      |      |            |                             |
| 8    | i=3, ¿3<=4? V                                   |  |            |        |            |      |      |            |                             |
| 9    | valor_total=34600+0                              |  |            |        |            |      |      |            |                             |
| 10   | ¿0=0? V                                         |  |            |        |            |      |      |            |                             |
| 11   | i=4, ¿4<=4? V                                   |  |            |        |            |      |      |            |                             |
| 12   | valor_total=34600+59500                          |  |            |        |            |      |      |            |                             |
| 13   | ¿7=0? F; ¿(7>0)Y(7<5)? F                       |  |            |        |            |      |      |            |                             |
| 14   | i=5, ¿5<=4? F → sale                           |  |            |        |            |      |      |            |                             |
| 15   | repos = 1 + 1                                    |  |            |        |            |      |      |            |                             |
| 16   | Escribir resumen                                 |  |            |        |            |      |      |            |                             |
| 17   | ¿(1>=2) O (94100<50000)? → F O F = **F** |  |            |        |            |      |      |            |                             |
| 18   | Leer buscar="Café"                              |  |            |        |            |      |      |            |                             |
| 19   | i=1, ¿Arroz="Café"? F                          |  |            |        |            |      |      |            |                             |
| 20   | i=2, ¿Leche="Café"? F                          |  |            |        |            |      |      |            |                             |
| 21   | i=3, ¿Pan="Café"? F                            |  |            |        |            |      |      |            |                             |
| 22   | i=4, ¿Café="Café"? **V**                | 4 |     -     |    -    |    94100    |  1  |   2   | **V** | "Encontrado en posición 4" |
| 23   | ¿NO V? → F                                     | - |     -     |    -    |    94100    |  1  |   2   |      V      | -                           |
| 24   | Fin                                              | - |     -     |    -    |    94100    |  1  |   2   |      V      | -                           |

**Conclusión:** Valor total 94100, 1 agotado, 2 requieren reposición, **NO** hay pedido urgente, "Café" encontrado ......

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

# 🔴 PARCIAL 3 — GRUPO C (Salario Alto: > 4 SMMLV)

## "Reservas de Hotel" — 120 min / 100 pts

---

### 📄 HOJA DEL ESTUDIANTE

**Nombre:** _________________________ **Documento:** _______________ **Fecha:** _________

**Tiempo:** 120 minutos · **Puntaje total:** 100 puntos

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

| Variable                                  | Tipo   | Uso        |
| :---------------------------------------- | :----- | :--------- |
| `nombres[4]`                            |        |            |
| `noches[4]`                             | Entero |            |
| `tarifas[4]`                            | Real   |            |
| `i`                                     | Entero | Índice    |
| `costo`, `descuento`, `costo_final` |        | Cálculos  |
| `ingreso_total`                         |        | Acumulador |
| `con_descuento`                         |        | Contador   |
| `cumplio_meta`                          |        | Bandera    |

---

#### 2. PSEUDOCÓDIGO (30 pts)

```text
Algoritmo Reservas_Hotel
Variables
    Carácter: nombres[4][30]
    Entero: noches[4], i, con_descuento
    Real: tarifas[4], costo, descuento, costo_final, ingreso_total
    Lógico: cumplio_meta
i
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

| Paso | i | noches | tarifa |      costo      | ¿(n>=5)Y(t>200k)? | ¿(n>=3)O(t>150k)? |      desc      |   costo_final   |          ingreso_total          |  con_desc  | Pantalla                                                                      |
| :--- | :-: | :----: | :----: | :--------------: | :-----------------: | :-----------------: | :-------------: | :--------------: | :------------------------------: | :---------: | :---------------------------------------------------------------------------- |
| 1    | - |   -   |   -   |        -        |          -          |          -          |        -        |        -        |                0                |      0      | (vacía)                                                                      |
| 2    | 1 |        |        |                  |                    |                    |                |                  |                                  |            | "Ana Costo:1500000 Desc:225000 Final:1275000"                                 |
| 3    | 2 |        |        |                  |                    |                    |                |                  |                                  |            | "Luis Costo:360000 Desc:36000 Final:324000"                                   |
| 4    | 3 |   4   | 160000 | **640000** | F Y F = **F** | V O V = **V** | **64000** | **576000** | 1599000+576000=**2175000** | **3** | "Pedro Costo:640000 Desc:64000 Final:576000"                                  |
| 5    | 4 |        |        |                  |                    |                    |                |                  |                                  |            | "María Costo:100000 Desc:0 Final:100000"                                     |
| 6    | - |   -   |   -   |        -        |          -          |          -          |        -        |        -        |             2275000             |      3      | "Ingreso total: 2275000", "Con descuento: 3"                                  |
| 7    |  |        |        |                  |                    |                    |                |                  |                                  |            | cumplio_meta = (2275000>=1000000) Y NO(3>2) = V Y NO(V) = V Y F = **F** |
| 8    |  |        |        |                  |                    |                    |                |                  |                                  |            | "El hotel NO cumplió la meta."                                               |

**Conclusión:** Ingreso total 2,275,000 (≥ 1,000,000 ✅), pero 3 reservas con descuento (> 2) → `NO(3>2) = F` → **NO cumplió ....**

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

# ⏱️ JUSTIFICACIÓN DEL TIEMPO (90 MINUTOS)

| Sección                                 |      Tiempo      | ¿Por qué es suficiente?                                                                             |
| :--------------------------------------- | :--------------: | :---------------------------------------------------------------------------------------------------- |
| **Análisis y variables (10 pts)** |      5 min      | Solo listar 6–8 variables con su tipo.                                                               |
| **Pseudocódigo (30 pts)**         |      20 min      | Ciclo de 3–4 iteraciones, 3 vectores pequeños, condicionales anidados simples.                      |
| **Diagrama de flujo (15 pts)**     |      15 min      | Solo flujo principal (sin ramas menores); se acepta dibujo esquemático.                              |
| **Prueba de escritorio (20 pts)**  |      15 min      | Datos de entrada **ya dados**; solo completar 4–6 filas de tabla.                              |
| **Tablas de verdad (15 pts)**      |      10 min      | **Valores de condiciones ya dados**; solo completar columna de resultado (4 filas × 3 tablas). |
| **Verificación (10 pts)**         |      5 min      | Marcar checklist y escribir conclusión breve.                                                        |
| **Lectura y revisión**            |      5 min      | —                                                                                                    |
| **Total**                          | **90 min** | ✅ **Suficiente y realista**                                                                    |

## 💡 CONSEJOS DEL AUTOR

> *"Siempre que vaya a desarrollar un algoritmo, primero debe clarificar el objetivo para que sepa hacia dónde va y hasta dónde debe llegar."*

> *"No se olvide que lo único que necesita para realizar una buena prueba de escritorio es que usted, mientras la esté realizando, no 'razone', o sea, que actúe como si usted fuera un computador (que no piensa) y de manera autómata realice y obedezca una a una las órdenes establecidas en el algoritmo."*

---
