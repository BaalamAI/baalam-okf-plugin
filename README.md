# Baalam OKF Plugin (MCP)

Plugin y skill oficiales para mejorar el conocimiento (OKF) de tu agente de Baalam desde **Claude Code**, **Claude Desktop / claude.ai**, **ChatGPT** y **Gemini CLI**.

Descarga la versión más nueva a tu computadora, trabaja en archivos locales, muestra la diferencia exacta, propone el cambio, corre sus evals y lo publica. **Nada se propone ni se publica sin tu confirmación.**

Todo el trabajo va por el lakehouse de Baalam: no hace falta git, ni un PR, ni compilar el agente.

---

## 1. Claude Code

```sh
claude plugin marketplace add BaalamAI/baalam-okf-plugin
claude plugin install baalam-okf@baalam
```

Luego en Claude Code:
1. Ejecuta `/mcp`, selecciona `okf` e inicia sesión con tu cuenta de Baalam.
2. Usa la skill `/baalam-okf:editar-okf` para editar, evaluar y publicar los documentos del OKF.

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
- Entran el equipo de Baalam y los dueños de cada organización, que solo ven lo suyo.
- Correr evals, publicar y leer conversaciones se abre por organización: si contesta `access denied`, pídeselo a Baalam. Cada lectura de conversaciones queda registrada.
- Los evals cuestan dinero: cada pedido gasta US$0.50 como máximo, y cada organización tiene un tope al mes.
- Una versión que también cambia documentos internos la publica Baalam.
