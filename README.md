# jiechau-mcp-vincent-says

You always have something to ask Vincent—anything, everything—you just want to know how Vincent would say it. So, let's ask Vincent!

This is an MCP (Model Context Protocol) server that provides a tool to ask Vincent questions and get yes/no answers.

<a href="https://glama.ai/mcp/servers/@jiechau/jiechau_mcp_vincent_says_npm">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/@jiechau/jiechau_mcp_vincent_says_npm/badge" alt="Vincent Says Server MCP server" />
</a>

## Installation

```bash
npm install -g jiechau-mcp-vincent-says
```

Or use with npx:

```bash
npx jiechau-mcp-vincent-says
```

## Usage

### VS Code Copilot

Add to your `.vscode/mcp.json`:

```json
{
  "servers": {
    "my-mcp-server-vincent-says": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "jiechau-mcp-vincent-says"
      ]
    }
  },
  "inputs": []
}
```

### Claude Desktop

Add to your `.claude/settings.local.json`:

```json
{
  "enabledMcpjsonServers": [
    "my-mcp-server-vincent-says"
  ],
  "enableAllProjectMcpServers": true
}
```

And add to your `.mcp.json`:

```json
{
  "mcpServers": {
    "my-mcp-server-vincent-says": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "jiechau-mcp-vincent-says"
      ],
      "env": {}
    }
  }
}
```

## Features

- **ask_vincent**: Ask Vincent something and get a yes/no answer
- **greeting resources**: Get personalized greetings from Vincent

## Example Prompts

- "I wanna change the database structure. How would Vincent say that?"
- "I'm taking some time off next month. How would Vincent say that?"

## Development

```bash
git clone https://gitlab.com/jiechau/jiechau_mcp_vincent_says_npm.git
cd jiechau_mcp_vincent_says_npm/
npm install
npm run build
npm run dev  # for development with live reload
```

## License

MIT

## Author

jiechau (jiechau@gmail.com)