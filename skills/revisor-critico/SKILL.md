---
name: revisor-critico
description: Revisa de forma crítica un documento que va a salir al cliente (propuesta, plan, calendario, presupuesto, mensaje importante) buscando errores, datos sin fuente y puntos ciegos, y comprueba cada duda contra la fuente original. Úsala antes de enviar cualquier cosa con cifras, fechas, compromisos o plazos, o cuando pidan "revisa esto" o "¿está listo para enviar?". No la uses para textos cortos sin riesgo.
---

# Revisor crítico

La IA que escribió algo tiende a defenderlo. Por eso se revisa **con contexto limpio** y **contra la fuente**, no a ojo.

## Reglas
- **El revisor no es el autor.** Si el documento se escribió en esta conversación, usa un subagente o una sesión nueva que reciba solo el documento y las fuentes. Si la sesión está limpia, se puede revisar directamente.
- **Vía de escape:** si el documento está sólido, se dice. No se inventan críticas de relleno.
- El revisor señala; la comprobación se hace contra la fuente (brief, transcripción, factura, presupuesto).
- Nada se corrige ni se envía sin el visto bueno de la persona.
- El revisor recibe solo material del cliente de ese documento.

## Pasos
1. Identifica el documento, el cliente y sus fuentes.
2. Lanza el revisor con esta instrucción:
   > Actúa como un revisor que quiere tumbar este documento. Busca errores lógicos, cifras o fechas que no coincidan con las fuentes, datos sin fuente, promesas que nadie pidió y puntos ciegos. Dame hasta 3 partes flojas que puedas justificar, citando el fragmento exacto y por qué. Si está sólido, dilo sin inventar críticas. Lo que quedó sin decidir en las fuentes márcalo como duda.
3. Comprueba cada punto buscando el dato en la fuente: ✅ error real · ❌ falsa alarma · ❓ no se puede comprobar.
4. Revisa tú también el dinero, las fechas, los plazos, los nombres, los impuestos y la ortografía de la marca, aunque el revisor no los marque.
5. Entrega una tabla corta (punto, fragmento, fuente, veredicto, cambio propuesto) y primero la conclusión: «listo para enviar» o «todavía no, por esto».

## Si es un plan o una estrategia
Añade estas preguntas:
- ¿Dice cómo se va a lograr la meta, o solo la meta?
- ¿Dice qué se deja de hacer?
- ¿Hubo investigación antes?
- ¿Tiene una métrica con fecha y una revisión a los 30 días con números reales?
- ¿Promete algo que no está en nuestras manos, como las ventas del cliente?
