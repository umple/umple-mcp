# umple-mcp

An MCP (Model Context Protocol) server for [Umple](https://www.umple.org).
It lets AI tools such as Claude Code, Cursor and VS Code use Umple directly.

Status: beta. The first tool, `umple_validate`, is ready; more tools are planned.
Progress is tracked in [umple/umple#2275](https://github.com/umple/umple/issues/2275).
User documentation: [Umple MCP Server](https://manual.umple.org/?UmpleMCPServer.html) in the Umple user manual.

## Tools
- `umple_validate`: checks Umple code and returns its errors and warnings (file, line, message, link to the Umple manual).

## Requirements
- Node.js 20 or later
- Java 17 or later, on the PATH
- `umplesync.jar`, with its path in the `UMPLESYNC_JAR` environment variable. Download the latest one from https://try.umple.org/scripts/umplesync.jar, or build Umple (it is then at `~/umple/dist/umplesync.jar`)
- No Graphviz needed

AI tools start the server with only a few environment variables, so pass `UMPLESYNC_JAR` explicitly when you add the server, e.g. in Claude Code:

    claude mcp add umple-mcp -e UMPLESYNC_JAR=$HOME/umple/dist/umplesync.jar -- node /path/to/umple-mcp/build/index.js

## Install and build
    git clone https://github.com/umple/umple-mcp.git
    cd umple-mcp
    npm install
    npm run build

## Try it
- `npm test`: runs the tests (the tests that need Java are skipped when `UMPLESYNC_JAR` isn't set)
- `npm run smoke`: starts the server, lists its tools and calls `umple_validate` once
- `npm run inspect`: opens the server in MCP Inspector (open the printed link in a browser)

## Continuing this project
Read [HANDOFF.md](HANDOFF.md) first: where things stand, what we learned, and the next steps in order.

## License
MIT, see [LICENSE.md](LICENSE.md).
