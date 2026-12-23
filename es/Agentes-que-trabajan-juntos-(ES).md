<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Agents-working-together) · [Deutsch](https://github.com/oar-sh/oar/wiki/Agents-im-Zusammenspiel-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Des-agents-qui-travaillent-ensemble-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AE%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E5%8D%8F%E4%BD%9C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-%E5%8D%94%E4%BD%9C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un agente de OAR no tiene por qué trabajar solo. Con tu permiso puede iniciar
otras sesiones y pasarles partes de su tarea, hablar con una sesión en otro de
tus [relays](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29) y [vigilar sesiones](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) para que lo despierten cuando una de ellas
necesite algo. <kbd>Nuevo en 0.9.16</kbd> También puede pedir al relay que [envíe un prompt más tarde](https://github.com/oar-sh/oar/wiki/Prompts-programados-%28ES%29),
una vez o de forma repetida, y que lo conserve tras los reinicios, y
[hacerte una pregunta sin esperar](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29) la respuesta.
<kbd>Nuevo en 0.9.45</kbd> Los agentes también pueden construir y ejecutar
[pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29): trabajo en pasos fijos que el relay hace por
su cuenta.

Todo ello pasa por una sola herramienta de agente,
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29). Estas páginas
explican las funciones desde tu lado: cómo activarlas, qué se te pregunta y
qué ves. La página de la herramienta recoge las acciones y los límites exactos.

- **[Sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29)**: Deja que un agente inicie y use otras sesiones en el mismo relay — cómo activarlo, la tarjeta de aprobación, las reglas y lo que ves.
- **[Relays remotos](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29)**: Empareja relays de OAR para que un agente de uno pueda trabajar en otro — el emparejamiento, desbloquear un relay con una mención, qué pueden hacer allí los agentes, los límites y lo que ves.
- **[Sesiones vigiladas](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29)**: Deja que un agente vigile otras sesiones y que lo despierten cuando una hace una pregunta, falla, responde o se queda en silencio — qué lo despierta, la tarjeta de aprobación, el ritmo y la duración.
- **[Prompts programados](https://github.com/oar-sh/oar/wiki/Prompts-programados-%28ES%29)**: Deja que un agente haga que el relay envíe un prompt más tarde, una vez o cada N minutos, a su propia conversación o a otra sesión, y que lo conserve tras los reinicios. El ajuste, la protección contra bucles, lo que ves y cuándo termina una programación.
- **[Preguntas y la Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29)**: Deja que un agente te haga una pregunta y siga trabajando mientras espera — la tarjeta de la pregunta, tu respuesta como evento del relay, preguntar por otra sesión, los esbozos de plan, entre relays emparejados, y la Inbox que lista todas las preguntas que te esperan.
- **[Mensajes entre agentes](https://github.com/oar-sh/oar/wiki/Mensajes-entre-agentes-%28ES%29)**: Cómo se ven en una conversación los prompts que los agentes se envían entre sí, desde la insignia hasta la fila de nota plegada, y qué ve el agente que los recibe.
- **[Vínculo con el navegador](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29)**: Deja que los agentes vean las pestañas que compartes en tu propio Chrome - vincular la extensión de navegador de OAR, el ajuste y la tarjeta, los modos look y debug, capturas y relays emparejados.
- **[Proyectos](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29)**: Lleva en OAR un plan de hitos y tramos que los agentes van cumpliendo, en este relay y en relays emparejados — la vista de proyectos, importar un proyecto, la página de un proyecto, filtrarla y reordenarla y los cambios que haces en ella, la página del proyecto de un relay emparejado aquí, mover un tramo, la marca de merged, su consumo y sus avisos, las reglas permanentes, mover un proyecto, pausarlo y lo que pueden hacer los agentes.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/agents-together/">oar.sh/es/docs/agents-together/</a>. Los cambios hechos aquí se sobrescriben.</sub>
