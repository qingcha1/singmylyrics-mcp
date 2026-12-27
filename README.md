# SingMyLyrics MCP Server

[![Listed on MCPMails](https://mcpmails.com/directory/badge/singmylyrics.svg)](https://mcpmails.com/directory/singmylyrics)

A free, read-only remote [MCP](https://modelcontextprotocol.io) server for [SingMyLyrics](https://singmylyrics.com), the AI lyrics-to-song generator. Your assistant can browse public AI-generated songs, read their lyrics, list supported styles, get lyric-writing tips, and build a pre-filled link to the song generator. It never generates a song and never spends credits.

[![MCP](https://img.shields.io/badge/MCP-streamable--http-blue)](https://singmylyrics.com/mcp-server)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Website](https://img.shields.io/badge/site-singmylyrics.com-orange)](https://singmylyrics.com)

**中文简介：** SingMyLyrics 是把歌词变成歌曲的 AI 网站。这个 MCP 服务让 AI 助手可以检索社区公开歌曲、读取歌词、查看曲风、获取写词建议，并生成带预填歌词的网站链接。只读，不生成歌曲，不花积分，不暴露用户信息。

## Remote URL

```
https://singmylyrics.com/mcp
```

Transport: Streamable HTTP (stateless, JSON responses). No API key, no sign-in. Rate limit: 60 requests per minute per IP. Docs page: <https://singmylyrics.com/mcp-server>

## Connect your client

### Claude Code

```bash
claude mcp add --transport http singmylyrics https://singmylyrics.com/mcp
```

### Claude Desktop, Cursor, Windsurf (via `mcp-remote`)

```json
{
  "mcpServers": {
    "singmylyrics": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://singmylyrics.com/mcp"]
    }
  }
}
```

### Cursor (native URL)

```json
{
  "mcpServers": {
    "singmylyrics": { "url": "https://singmylyrics.com/mcp" }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "singmylyrics": { "type": "http", "url": "https://singmylyrics.com/mcp" }
  }
}
```

### Windsurf (native URL)

```json
{
  "mcpServers": {
    "singmylyrics": { "serverUrl": "https://singmylyrics.com/mcp" }
  }
}
```

## Tools

| Tool | Arguments | What it returns |
| --- | --- | --- |
| `list_styles` | none | Supported styles with notes, and the three quality tiers with prices. |
| `search_community_songs` | `query?`, `style?`, `sort?` (`recent`, `popular`, `trending`), `limit?` (1-20) | Public songs: title, style, lyric hook, song page URL. |
| `get_song` | `id` (id or slug) | Full lyrics and the page URL where the song can be played. Public songs only. |
| `build_song_link` | `lyrics?` or `theme?`, `style?` | A [singmylyrics.com](https://singmylyrics.com) link with the text pre-filled. You sign in and press generate yourself. |
| `lyrics_tips` | `style?` | Static advice on structure, rhyme and imagery. |

Styles: Pop, Rock, Hip-Hop / Rap, Country, R&B, Lo-Fi, EDM, Acoustic, K-Pop.

## Example prompts

- "Show me popular K-Pop songs on SingMyLyrics."
- "Find a public country song about winter and show me the lyrics."
- "Give me tips for writing a rap chorus."
- "Here are my lyrics. Make me a link that turns them into a Lo-Fi song."

## Try it with curl

```bash
curl -s https://singmylyrics.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_styles"}}'
```

## Privacy and scope

Only songs whose owners made them public are returned. Emails, accounts and private songs are never exposed. Lyrics you pass to `build_song_link` are placed in the returned URL and are not stored by the MCP server.

## Links

- Website: <https://singmylyrics.com>
- Make a song from your lyrics: <https://singmylyrics.com/lyrics-to-song>
- Explore public songs: <https://singmylyrics.com/songs>
- MCP docs page: <https://singmylyrics.com/mcp-server>

This repository holds the documentation and registry manifest (`server.json`). The service itself is hosted by SingMyLyrics. License: [MIT](LICENSE).
