# A⁴MACDIS — Línea de avance

**Artefactos de Acompañamiento y asistencia para Adultos Mayores, Cuidadores y Discapacitados**

| | |
|---|---|
| **Versión del proyecto** | AMACDIS v1.5.0 · Modelo v0.8.x |
| **Fecha** | 1 de diciembre de 2026 |
| **Autor** | Fabián Catalán Vejar |
| **Coautor** | Claude Sonnet 5.5 |
| **Estado** | Borrador de trabajo. Sin datos de personas reales ni revisión de comité de ética |

---

## 1. Propósito de este documento

Este documento ordena en el tiempo lo que el proyecto ha hecho, lo que decidió y lo que falta. Reúne tres fuentes: la *Curva de investigación* (23 de octubre de 2026), el *README de avance* de la encuesta (v0.3.0) y los archivos de trabajo del cuestionario y del modelo. Señala, además, dónde esas fuentes no coinciden entre sí.

## 2. Estado en una frase

El proyecto pasó de una pregunta amplia ("¿mejora un artefacto la vida de la díada?") a una pregunta acotada y medible: **¿un objeto cotidiano cambia la carga que percibe quien cuida?** El diseño de 12 semanas está cerrado en lo esencial, pero los archivos de trabajo aún no lo reflejan y faltan los protocolos éticos para un piloto.

## 3. Línea de tiempo

```mermaid
flowchart LR
    F0["Fase 0<br/>Marco<br/>oct 2026"]:::hecho --> F1["Fase 1<br/>Instrumento y sistema<br/>oct-nov 2026"]:::desfasado --> F2["Fase 2<br/>Literatura<br/>nov 2026"]:::hecho --> F3["Fase 3<br/>Cierre de diseño v1.5.0<br/>nov-dic 2026"]:::hecho --> F4["Fase 4<br/>Publicación y alineación<br/>dic 2026"]:::curso --> F5["Fase 5<br/>Ética y protocolo"]:::pend --> F6["Fase 6<br/>Piloto de 12 semanas"]:::pend --> F7["Fase 7<br/>Calibración y análisis"]:::pend
    classDef hecho fill:#d4edda,stroke:#2e7d32,color:#000
    classDef curso fill:#fff3cd,stroke:#b58900,color:#000
    classDef pend fill:#f0f0f0,stroke:#777,color:#000
    classDef desfasado fill:#ffe5d0,stroke:#c26a00,color:#000
```

| Fase | Periodo | Contenido | Estado |
|---|---|---|---|
| **0. Marco** | oct 2026 | Curva de investigación (23 oct): definiciones, pregunta P0, marco de encuestas y tareas 1 y 2 | Hecho |
| **1. Instrumento y sistema** | oct–nov 2026 | Encuesta v0.3.0: 236 ítems en 17 módulos, 75 índices, normalizador, servicio Angular, pruebas con datos sintéticos. Cuestionario xlsx v0.8.2 (147 ítems, 23 sesiones) y modelo JSON v0.7.0 | Hecho, **desfasado** respecto del cierre |
| **2. Literatura** | nov 2026 | 82 papers resumidos (42 generales y 40 latinoamericanos/prototipos); cruce con el cuestionario (48 de 147 ítems con apoyo en la literatura); lectura completa de 4 de esos papers y del artículo de validación chilena del Zarit | Hecho (parcial: 4 de 82 verificados contra el texto completo) |
| **3. Cierre de diseño** | nov–dic 2026 | Pregunta acotada, diseño de 12 semanas, instrumentos elegidos, lista de lo que sale del modelo (ver sección 5) | Hecho, con ajustes pendientes |
| **4. Publicación y alineación** | dic 2026 | Repositorio público; actualizar xlsx y JSON a v1.5.0; licencia y README | En curso |
| **5. Ética y protocolo** | por definir | Comité de ética, consentimiento (incluidos los sensores), protocolo de seguridad y derivación | Pendiente |
| **6. Piloto de 12 semanas** | por definir | Pocas díadas; comprensión de preguntas, duración de sesiones y utilidad de las señales | Pendiente |
| **7. Calibración y análisis** | por definir | Calibrar umbrales con datos reales; revisión por terapia ocupacional o trabajo social | Pendiente |
| *Seguimiento a 12 meses* | — | Abandono del objeto en el largo plazo | Fuera del alcance de v1.5.0 |

## 4. Lo que está hecho

| Hito | Evidencia |
|---|---|
| Definiciones de alcance (díada, artefacto, aparato, componentes) | Curva de investigación, sección 1 |
| Banco de preguntas y motor de cálculo declarativo (el conocimiento vive en el JSON, no en el código) | README v0.3.0 |
| Verificación del motor contra una segunda implementación: 60 casos, 5.340 comparaciones, 0 diferencias | README v0.3.0 (datos sintéticos) |
| Cuestionario con tiempos por sesión | xlsx v0.8.2 |
| Modelo de índices y constantes | JSON, modelo v0.7.0 |
| Revisión crítica del enfoque frente a la literatura | Artículo *AMACDIS en Latinoamérica* |
| Cierre de diseño v1.5.0 | Resumen de cierre |

## 5. Decisiones vigentes (v1.5.0)

- **Pregunta:** ¿el objeto cambia la carga que **C** (quien cuida) percibe al cuidar? Quedan fuera la soledad, el bienestar general de la díada y la discapacidad como resultado.
- **Diseño:** 12 semanas en total, con línea base (S1–S4), entrega del objeto en S4 y reevaluación en S12. El alivio percibido se mide en S8, S10 y S12; las horas diarias de cuidado, en todas las sesiones.
- **Instrumentos elegidos:**
  - **BSFC-s** (carga del cuidador, 10 ítems, puntaje de 0 a 30), en lugar del Zarit-22.
  - **Katz** (dependencia de P en la vida diaria, 6 ítems) y **ACE-III** (cognición de P), en lugar del MMSE.
- **Sale del modelo:** `MAL_*`, `BIEN_*`, `CX_*` y los índices que dependen de ellos; 14 ítems de percepción y cognición que no alimentaban ninguna fórmula.
- **Se mantiene:** libertad (a través de su factor de carga e independencia) y los indicadores de gestión del objeto.

**Aún no analizado:** cómo cambian el calendario y el modelo con BSFC-s y ACE-III (por ejemplo, en qué sesiones se aplica BSFC-s). Tampoco están verificadas la versión en español ni la validación chilena de BSFC-s, ni las condiciones de uso actuales de ACE-III.

## 6. Cambios de alcance respecto del marco inicial

| Eje | Marco inicial (23 oct) | v1.5.0 (dic) |
|---|---|---|
| Pregunta | ¿Mejora un artefacto la vida de la díada? | ¿Cambia la carga que percibe C? |
| Qué se mide | Control percibido, soledad (UCLA y De Jong Gierveld), carga (Zarit), funcionalidad familiar (APGAR), contacto significativo, seguridad, uso y abandono | Carga percibida (BSFC-s), alivio, costo del objeto, horas de cuidado; uso y abandono como apoyo |
| Cuándo | 4 semanas, 12 semanas y 12 meses | 12 semanas en total |
| Comparación | Línea base propia y, si hay, grupo en lista de espera | Línea base propia, sin grupo control |
| Dependencia funcional | Tarea abierta (CIF, Katz, Barthel, Lawton) | Katz; cognición con ACE-III |

## 7. Lo que no cuadra entre los documentos

| Tema | Diferencia | Acción |
|---|---|---|
| **Número de ítems** | 236 (README), 147 (xlsx), 296 en una lista del JSON | Definir qué cuenta cada cifra |
| **Número de sesiones** | 6 (README), 23 (xlsx), 12 (v1.5.0) | Alinear con v1.5.0 |
| **Versiones** | README v0.3.0; JSON modelo 0.7.0 y AMACDIS 1.1.0; xlsx 0.8.2; cierre v1.5.0 | Unificar la numeración |
| **Citas de la Curva de investigación** | Schmidt 2026, Zhang (interfaz táctil), Xue 2025 y Vellone 2014 **no están** en los dos CSV de literatura. "P68" en el texto no coincide con el P68 del CSV (que es Zhou 2018, sobre necesidades de ayuda en actividades diarias) | Verificar cada cita contra su artículo; resolver la numeración |
| **Afirmación de la brecha** | "Ningún estudio mide a ambos miembros con un dispositivo asequible", pero Mortenson 2013 (44 díadas) mide a ambos con tecnología de apoyo | Acotar la frase (por ejemplo, a dispositivos de bajo costo en la región) |
| **Cifra de Xue** | "33,3% menos carga" aparece como demostrado; no pude verificarla | Citar con el diseño del estudio (mixto) y su limitación |
| **Sistema de encuesta y modelo del objeto** | No queda claro si el sistema del README (encuesta de caracterización previa al co-diseño) y el modelo de evaluación del objeto son el mismo | Decidir si son uno o dos componentes |
| **Fecha del resumen de cierre** | Dice 18 de noviembre; hoy es 1 de diciembre | Corregir antes de publicar |

## 8. Pendientes

1. **Decidir ahora:** reconciliar versiones, cifras y citas (sección 7) antes del primer commit público, y actualizar el resumen de cierre con BSFC-s, Katz y ACE-III.
2. **Decidir cuando ocurra** que se fije una fecha de piloto: el protocolo de seguridad, el consentimiento (incluidos los sensores), la revisión del comité de ética y el tamaño de la muestra.
3. **Puede esperar:** analizar el impacto de BSFC-s y ACE-III sobre el calendario y el modelo, y verificar su versión en español, su validación chilena y sus condiciones de uso.

## 9. Control de versiones de los documentos

| Documento | Versión o fecha | Estado |
|---|---|---|
| Curva de investigación (`amacdis.md`) | 23 oct 2026 | Definiciones vigentes; alcance reemplazado por v1.5.0 |
| README de avance (`README_avance.md`) | v0.3.0 | Borrador; sin licencia ni nombre de autor definidos |
| Cuestionario (`AMACDIS_cuestionario_tiempos_0_8_2.xlsx`) | v0.8.2 | Desfasado respecto de v1.5.0 |
| Modelo (`modelo_constantes.json`) | modelo 0.7.0 · AMACDIS 1.1.0 | Desfasado respecto de v1.5.0 |
| Resumen de cierre | v1.5.0 · modelo v0.8.x | Desactualizado (aún menciona Zarit-22 y MMSE); fecha por corregir |
| Revisión crítica *AMACDIS en Latinoamérica* | nov 2026 | Referencia; escrita antes de varias correcciones |
| Resúmenes de papers (2 CSV, 82 papers) | nov 2026 | Etiquetas de calidad informales; 3 sin DOI; 16 de 2026 por verificar |
