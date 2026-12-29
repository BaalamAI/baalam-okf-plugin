# Baalam OKF Plugin (MCP)

Plugin y skill oficiales para editar el conocimiento (OKF) de tu agente de Baalam desde **Claude Code**, **Claude Desktop / claude.ai**, **ChatGPT** y **Gemini CLI**.

Descarga la versión más nueva a tu computadora, trabaja en archivos locales, muestra la diferencia exacta, propone el cambio con tu confirmación y sigue su estado. **Publicar a producción siempre lo hace una persona en la consola de Baalam.**

---

## 1. Claude Code

```sh
claude plugin marketplace add BaalamAI/baalam-okf-plugin
claude plugin install baalam-okf@baalam
```

Luego en Claude Code:
1. Ejecuta `/mcp`, selecciona `okf` e inicia sesión con tu cuenta de Baalam.
2. Usa la skill `/baalam-okf:editar-okf` para editar cualquier documento del OKF.

---

## 2. claude.ai, Claude Desktop y ChatGPT

Agrega un **conector MCP personalizado** con:
- **URL:** `https://okf-mcp.baalam.ai/mcp`
- **Client ID:** `okf-claude`
- **Client Secret:** *(vacío / PKCE)*

---

## 3. Gemini CLI

Agrega esto a `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "okf": {
      "httpUrl": "https://okf-mcp.baalam.ai/mcp",
      "oauth": {
        "enabled": true,
        "clientId": "okf-claude",
        "redirectUri": "http://localhost:47823/oauth/callback"
      }
    }
  }
}
```

Luego autentica con `/mcp auth okf`.

---

## Notas importantes

- El puerto local **`47823`** debe estar libre durante el inicio de sesión en Claude Code / Gemini CLI.
- Cerrar sesión o cambiar de organización en la consola de Baalam revoca la sesión MCP: vuelve a iniciar sesión.
- Ninguna herramienta del MCP publica cambios a producción; siempre se aprueban y publican desde la consola de Baalam.
- El equipo de Baalam también puede buscar y leer conversaciones para encontrar qué corregir. Los clientes no tienen esas herramientas, y cada lectura queda registrada.
