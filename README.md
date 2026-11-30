# Scaffold de la sesión 5 · MCP y RAG

Curso *Construye con IA* (IA Experience · Tecnara).

Una carpeta, `servidor-mcp/`, que se integra en el repo de vuestra startup: un servidor MCP de ejemplo y las piezas de un RAG, en Python con uv.

## Cómo se usa

En Claude Code, dentro del repo de vuestra startup, escribid:

```text
Integra el scaffold de https://github.com/IAExperience/tecnara-s5-servidor-mcp en nuestro repo siguiendo su servidor-mcp/INTEGRAR.md
```

Claude lo copia a vuestro repo sin tocar vuestra web. Lo demás se hace en clase.

## Qué hay dentro

- `servidor-mcp/servidor.py`: servidor MCP de ejemplo, la **bandeja de clientes**: lee, clasifica y responde los mensajes del formulario de contacto (4 tools, un resource y un prompt) y genera `bandeja.html`, un tablero que se ve en el navegador. En la práctica 1 lo adaptáis a vuestra startup, con vuestros propios mensajes (`ejemplo/mensajes.json`). `test_servidor.py` lo comprueba.
- `servidor-mcp/rag/`: indexar, buscar y preguntar con citas. En la práctica 2 escribís las funciones `trocear()` y `rrf()`.
- `servidor-mcp/chat/`: el chatbot de vuestra landing, ya hecho: una esfera abajo a la derecha que abre un chat que responde con vuestro RAG y cita la fuente. Para ponerlo, pegad las dos líneas que indica `chatbot.js` en vuestra web y encended su servidor con `uv run chat/servidor_chat.py` (dentro de `servidor-mcp/`). Los colores se cambian arriba del todo en `chatbot.css` y los textos, arriba en `chatbot.js`. Para verlo solo, abrid `chat/demo.html` con Live Server.
- `servidor-mcp/ejemplo/`: `mensajes.json` (8 mensajes inventados de la startup ficticia, como los que llegan por el formulario de contacto de su web), specs inventados, para probar, `cliente_referencia.py` (un cliente MCP que funciona, para rescatar a un equipo en la práctica 1c: `uv run ejemplo/cliente_referencia.py`, dentro de `servidor-mcp/`) y `web/index.html`, un formulario de contacto que avisa a un webhook de n8n (solo para la demo de n8n, que está en reserva).

Las claves van en `servidor-mcp/.env`, que nunca se sube a GitHub.
- `skills/prompt-mejorado/`: un regalo de Alessandro, la skill que convierte ideas sueltas en un prompt profesional. Para instalarla, pedídselo a Claude Code con el prompt de la sesión.
- `regalos/CLAUDE.md`: otro regalo, un CLAUDE.md global para que Claude trabaje igual de bien en todos vuestros proyectos. Se instala con el mismo prompt.
