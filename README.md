# Blanqueo, delitos societarios y penal económico (parte 2 de 2) · España

> Plugin `modelos-penal-economico-espana-parte-2` · **23 formularios** · parte 2 de 2 · requiere Jurisprudenciator

## Para qué sirve

Delitos económicos y de empresa: 23 formularios revisados el 17-11-2026, cada uno convertido en una skill que lo rellena paso a paso (blanqueo, delitos societarios, secretos de empresa, mercado y consumidores, delito contable tributario). Parte 2 de 2: escritos de acusación, escritos de defensa. Requiere Jurisprudenciator conectado: sin él las skills no redactan ni verifican nada.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el escrito en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

Esta parte trae:

- **Escritos de acusación** (10)
- **Escritos de defensa** (13)

## Las 2 partes de este plugin

«Blanqueo, delitos societarios y penal económico · España» se ha dividido en 2 plugins para que cada uno cumpla el tamaño máximo del directorio de Claude. Instala la parte que necesites o todas:

- Parte 1: [`modelos-penal-economico-espana`](https://github.com/DerechoVirtual/modelos-juridicos-penal-espana/tree/main/plugins/modelos-penal-economico-espana) · Conformidad, Recursos e impugnaciones, Querellas y denuncias
- **Parte 2: [`modelos-penal-economico-espana-parte-2`](https://github.com/DerechoVirtual/modelos-penal-economico-espana-parte-2)** · Escritos de acusación, Escritos de defensa

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del escrito (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el escrito con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/modelos-penal-economico-espana-parte-2:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de presentarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/modelos-penal-economico-espana-parte-2
/plugin install modelos-penal-economico-espana-parte-2@modelos-penal-economico-espana-parte-2
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/modelos-penal-economico-espana-parte-2`.

## Formularios

La lista completa de esta parte, con el número y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/modelos-penal-economico-espana-parte-2:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
