# 📄 PARCIAL INTEGRADOR — "Sistema de Parqueadero"

## Versiones: 👨‍🎓 Estudiante (imprimible)

**Asignatura:** Lógica de Programación
**Tema:** Algoritmo, variables, tipos de datos, pseudocódigo, diagrama de flujo, prueba de escritorio y tablas de verdad
**Duración:** 90 minutos · **Puntaje:** 100 puntos · **Modalidad:** Individual

---

## 📋 CONDICIONES DE ENTREGA (aplican a ambas versiones)

| Aspecto                        | Indicación                                                                                                                                                                                       |
| :----------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Desarrollo**           | Todo el ejercicio se resuelve **a mano en una hoja de papel** (una o varias hojas, según necesidad).                                                                                       |
| **Entrega 1**            | **Foto de la(s) hoja(s)** convertida a **PDF** (puede usar la cámara del celular y unir las imágenes en PDF).                                                                       |
| **Entrega 2**            | **Video explicando el proceso** (duración sugerida: 5–8 minutos). Debe mostrar la hoja y explicar: objetivo, variables, pseudocódigo, diagrama, prueba de escritorio y tablas de verdad. |
| **Envío**               | Correo electrónico al docente con **asunto** que incluya: `Parcial Parqueadero - [Nombre completo] - [Número de documento]`.                                                            |
| **Nombre de archivos**   | `Parcial_Parqueadero_[NombreApellido]_[Documento].pdf` y `Video_Parcial_[NombreApellido]_[Documento].mp4` (o enlace al video).                                                                |
| **Fecha y hora límite** | La indicada por el docente. No se reciben entregas fuera de plazo sin justificación.                                                                                                             |
| **Originalidad**         | El trabajo es individual. El video debe ser grabado por el estudiante explicando su propio desarrollo.                                                                                            |

**Formato del asunto del correo (obligatorio):**

```
Parcial Parqueadero - Juan Pérez - 1023456789
```

**Cuerpo del correo (obligatorio):**

```
Nombre completo: Juan Pérez
Número de documento: 1023456789
Grupo: [A / B / C]
Programa: [nombre del programa]
Adjuntos: PDF de la hoja + enlace/archivo del video
```

---

# 👨‍🎓 VERSIÓN ESTUDIANTE (IMPRIMIBLE)

---

## 📝 PARCIAL INTEGRADOR — "Sistema de Parqueadero"

### Hoja del Estudiante

**Nombre completo:** _________________________________________________
**Número de documento:** ______________________
**Fecha:** _______________ **Grupo:** ______
**Tiempo:** 90 minutos · **Puntaje total:** 100 puntos

---

### 📌 ENUNCIADO

Un parqueadero registra **4 vehículos** en vectores paralelos. Para cada vehículo se lee: **placa** (Cadena), **horas de permanencia** (Entero) y **tarifa por hora** (Real). El algoritmo debe:

1. Leer los 4 registros en 3 vectores paralelos.
2. Recorrer con un **ciclo `Para i = 1 Hasta 4`** y para cada vehículo:
   - Calcular el **valor a pagar**: `pago = horas * tarifa`.
   - Aplicar un **descuento del 10%** si `(horas >= 5) Y (tarifa > 3000)`.
   - En caso contrario, **sin descuento**.
   - Mostrar: placa, pago sin descuento, descuento y pago final.
3. Acumular el **recaudo total** del parqueadero (suma de pagos finales).
4. Contar cuántos vehículos **obtuvieron descuento**.
5. Determinar si el parqueadero **tuvo buena jornada**: `(recaudo_total >= 50000) Y NO (con_descuento > 3)`.
6. Buscar una **placa** (Cadena) e indicar si está o no en el parqueadero.

**Datos de entrada para la prueba de escritorio:**

| Placa  | Horas | Tarifa |
| :----- | :---: | :----: |
| ABC123 |   6   |  4000  |
| XYZ789 |   2   |  3500  |
| DEF456 |   5   |  2800  |
| GHI012 |   8   |  3200  |

**Placa a buscar:** "DEF456"

---

### 📊 DISTRIBUCIÓN DE PUNTOS

| Sección                                                        |    Puntos    | Tiempo sugerido |
| :-------------------------------------------------------------- | :-----------: | :--------------: |
| **0. Algoritmo y definición de variables (OBLIGATORIO)** | **10** |      8 min      |
| **1. Tipos de datos (justificación)**                    | **10** |      5 min      |
| **2. Pseudocódigo**                                      | **25** |      20 min      |
| **3. Diagrama de flujo (flujo principal)**                | **15** |      15 min      |
| **4. Prueba de escritorio**                               | **20** |      17 min      |
| **5. Tablas de verdad**                                   | **10** |      10 min      |
| **6. Verificación y conclusión**                        | **10** |      5 min      |
| **Total**                                                 | **100** | **90 min** |

> ⚠️ **Regla de oro:** La Sección 0 es **obligatoria**. Si no la entrega, las secciones 1–6 se califican sobre las variables que haya declarado en la Sección 2 (si existen) o sobre lo que se pueda inferir.

---

## ✅ SECCIÓN 0 — ALGORITMO Y DEFINICIÓN DE VARIABLES (10 pts) — OBLIGATORIO

**Instrucción:** Antes de cualquier otra sección, escriba:

1. El **objetivo** del algoritmo en una frase.
2. La **tabla de variables** con nombre, tipo y uso.

**Objetivo:**

---

---

| Variable | Tipo | Uso |
| :------- | :--- | :-- |
|          |      |     |
|          |      |     |
|          |      |     |
|          |      |     |
|          |      |     |
|          |      |     |
|          |      |     |
|          |      |     |
|          |      |     |

---

## ✅ SECCIÓN 1 — TIPOS DE DATOS (10 pts)

**Instrucción:** Complete la tabla justificando el tipo elegido para cada variable.

| Variable          | Tipo elegido | ¿Por qué ese tipo? |
| :---------------- | :----------- | :------------------- |
| `placas`        |              |                      |
| `horas`         |              |                      |
| `tarifas`       |              |                      |
| `descuento`     |              |                      |
| `con_descuento` |              |                      |
| `encontrado`    |              |                      |

**Pregunta adicional (2 pts):** ¿Por qué `horas` no puede ser Real?

---

---

---

## ✅ SECCIÓN 2 — PSEUDOCÓDIGO (25 pts)

**Instrucción:** Escriba el pseudocódigo completo con `Inicio`/`Fin`, declaración de variables, ciclo, condicionales y búsqueda. Use indentación.

```text
(escriba aquí su pseudocódigo en la hoja de papel)
```

---

## ✅ SECCIÓN 3 — DIAGRAMA DE FLUJO (15 pts)

**Instrucción:** Dibuje el **flujo principal** del algoritmo: lectura con ciclo, procesamiento con decisión, acumulación, verificación de jornada y búsqueda. No es necesario detallar cada rama interna menor.

**Espacio para el diagrama:** (dibuje en la hoja de papel)

---

## ✅ SECCIÓN 4 — PRUEBA DE ESCRITORIO (20 pts)

**Instrucción:** Complete la tabla paso a paso con los datos ya dados. No invente valores; ejecute como un computador.

**Datos de entrada:**

| Placa  | Horas | Tarifa |
| :----- | :---: | :----: |
| ABC123 |   6   |  4000  |
| XYZ789 |   2   |  3500  |
| DEF456 |   5   |  2800  |
| GHI012 |   8   |  3200  |

**Placa a buscar:** "DEF456"

| Paso | Instrucción | i | horas[i] | tarifa[i] | pago | desc | pago_final | recaudo | con_desc | Pantalla |
| :--- | :----------- | :-: | :------: | :-------: | :--: | :--: | :--------: | :-----: | :------: | :------- |
| 1    | Inicio       | - |    -    |     -     |  -  |  -  |     -     |    0    |    0    |          |
| 2    |              |  |          |          |      |      |            |        |          |          |
| 3    |              |  |          |          |      |      |            |        |          |          |
| 4    |              |  |          |          |      |      |            |        |          |          |
| 5    |              |  |          |          |      |      |            |        |          |          |
| 6    |              |  |          |          |      |      |            |        |          |          |
| 7    |              |  |          |          |      |      |            |        |          |          |
| 8    |              |  |          |          |      |      |            |        |          |          |
| 9    |              |  |          |          |      |      |            |        |          |          |
| 10   |              |  |          |          |      |      |            |        |          |          |
| 11   |              |  |          |          |      |      |            |        |          |          |
| 12   |              |  |          |          |      |      |            |        |          |          |
| 13   |              |  |          |          |      |      |            |        |          |          |
| 14   |              |  |          |          |      |      |            |        |          |          |
| 15   |              |  |          |          |      |      |            |        |          |          |
| 16   |              |  |          |          |      |      |            |        |          |          |

**Conclusión de la prueba:**

---

---

---

## ✅ SECCIÓN 5 — TABLAS DE VERDAD (10 pts)

**Instrucción:** Complete la columna de resultado (V/F). Los valores de las condiciones **ya están dados**.

**Tabla A: Descuento del 10% — `(horas >= 5) Y (tarifa > 3000)`** (4 pts)

| horas >= 5 | tarifa > 3000 | Resultado (Y) |
| :--------: | :-----------: | :-----------: |
|     F     |       F       |     ____     |
|     F     |       V       |     ____     |
|     V     |       F       |     ____     |
|     V     |       V       |     ____     |

**Tabla B: Buena jornada — `(recaudo_total >= 50000) Y NO (con_descuento > 3)`** (6 pts)

| recaudo >= 50000 | con_desc > 3 | NO (con_desc > 3) | Resultado (Y) |
| :--------------: | :----------: | :---------------: | :-----------: |
|        F        |      F      |       ____       |     ____     |
|        F        |      V      |       ____       |     ____     |
|        V        |      F      |       ____       |     ____     |
|        V        |      V      |       ____       |     ____     |

---

## ✅ SECCIÓN 6 — VERIFICACIÓN Y CONCLUSIÓN (10 pts)

**Instrucción:** Marque con ✔️ los conceptos que usó y escriba una conclusión de 2–3 líneas respondiendo: ¿el algoritmo cumple el objetivo? ¿Por qué?

| Concepto                                                | ¿Lo usó? |
| :------------------------------------------------------ | :--------: |
| Tipos de datos variados (Cadena, Entero, Real, Lógico) |     ☐     |
| Ciclo `Para`                                          |     ☐     |
| Vector (3 vectores paralelos)                           |     ☐     |
| Condicional anidado                                     |     ☐     |
| Operadores lógicos Y, NO                               |     ☐     |
| Acumulador                                              |     ☐     |
| Contador                                                |     ☐     |
| Búsqueda con bandera lógica                           |     ☐     |

**Conclusión:**

---

---

---

---

## 📤 INSTRUCCIONES DE ENTREGA (para el estudiante)

1. **Resuelva todo a mano** en hoja(s) de papel. Puede usar lápiz o bolígrafo; escriba con letra legible.
2. **Tome foto** de todas las hojas (asegúrese de que se lea bien).
3. **Convierta las fotos a PDF** (puede usar la app de cámara del celular, Google Drive, o unir imágenes en un PDF).
4. **Grabe un video** explicando el proceso (5–8 min). Muestre la hoja y explique: objetivo, variables, pseudocódigo, diagrama, prueba de escritorio y tablas de verdad. Hable claro y sin leer un guion; demuestre que entiende.
5. **Envíe el correo** al docente con:
   - **Asunto:** `Parcial Parqueadero - [Nombre completo] - [Número de documento]`
   - **Cuerpo:** nombre completo, número de documento, grupo, programa.
   - **Adjuntos:** PDF de la hoja + archivo de video o enlace (Drive/YouTube no listado).
6. **Nombre de archivos:** `Parcial_Parqueadero_[NombreApellido]_[Documento].pdf` y `Video_Parcial_[NombreApellido]_[Documento].mp4`.

---

## 📊 RÚBRICA DE EVALUACIÓN (100 PUNTOS) — visible para el estudiante

| Sección                           |    Puntos    | Excelente (100%)                                                              | Bueno (75%)                                 | Regular (50%)                              | Insuficiente (25%)        |
| :--------------------------------- | :-----------: | :---------------------------------------------------------------------------- | :------------------------------------------ | :----------------------------------------- | :------------------------ |
| **0. Algoritmo y variables** |      10      | Objetivo claro + tabla completa con tipos correctos.                          | Objetivo claro, 1–2 variables sin tipo.    | Objetivo confuso o variables incompletas.  | No entrega.               |
| **1. Tipos de datos**        |      10      | Justifica correctamente los 6 tipos + pregunta adicional.                     | 4–5 correctos.                             | 2–3 correctos.                            | 0–1 correctos.           |
| **2. Pseudocódigo**         |      25      | Completo, indentado, ciclo + condicional + acumulador + contador + búsqueda. | Pequeños errores de sintaxis.              | Errores lógicos notorios.                 | Incomprensible o ausente. |
| **3. Diagrama de flujo**     |      15      | Símbolos correctos, flujo coherente con pseudocódigo.                       | Símbolos correctos, pequeños errores.     | Símbolos incorrectos o flujo confuso.     | Ausente o ilegible.       |
| **4. Prueba de escritorio**  |      20      | Tabla completa (12+ filas), valores correctos, conclusión.                   | Tabla casi completa, 1–2 errores.          | Tabla incompleta o con varios errores.     | No presenta tabla.        |
| **5. Tablas de verdad**      |      10      | Ambas tablas correctas (8 celdas).                                            | 6–7 celdas correctas.                      | 4–5 celdas correctas.                     | 0–3 celdas correctas.    |
| **6. Verificación**         |      10      | Checklist completo + conclusión correcta y justificada.                      | Checklist casi completo, conclusión breve. | Checklist incompleto o conclusión débil. | No concluye.              |
| **Total**                    | **100** |                                                                               |                                             |                                            |                           |

---

## 💡 CONSEJOS DEL AUTOR

> *"Siempre que vaya a desarrollar un algoritmo, primero debe clarificar el objetivo para que sepa hacia dónde va y hasta dónde debe llegar."*

> *"No se olvide que lo único que necesita para realizar una buena prueba de escritorio es que usted, mientras la esté realizando, no 'razone', o sea, que actúe como si usted fuera un computador (que no piensa) y de manera autómata realice y obedezca una a una las órdenes establecidas en el algoritmo."*

> *"Las variables son como una cajitas de diferentes tamaños y, por tal motivo, se deben declarar previamente para que el computador las dimensione de acuerdo a las necesidades."*

---
