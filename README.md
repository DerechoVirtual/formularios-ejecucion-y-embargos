# Ejecución de sentencias y embargos — Demandas y solicitudes I

> Plugin `formularios-ejecucion-y-embargos` · **29 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para ejecutar lo ganado: demanda ejecutiva (título judicial, no judicial, laudo, acuerdo de mediación), ejecución provisional, embargo y mejora de embargo, averiguación patrimonial, subasta, lanzamiento, ejecución hipotecaria, tercerías, oposición del ejecutado y liquidación de intereses y costas.

Esta parte reúne: **Demandas y solicitudes I**.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-ejecucion-y-embargos:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-ejecucion-y-embargos
/plugin install formularios-ejecucion-y-embargos@formularios-ejecucion-y-embargos
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-ejecucion-y-embargos`.

## Otras partes de esta colección

Los formularios de «Ejecución de sentencias y embargos» están repartidos en varios plugins. Instala los que necesites:

- [formularios-ejecucion-y-embargos-demandas-2](https://github.com/DerechoVirtual/formularios-ejecucion-y-embargos-demandas-2): Demandas y solicitudes II
- [formularios-ejecucion-y-embargos-contestaciones-y-recursos](https://github.com/DerechoVirtual/formularios-ejecucion-y-embargos-contestaciones-y-recursos): Contestaciones y oposiciones y Recursos
- [formularios-ejecucion-y-embargos-tramite-1](https://github.com/DerechoVirtual/formularios-ejecucion-y-embargos-tramite-1): Escritos de trámite I
- [formularios-ejecucion-y-embargos-tramite-2](https://github.com/DerechoVirtual/formularios-ejecucion-y-embargos-tramite-2): Escritos de trámite II
- [formularios-ejecucion-y-embargos-documentos](https://github.com/DerechoVirtual/formularios-ejecucion-y-embargos-documentos): Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos

## Formularios

Este plugin trae 29 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-ejecucion-y-embargos:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
