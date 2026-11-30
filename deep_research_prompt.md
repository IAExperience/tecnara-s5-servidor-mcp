Investiga a fondo y redacta un informe en Markdown sobre «La IA en las pymes españolas en 2026: qué se está adoptando, qué servicios se venden y qué exige la ley (AI Act y RGPD)».

<contexto>
Hoy es [FECHA DE HOY]. Tu entrenamiento es anterior: busca lo que pueda haber cambiado (cifras de adopción, calendario del Reglamento de IA, guías de la AEPD) antes de afirmarlo.

El informe es material de un curso para 29 recién titulados de DAW, DAM y ASIR (Tecnara, Zaragoza). Cada equipo tiene una startup ficticia que vende servicios digitales a empresas. Lo usarán de dos formas:
- En la sesión 5 lo indexan en el RAG de su startup: el RAG trocea el documento por encabezados y responde citando `archivo#encabezado`. Por eso cada sección tiene que entenderse sola.
- En la sesión 7 diseñan un «pack de agentes de IA para tu empresa» que venderían a pymes: el informe les da el mercado, los casos que se compran y los límites legales.
</contexto>

<instrucciones>
1. Investiga con fuentes primarias siempre que existan: INE, Eurostat, ONTSI y Red.es, Comisión Europea, AEPD, el texto del Reglamento (UE) 2024/1689, y estudios de consultoras o patronales con metodología publicada. Usa prensa solo para contexto y márcalo.
2. Cubre estos bloques, en este orden:
   - Adopción de IA en las pymes españolas en 2026: cifras por tamaño de empresa y por sector, comparadas con la UE.
   - Para qué la usan de verdad: los casos de uso más extendidos, con ejemplos concretos.
   - Qué servicios de IA se están vendiendo a pymes: chatbots, automatización, agentes, formación. Incluye modelos de precio habituales (cuota, implantación, por uso) con horquillas solo si hay fuente.
   - Barreras: coste, falta de talento, datos y confianza.
   - Qué exige la ley: Reglamento de IA (calendario de obligaciones vigente, transparencia del artículo 50, prácticas prohibidas, alto riesgo) y RGPD aplicado a la IA (base jurídica, encargado de tratamiento y DPA, minimización, decisiones automatizadas del artículo 22).
   - Ayudas y programas públicos para pymes que estén vigentes (Kit Digital u otros), con fechas.
   - Oportunidades para una startup que vende agentes de IA a pymes: qué compran, qué temen y cómo se gana su confianza.
3. Verifica cada cifra en su fuente. Si dos fuentes dan cifras distintas, da las dos con su fecha y explica por qué difieren. Si una cifra no se puede verificar, no la incluyas.
4. Distingue siempre lo que ya está en vigor de lo anunciado y de lo especulativo.
5. Al final, escribe las dos listas de preguntas de prueba descritas en el formato.
</instrucciones>

<formato>
- Un único archivo Markdown en español de España, de unas 4.000 a 6.000 palabras.
- Título `#` y un resumen ejecutivo de 8 a 10 líneas.
- Un `##` por bloque y `###` para los apartados. Los encabezados deben ser descriptivos («### Obligaciones de transparencia del artículo 50»), porque son la cita que verá el alumno.
- Cada sección empieza con una frase que la sitúa («En este apartado…»), para que se entienda aunque se lea suelta.
- Cada dato lleva su fuente al final de la frase: `([Organismo, título](URL), fecha)`.
- Tablas cuando compares cifras, sectores o calendarios.
- Una sección final `## Preguntas de prueba para el RAG` con dos listas:
  - «Preguntas que el informe responde»: 8, cada una con el encabezado donde está la respuesta.
  - «Preguntas que el informe no responde»: 5 que suenen plausibles pero cuya respuesta no esté en el texto, para comprobar que el RAG dice «no lo sé».
- Una sección final `## Fuentes` con todas las URL y su fecha de consulta.
</formato>

<restricciones>
- Datos de personas reales solo si son públicos y relevantes (cargos institucionales): el documento se indexará y se repartirá.
- Lo legal, como divulgación: añade al principio una línea que diga que el informe no es asesoramiento jurídico, porque lo leerán personas que no son juristas.
- Escribe para recién titulados: frases claras y términos técnicos explicados la primera vez.
- Si un apartado no tiene fuentes fiables suficientes, dilo en ese apartado en lugar de rellenarlo.
</restricciones>

<ejemplos>
<example>
<input>Sección sobre adopción por tamaño de empresa</input>
<output>
### Adopción de IA según el tamaño de la empresa

En este apartado se compara cuánto usan la IA las microempresas, las pequeñas y las medianas en España.

| Tamaño | Empresas que usan IA | Fuente |
|---|---|---|
| … | …% | ([INE, Encuesta sobre uso de TIC en las empresas](URL), año) |

La diferencia entre … y … se explica sobre todo por … ([fuente](URL), fecha).
</output>
<rationale>Encabezado descriptivo, frase que sitúa la sección, tabla para comparar cifras y fuente con fecha en cada dato.</rationale>
</example>
<example>
<input>Cifra con fuentes que no coinciden</input>
<output>
Las estimaciones no coinciden: el INE da un …% para 2025 ([INE](URL), fecha), mientras que [estudio] habla de un …% ([fuente](URL), fecha). La diferencia viene de que el INE solo cuenta empresas de 10 o más empleados.
</output>
<rationale>Da las dos cifras con su fecha y explica el porqué, en lugar de elegir una en silencio.</rationale>
</example>
<example>
<input>Pregunta de prueba que el informe no responde</input>
<output>
- ¿Cuántas pymes de Zaragoza han contratado agentes de IA este año? (El informe no baja a datos por ciudad.)
</output>
<rationale>Suena a algo que podría estar, pero no está: es la trampa perfecta para comprobar que el RAG no inventa.</rationale>
</example>
</ejemplos>

<ajustes_recomendados>
/modelo   Claude Opus 5.5 en Claude Code (extensión de VS Code), en modo de investigación con agentes en segundo plano
/esfuerzo high  (muchas fuentes y cifras que verificar; max solo si quieres apurar la verificación)
/voice    informativo-técnico-formal
</ajustes_recomendados>
