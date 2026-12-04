---
name: indice
description: "Índice de los 29 formularios de Ejecución de sentencias y embargos — Demandas y solicitudes I. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Ejecución de sentencias y embargos — Demandas y solicitudes I: índice de formularios

> Plugin `formularios-ejecucion-y-embargos` · 29 formularios · normativa revisada el 25-11-2026.

## Qué es

Para ejecutar lo ganado: demanda ejecutiva (título judicial, no judicial, laudo, acuerdo de mediación), ejecución provisional, embargo y mejora de embargo, averiguación patrimonial, subasta, lanzamiento, ejecución hipotecaria, tercerías, oposición del ejecutado y liquidación de intereses y costas.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-ejecucion-y-embargos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-ejecucion-y-embargos-demandas-2`: Demandas y solicitudes II
- `formularios-ejecucion-y-embargos-contestaciones-y-recursos`: Contestaciones y oposiciones y Recursos
- `formularios-ejecucion-y-embargos-tramite-1`: Escritos de trámite I
- `formularios-ejecucion-y-embargos-tramite-2`: Escritos de trámite II
- `formularios-ejecucion-y-embargos-documentos`: Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos

### Demandas, peticiones y solicitudes iniciales (29)

| Código | Formulario | Skill |
|---|---|---|
| CIV-1397 | Demanda ejecutiva basada en auto que homologa una transacción judicial | `demanda-ejecutiva-basada-auto-homologa-transaccion-civ-1397` |
| CIV-1451 | Demanda de ejecución provisional para cobrar la pensión compensatoria fijada en sentencia | `demanda-ejecucion-provisional-cobrar-pension-civ-1451` |
| CIV-1460 | Demanda de ejecución forzosa del auto de medidas provisionales previas | `demanda-ejecucion-forzosa-auto-medidas-provisionales-civ-1460` |
| CIV-1462 | Demanda de ejecución por impago de la compensación económica (art. 232.5 CCCat) | `demanda-ejecucion-impago-compensacion-economica-art-civ-1462` |
| CIV-1464 | Demanda ejecutiva basada en el auto que homologa un acuerdo de mediación | `demanda-ejecutiva-basada-auto-homologa-acuerdo-civ-1464` |
| CIV-1466 | Demanda ejecutiva basada en aval bancario de la Ley 57 de 1968 sobre cantidades anticipadas | `demanda-ejecutiva-basada-aval-bancario-ley-57-1968-civ-1466` |
| CIV-1475 | Demanda de ejecución provisional de una medida definitiva sobre régimen de visitas | `demanda-ejecucion-provisional-medida-definitiva-sobre-civ-1475` |
| CIV-1486 | Demanda de ejecución de un laudo arbitral de consumo | `demanda-ejecucion-laudo-arbitral-consumo-civ-1486` |
| CIV-1495 | Demanda ejecutiva basada en escritura pública de préstamo | `demanda-ejecutiva-basada-escritura-publica-prestamo-civ-1495` |
| CIV-1512 | Demanda de ejecución de póliza de crédito garantizada con prenda de acciones cotizadas | `demanda-ejecucion-poliza-credito-garantizada-prenda-civ-1512` |
| CIV-1557 | Demanda ejecutiva basada en título extrajudicial | `demanda-ejecutiva-basada-titulo-extrajudicial-civ-1557` |
| CIV-1559 | Demanda ejecutiva basada en título judicial | `demanda-ejecutiva-basada-titulo-judicial-civ-1559` |
| CIV-1568 | Demanda de ejecución provisional de sentencia de condena al pago de cantidad líquida | `demanda-ejecucion-provisional-sentencia-condena-pago-civ-1568` |
| CIV-1575 | Demanda de ejecución provisional de sentencia en materia de arrendamientos | `demanda-ejecucion-provisional-sentencia-materia-civ-1575` |
| CIV-1596 | Demanda de reconocimiento y ejecución en España de resolución extranjera con convenio | `demanda-reconocimiento-ejecucion-espana-resolucion-civ-1596` |
| CIV-1605 | Demanda de ejecución de título judicial extranjero conforme al Reglamento (CE) 44 2001 | `demanda-ejecucion-titulo-judicial-extranjero-conforme-civ-1605` |
| CIV-1618 | Demanda ejecutiva basada en auto de cuantía máxima por el seguro obligatorio de vehículos de motor | `demanda-ejecutiva-basada-auto-cuantia-maxima-seguro-civ-1618` |
| CIV-1625 | Demanda de ejecución provisional con indicación de los bienes sobre los que trabar embargo | `demanda-ejecucion-provisional-indicacion-bienes-sobre-civ-1625` |
| CIV-1626 | Demanda de ejecución provisional sin conocer bienes sobre los que trabar embargo | `demanda-ejecucion-provisional-sin-conocer-bienes-sobre-civ-1626` |
| CIV-1654 | Demanda ejecutiva basada en sentencia firme ante el tribunal competente para la ejecución | `demanda-ejecutiva-basada-sentencia-firme-ante-tribunal-civ-1654` |
| CIV-1668 | Demanda ejecutiva basada en título que obliga a entregar bienes inmuebles (art. 703 LEC) | `demanda-ejecutiva-basada-titulo-obliga-entregar-bienes-civ-1668` |
| CIV-1671 | Demanda ejecutiva basada en título que obliga a entregar una cosa mueble cierta y determinada | `demanda-ejecutiva-basada-titulo-obliga-entregar-cosa-civ-1671` |
| CIV-1672 | Demanda ejecutiva basada en título que obliga a entregar cosas genéricas o indeterminadas | `demanda-ejecutiva-basada-titulo-obliga-entregar-cosas-civ-1672` |
| CIV-1689 | Demanda de ejecución provisional de sentencia dictada en segunda instancia (arts. 535 a 537 LEC) | `demanda-ejecucion-provisional-sentencia-dictada-civ-1689` |
| CIV-1690 | Demanda de ejecución provisional de sentencia de condena no dineraria | `demanda-ejecucion-provisional-sentencia-condena-no-civ-1690` |
| CIV-2840 | Demanda de exequátur de sentencia extranjera del Convenio de Bruselas con averiguación de bienes | `demanda-exequatur-sentencia-extranjera-convenio-civ-2840` |
| CIV-2874 | Demanda de ejecución para que el otro progenitor entregue al hijo conforme a la custodia fijada | `demanda-ejecucion-otro-progenitor-entregue-hijo-civ-2874` |
| CIV-2878 | Demanda de ejecución provisional de medidas patrimoniales antes de elevar los autos en apelación | `demanda-ejecucion-provisional-medidas-patrimoniales-civ-2878` |
| CIV-2879 | Demanda de ejecución dineraria de sentencia matrimonial para cobrar las cantidades impagadas | `demanda-ejecucion-dineraria-sentencia-matrimonial-civ-2879` |
