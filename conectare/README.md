# Conectarea la Fons

Adresa conectorului este mereu aceeași:

```
https://mcp.fons.ro/mcp
```

Fons merge cu orice aplicație care acceptă servere MCP la distanță (Streamable HTTP) cu autentificare OAuth. Ai nevoie de un [cont Fons](https://fons.ro/cont/inregistrare); planul Start e gratuit. La prima folosire se deschide în browser pagina de autentificare Fons: intri în cont și apeși „Permite”.

- [Claude](#claude)
- [ChatGPT](#chatgpt)
- [Claude Code](#claude-code)
- [Gemini CLI](#gemini-cli)
- [VS Code (GitHub Copilot)](#vs-code-github-copilot)
- [Cursor](#cursor)
- [Le Chat (Mistral)](#le-chat-mistral)
- [LM Studio](#lm-studio)
- [Probleme frecvente](#probleme-frecvente)

## Claude

claude.ai sau aplicația Claude Desktop:

1. Setări → **Conectori**.
2. **Adaugă conector custom**.
3. Adresa: `https://mcp.fons.ro/mcp`, apoi confirmă.
4. La prima întrebare, Claude deschide pagina Fons: intri în cont și apeși „Permite”.

## ChatGPT

Fons este publicat în directorul de pluginuri ChatGPT: **[Fons în ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b0f3a307a18819182968983138d6e56)**.

1. Deschide [pagina Fons din ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b0f3a307a18819182968983138d6e56) sau caută „Fons” printre pluginuri.
2. Apasă butonul de adăugare a pluginului.
3. La prima folosire, ChatGPT deschide pagina Fons: intri în cont și apeși „Permite”.

Varianta manuală: Setări → **aplicații** sau **conectori** → conector nou cu adresa `https://mcp.fons.ro/mcp`.

Disponibilitatea conectorilor custom depinde de contul și abonamentul ChatGPT.

## Claude Code

```bash
claude mcp add --transport http fons https://mcp.fons.ro/mcp
```

Apoi, în Claude Code, `/mcp` → `fons` → autentificare.

## Gemini CLI

```bash
gemini mcp add --transport http fons https://mcp.fons.ro/mcp
```

Sau în `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "fons": { "httpUrl": "https://mcp.fons.ro/mcp" }
  }
}
```

Dacă autentificarea nu pornește singură, scrie în Gemini CLI `/mcp auth fons`.

## VS Code (GitHub Copilot)

1. Paleta de comenzi → **MCP: Add Server**.
2. Alege **HTTP** și introdu `https://mcp.fons.ro/mcp`.
3. Numele: `fons`. La prima folosire VS Code deschide pagina de autentificare Fons.

Sau în `.vscode/mcp.json`:

```json
{
  "servers": {
    "fons": { "type": "http", "url": "https://mcp.fons.ro/mcp" }
  }
}
```

## Cursor

În `~/.cursor/mcp.json` (pentru toate proiectele) sau `.cursor/mcp.json` (doar pentru proiect):

```json
{
  "mcpServers": {
    "fons": { "url": "https://mcp.fons.ro/mcp" }
  }
}
```

## Le Chat (Mistral)

1. Pagina **Connectors** → **+ Add Connector** → fila **Custom MCP Connector**.
2. Nume: `fons`; adresa: `https://mcp.fons.ro/mcp`.
3. **Connect** și autentificare.

Adăugarea unui conector custom cere drepturi de administrator în spațiul de lucru Le Chat.

## LM Studio

Din versiunea 0.4, în `mcp.json`:

```json
{
  "mcpServers": {
    "fons": { "url": "https://mcp.fons.ro/mcp" }
  }
}
```

## Probleme frecvente

**Conectorul nu apare.** Verifică adresa (`https://mcp.fons.ro/mcp`, fără spații) și dacă planul aplicației permite conectori custom. Repornește aplicația.

**„Aplicația nu este permisă”.** Alte aplicații (de exemplu Zed sau Windsurf) merg dacă folosesc pentru întoarcere o adresă locală (`http://localhost` sau `http://127.0.0.1`). Altfel, scrie-ne la contact@fons.ro.

**Am atins limita.** Ai folosit apelurile lunare ale planului. Limita se reînnoiește lunar; poți trece la un plan superior din [fons.ro](https://fons.ro).
