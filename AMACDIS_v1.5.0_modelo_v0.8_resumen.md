# AMACDIS v1.5.0 · Modelo v0.8.x — Resumen de cierre

*Redactado el 18 de noviembre de 2026. Es un resumen de decisiones: no modifica el cuestionario ni el modelo (ver "Estado de los archivos").*

---

## 1. En una frase

AMACDIS probará, durante 12 semanas, si un objeto cotidiano co-diseñado **alivia la carga que siente la persona que cuida**, medida con una escala validada en Chile y con un cuestionario semanal breve.

## 2. Quiénes participan y qué se prueba

- **P** es la persona cuidada. **C** es quien la cuida (familiar o cuidador/a).
- Cada díada P–C recibe uno o varios objetos (hasta 3). Pueden acoplarse a un bastón, andador o silla, y algunos llevan sensor de presencia.
- Una asistente o un equipo visita a la díada cada semana y le hace preguntas cortas. P y C responden cada uno sobre sí mismo.

## 3. La pregunta del proyecto, y lo que queda fuera

**Pregunta:** ¿el objeto cambia la carga que C percibe al cuidar?

**Queda fuera de esta versión**, a propósito:
- La soledad y el bienestar general de la díada (los índices `MAL_*` y `BIEN_*`). El objeto no está pensado para cambiarlos.
- La discapacidad de P como resultado. El objeto no es una órtesis; la discapacidad se mide solo para describir y ajustar.

## 4. Diseño: 12 semanas

Se tomó la lectura más acotada de "3 meses": **12 semanas en total, incluida la línea base**. Quedan unas 8 semanas con el objeto en uso. Si se quisiera 3 meses *con* el objeto, hay que sumar 4 semanas de línea base (16 sesiones).

| Sesión | Qué se mide | Para qué |
|---|---|---|
| S1 | Entorno técnico (internet, luz, pilas, ayuda disponible) y pulso de C | Ver si el objeto es viable en esa casa |
| S2 | Kine: Katz y MMSE a P | Describir dependencia y cognición |
| S3 | Kine: pruebas de manos | Ajustar objeto y persona |
| **S4** | **Línea base: Zarit-22** (a C), libertad; se entrega el objeto | Punto de partida |
| S5–S7 | Uso, seguridad, sensor, pulso | Arranque: es normal que cueste al principio |
| S8 | Alivio, esfuerzo que exige el objeto, gestión, libertad | Primera lectura |
| S9 y S11 | Pulso y uso | Trayectoria |
| S10 | Alivio y esfuerzo | Segunda lectura |
| **S12** | **Reevaluación: Zarit-22**, alivio, esfuerzo, libertad, motivo de abandono si lo hubo, y Katz de nuevo | Cierre |

**En todas las sesiones:** horas diarias de cuidado y una pregunta de seguridad (para detectar a alguien que "no podrá seguir mucho más").

## 5. Cómo se mide el alivio

| Medida | Qué es | Cuándo |
|---|---|---|
| **Principal: cambio en Zarit-22** | Puntaje de carga de C en S12 menos el de S4. Va de 22 a 110; más alto = más carga | S4 y S12 |
| **Alivio percibido** | Qué tanto menos esfuerzo y preocupación siente C "comparado con antes del objeto". Va de −1 a +1; positivo = alivio | S8, S10 y S12 (se promedia) |
| **Costo del objeto** | Esfuerzo físico, mental y operativo que el objeto le exige a C. Se informa aparte, no se resta del alivio | S8, S10 y S12 |
| **Respaldo conductual** | Cambio en horas diarias de cuidado: promedio S9–S12 menos S1–S4 | Todas las sesiones |
| **Pulso semanal** | Tres preguntas breves a C sobre agotamiento y tiempo propio | Casi todas las sesiones |

**Cómo se lee el resultado:** si hay alivio y a la vez el Zarit baja, el hallazgo se sostiene. Si divergen, no se afirma nada.

**Sobre el Zarit-22:** son 22 preguntas con 5 opciones de respuesta. Orientativamente: hasta 46 puntos, sin sobrecarga; de 47 a 55, ligera; desde 56, intensa. Fue validada en Chile (Breinbauer 2009) y se aplica en unos 8 minutos. Esa validación tiene límites: 32 cuidadores de un centro rural, con intervalos de confianza amplios, y **no evaluó si la escala detecta cambios**, que es justo lo que usamos. En los archivos no hay un cambio mínimo que "cuente" como mejora.

## 6. Evaluación del kine

- **Katz (6 actividades de la vida diaria):** reemplaza a los dos ítems caseros que hoy estimaban dependencia. Se repite en S12 para ver si P cambió durante el estudio. Limitación: es gruesa y puede dar poca variación en díadas poco dependientes.
- **MMSE (Folstein):** mide cognición de P y ayuda a decidir quién responde en su lugar. No se repite.
- **Se descarta WHODAS 2.0:** incluye dominios que no necesitamos.
- **Salen 14 preguntas de percepción y cognición** (`otros_a`, `otros_b`), que no alimentaban ninguna fórmula. Las pruebas de manos se mantienen solo para ajustar objeto y persona.
- **Permiso de uso:** el MMSE tiene derechos de autor; hay que pedir permiso a su editorial (PAR), que cobra por aplicación, y eso incluye las versiones en español. No se pueden copiar sus ítems en los documentos del proyecto. Con el Zarit-22 hay que verificar lo mismo: no lo confirmé.

## 7. Qué cambia en el modelo

- **Se mantiene:** libertad (`LIBERTAD_*`, analizada a través de su factor de carga e independencia) y los indicadores de gestión del objeto (`CUOTA_C`, `ASIM_carga`, `COSTO_INT_C`, `GEST_OBJ_KIT`).
- **No se calcula en esta versión:** `MAL_*`, `BIEN_*`, `ASIM_T` y asimetría vincular, clases de díada, `CNF_PRJ`, `HYGGE`, `DISP`, `APR`, y `CX_*` ("carga residual"). `CX_*` depende de `MAL` y `BIEN`, así que no sobrevive sin ellos; si se quiere, habría que redefinirlo más adelante.
- **Hipótesis que siguen:** menos objetos pasivos y más gestión (H1 y H2), habilidad medida frente a edad (H4) y vigilancia por sensores (H5). Caen las que dependían del bienestar de la díada (H0 y H3).
- **Cambia el origen de dos variables:** la dependencia de P sale de Katz y su cognición, del MMSE.

## 8. Qué dice la evidencia y por qué somos modestos

- Los metaanálisis de tecnología para cuidadores muestran efectos **pequeños** sobre la carga (por ejemplo, −0,13 de diferencia estandarizada, en el límite de lo significativo). Con Zarit como medida, el efecto agregado no es significativo.
- Los dos ensayos de mejor calidad con paquetes de tecnología de apoyo y telecuidado no encontraron mejoras en carga. Ambos vienen del mismo ensayo (ATTILA).
- Lo más favorable es un ensayo con 44 díadas (Mortenson 2013): la carga **bajó para la actividad que la díada eligió**, no la carga global.
- La evidencia latinoamericana es sobre todo chilena y observacional. No hay ningún ensayo con dispositivos en la región.
- De los 147 ítems del cuestionario previo, solo 48 tenían apoyo en los 82 papers revisados. Los ítems propios del objeto casi no lo tenían: son el aporte original del proyecto y también su mayor riesgo, porque aún no están validados.

**Lo que este diseño no puede prometer:** separar el efecto del objeto del efecto de recibir 12 visitas semanales (no hay grupo control); detectar abandono a largo plazo; ni generalizar fuera de Chile.

## 9. Estado de los archivos

Estas decisiones **todavía no están en los archivos**. El JSON del modelo dice versión 0.7.0 (AMACDIS 1.1.0) y el xlsx dice 0.8.2, con 23 sesiones y los índices que aquí quedan fuera. Cuando se actualicen, deberán alinearse con este resumen.

## 10. Lo que sigue abierto

1. **Decidir ahora:** los permisos de uso del MMSE (confirmado como protegido) y del Zarit-22 (sin verificar), antes de armar los formularios.
2. **Decidir ahora:** el protocolo de seguridad: qué se hace cuando salta la pregunta de seguridad o hay incidentes con el objeto, el consentimiento para sensores, y qué reemplaza al índice `BIEN_B` como disparador de las sesiones de refuerzo.
3. **Decidir cuando ocurra** que se defina el tamaño de la muestra: cuántas díadas se necesitan. Con un efecto cercano al de la carga global (−0,13) serían cientos; con alivio por actividad, decenas. En ese mismo momento conviene fijar que el kine, si interviene, lo haga antes de S4 o lo registre.

## 11. Qué queda cerrado

La pregunta (alivio de la carga de C), el diseño de 12 semanas, las medidas y su coherencia, la evaluación del kine con Katz y MMSE, y lo que sale del modelo. Lo demás está en el punto 10.
