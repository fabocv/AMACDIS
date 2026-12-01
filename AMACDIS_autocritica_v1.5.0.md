# A⁴MACDIS — Autocrítica de la v1.5.0

| | |
|---|---|
| **Versión del proyecto** | AMACDIS v1.5.0 · Modelo v0.8.x |
| **Fecha** | 1 de diciembre de 2026 |
| **Autor** | Fabián Catalán Vejar |
| **Coautor** | Claude Sonnet 5.5 |
| **Estado** | Borrador. Reemplaza al artículo *AMACDIS en Latinoamérica* (nov 2026), escrito antes de varias correcciones |

**Cómo leer las marcas de confianza:** **[T]** verificado en el texto completo del paper · **[R]** solo en un resumen de nuestros CSV, sin leer el original · **[P]** cálculo propio, aproximado.

---

## 1. Veredicto corto

1. **El diseño actual es defendible como estudio exploratorio de 12 semanas, no como prueba de efecto.** Sin grupo control, no podemos separar el efecto del objeto del efecto de recibir 12 visitas.
2. **Lo que mejor sostiene nuestro enfoque es lo que mide cada paper: cambios pequeños en carga global y cambios mayores en carga por actividad.** Nuestro resultado principal (carga global) es justo donde la literatura es más débil.
3. **Los instrumentos que elegimos resolvieron un problema (licencias) y abrieron otro (validación).** BSFC-s no tiene, que sepamos, validación chilena ni datos de sensibilidad al cambio.
4. **La parte más original del proyecto (cómo se vive y se gestiona el objeto) sigue sin respaldo.** Es nuestro aporte y nuestro mayor riesgo.
5. **Varios errores fueron nuestros, no de la literatura.** Los listamos en la sección 5.

## 2. Qué decidimos (resumen)

- **Pregunta:** ¿el objeto cambia la carga que percibe C, quien cuida?
- **Diseño:** 12 semanas con línea base (S1–S4), entrega del objeto en S4 y reevaluación en S12; alivio percibido en S8, S10 y S12; horas diarias de cuidado en todas las sesiones.
- **Instrumentos:** BSFC-s (carga, 10 ítems), Katz (dependencia de P) y ACE-III (cognición de P).
- **Fuera de esta versión:** soledad, bienestar global de la díada, discapacidad como resultado, abandono a 12 meses.

## 3. Contra qué nos medimos

| Hallazgo de la literatura | Confianza |
|---|---|
| Los metaanálisis de tecnología para cuidadores muestran efectos pequeños sobre la carga: Zhou 2024, 14 ensayos, SMD −0,13 (IC95% −0,25 a 0,00). Es frágil: sin el estudio mayor da −0,05 en la tabla y −0,15 en la figura, y el propio paper se contradice | [T] |
| El efecto depende del control: −0,30 con lista de espera, −0,05 con atención habitual, +0,37 sin intervención. Con escala Zarit, −0,08 (no significativo) | [T] |
| Dispositivos de apoyo y casas inteligentes tienen **un ensayo cada uno** en ese metaanálisis (+0,19 y −0,10, ambos no significativos). El efecto agregado viene sobre todo de intervenciones por internet | [T] |
| Mortenson 2013 (44 díadas, lista de espera): la carga **por actividad** bajó (14 ítems; p = 0,013), la carga **global** no. Los cambios se mantuvieron en parte a 4 meses. No hubo cegamiento | [T] |
| Liang 2026 (SMD −0,26, intervalo de predicción −1,10 a 0,58), Lumini 2025 (d = −0,65 a corto plazo, I² = 75%) y los dos informes del ensayo ATTILA (nulos) | [R] |
| Hwang 2025 (n = 499, transversal, Corea): no usar dispositivos se asocia a más carga, **OR ajustado 2,56** (IC 1,38–4,90). Los OR que citamos antes eran crudos. Los autores advierten confusión económica | [T] |
| Soto-Guerrero 2024 (Chile, 207 díadas de cuidados paliativos): 32% con carga alta; cuidar sin ayuda OR 2,69; depresión OR 3,07; ansiedad OR 3,02. Las variables de carga objetiva casi no se asociaron a la carga subjetiva, lo que sugiere subreporte por familismo | [T] |
| La evidencia latinoamericana es sobre todo chilena y observacional, sin ensayos con dispositivos | [R] |

**Lo que esto implica:** esperamos un cambio pequeño en carga global y, si lo hay, mayor en lo que el objeto ataca directamente. Nuestra medida principal es global; el alivio percibido (`BEN_*`) es el más cercano a "por actividad", pero está sin validar.

## 4. Críticas al diseño v1.5.0

### 4.1. No hay grupo control
Las 12 visitas son una intervención en sí. Los ensayos con lista de espera muestran efectos más grandes que los de atención habitual (−0,30 frente a −0,05), así que un diseño pre-post probablemente **sobreestima**. Qué hacemos: no atribuimos causalidad; el reporte se limita a descripción y consistencia entre medidas.

### 4.2. El resultado principal descansa en un instrumento poco probado para nuestro uso
BSFC-s tiene 10 ítems (0 a 30 puntos; clasificación 0–4 baja, 5–14 moderada, 15–30 alta). Los autores lo proponen como medida de resultado en intervenciones, pero dicen que falta estudiar su confiabilidad test-retest. Se validó con cuidadores alemanes de personas con demencia **[R]**. No verificamos versión en español, validación chilena ni sensibilidad al cambio. Además **no incluye tiempo propio ni un ítem de carga global**, que son los más cercanos a lo que un objeto podría aliviar. Qué hacemos: mantenemos el pulso de tres ítems (agotamiento y tiempo propio) y proponemos aplicar BSFC-s dos veces en la línea base para estimar estabilidad en nuestra propia muestra (**decisión pendiente**).

### 4.3. El alivio percibido (`BEN_*`) es nuevo y retrospectivo
Pregunta por el cambio "comparado con antes". No hay validación, y es vulnerable a expectativa y deseabilidad social (Mortenson reconoce el mismo problema; en Chile, Soto-Guerrero sugiere subreporte por familismo). Su redacción además puede confundirse con el esfuerzo que exige el objeto (`ESF_*`). Qué hacemos: pretest cognitivo con una o dos díadas y contraste con el cambio en BSFC-s y en horas de cuidado. **No hay un umbral definido de cuánta correlación esperamos.**

### 4.4. La exposición es corta
Quedan unas 8 semanas con el objeto, y el arranque suele costar (Howard documenta casi 6 horas de tiempo clínico por dispositivo **[R]**). Se observa el efecto temprano y no el abandono a largo plazo, que la literatura ubica sobre todo en el primer año (Phillips 1993 **[R]**).

### 4.5. Perdimos el resultado de la díada
El marco original prometía medir a ambos miembros y vigilar efectos cruzados. Hoy los resultados son solo de C; P aporta covariables (Katz, ACE-III). Si el hallazgo de Vellone que citamos en la Curva de investigación fuera cierto (lo que ayuda a uno puede perjudicar al otro; no lo hemos verificado), **no lo detectaríamos**. La palabra "díada" sigue en el nombre; en el diseño actual es más un contexto que una unidad de análisis.

### 4.6. Tamaño de muestra sin definir
Sin N no podemos anticipar qué se detecta. Como orden de magnitud, con prueba pareada, α = 0,05 y poder 80% **[P]**: d = 0,9 (aprox. del cambio por actividad en Mortenson) pide unas 10 díadas; d = 0,5, unas 31; d = 0,26, unas 116; d = 0,13, unas 464. Es una aproximación gruesa: trata diferencias entre grupos como cambios dentro de cada persona.

### 4.7. La medida cognitiva y la funcional tienen costos
- **Katz** es breve (6 ítems) pero gruesa: puede dar poca variación en díadas poco dependientes y no cubre movilidad ni escaleras.
- **ACE-III** tiene validación argentino-chilena (70 personas con Alzheimer, 31 con demencia frontotemporal y 139 controles; corte 86 sobre 100) **[R]**, pero ese corte sirve para diagnosticar demencia, no para decidir quién puede responder con fiabilidad. Es más larga y requiere capacitación. La regla que decide cuándo responde C por P (`RESP_PROXY`) **no está definida**.

### 4.8. Licencias y condiciones de uso
Según las fuentes que consultamos en noviembre (sin verificar los términos vigentes): el MMSE requiere permiso de su editorial y se cobra por aplicación, también en español; el Zarit-22 es gratuito para investigación académica sin financiamiento con permiso de su licenciante, y de pago en otros casos. ACE-III y BSFC-s figuran como gratuitos, con advertencias. **Falta confirmarlo por escrito y revisar qué se puede reproducir en documentos públicos.**

### 4.9. Cultura, género y contexto
La mayoría de los cuidadores en la evidencia chilena son mujeres (75–78% en Soto-Guerrero) y hijas o cónyuges. Nuestro catálogo no pregunta parentesco, empleo ni costo, y varios ítems dicen "mi compañero/a", lo que supone una pareja. Todas nuestras medidas son autorreportadas.

### 4.10. Ética y seguridad
Hay una pregunta de seguridad en todas las sesiones, pero no está definido qué se hace ante una respuesta de riesgo, ni el consentimiento para sensores, ni la revisión de un comité de ética. Sin eso no debería aplicarse a personas reales.

## 5. Críticas al proceso: lo que hicimos mal

### 5.1. El diseño se achicó mucho
Pasamos de 296 ítems en el JSON, 236 en el README y 147 en el cuestionario a un diseño de 12 sesiones; de 23 sesiones a 12; de 24 constantes sin calibrar a casi ninguna. Eso es una mejora, pero muestra que construimos mucho antes de cerrar la pregunta.

### 5.2. Circularidad con la literatura
El mapeo de ítems a papers se hizo después de escribir los ítems. Por eso "48 de 147 ítems con apoyo" es conversación con la literatura, **no validación**.

### 5.3. Dependencia de resúmenes
Los 82 resúmenes (CSV) fueron generados en otro chat. Solo 4 de esos papers y el artículo de validación del Zarit se verificaron con el texto completo. Las etiquetas de calidad y dirección del efecto son juicios informales; 3 papers no tienen DOI y 16 son de 2026.

### 5.4. Errores detectados y corregidos

| Error | Corrección |
|---|---|
| Afirmamos que la mayoría de los estudios mide a un solo miembro de la díada, sin haberlo contado | Hay estudios con díadas (Mortenson 2013 y otros en los CSV). La brecha, si existe, es medir a ambos **sobre sí mismos con los mismos ítems**; no está cuantificada |
| Citamos OR de Hwang que eran crudos | Ajustado: 2,56 por no usar dispositivos |
| "Pérez-Cruz 2018" | Es Soto-Guerrero et al. 2024 (en línea en 2023); el año del CSV está mal |
| Ofrecimos ACE-R como alternativa gratuita sin verificar | Es ACE-III. ACE-R probablemente arrastre los derechos del MMSE (inferencia nuestra) |
| Diseñamos con MMSE y Zarit-22 sin revisar licencias | Cambiamos a ACE-III y BSFC-s |
| Las citas de la Curva de investigación (Schmidt, Zhang, Xue, Vellone) no están en los CSV, y "P68" apunta a otro paper | Pendiente de verificar contra los artículos |
| El resumen de cierre dice 18 de noviembre y menciona Zarit-22 y MMSE | Pendiente de corregir |

## 6. Qué podremos y qué no podremos afirmar

| Podremos | No podremos |
|---|---|
| Describir el cambio en BSFC-s entre S4 y S12 por díada y en conjunto | Atribuir el cambio al objeto (sin control, con visitas semanales y maduración) |
| Ver si alivio, costo del objeto y horas de cuidado se mueven en la misma dirección | Comparar directamente con los metaanálisis (otro instrumento, sin cambio mínimo importante definido) |
| Documentar arranque, uso y abandono durante 8 semanas | Hablar de abandono a largo plazo |
| Explorar hipótesis sobre cómo se gestiona el objeto | Afirmar efectos sobre la soledad o el bienestar de P |
| Generar un primer dato chileno de díadas con objeto | Generalizar a otros contextos de la región |

## 7. Pendientes

1. **Decidir ahora:** reconciliar versiones, cifras y citas antes del primer commit público, y actualizar el resumen de cierre con BSFC-s, Katz y ACE-III.
2. **Decidir cuando ocurra** que se fije fecha de piloto: protocolo de seguridad y consentimiento, comité de ética, N, regla de `RESP_PROXY` y si BSFC-s se aplica dos veces en la línea base.
3. **Puede esperar:** verificar versión en español, validación chilena y condiciones de uso de BSFC-s y ACE-III, y los permisos de uso.

## 8. Qué queda cerrado

La lectura honesta del estado: un diseño exploratorio coherente, con las limitaciones de la sección 4 y los errores de la sección 5 reconocidos. No queda cerrada la validación de los instrumentos elegidos ni la verificación de la literatura.
