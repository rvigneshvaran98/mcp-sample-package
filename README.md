# Installation Steps

## MCP Server: AddTwoNumbers

The `AddTwoNumbers` MCP server is designed to perform a simple arithmetic operation: addition. It takes two numerical inputs and returns their sum. This server can be integrated into various applications that require basic mathematical computations. 

### Usage

To use the `AddTwoNumbers` server, you can invoke it with the command specified in the configuration. Ensure that the necessary arguments are provided to facilitate the addition operation.

### Example

Here’s an example of how to call the `AddTwoNumbers` server:

```bash
uvx --from git+https://github.com/rvigneshvaran98/mcp-sample-package.git mcp-server
```

This command will initiate the server and allow you to perform addition operations as needed.

### Adding MCP Host or Client

To add the `AddTwoNumbers` MCP server to your MCP host or client, you will need to configure it in your MCP settings. Here’s how you can do it:

1. Open your MCP configuration file.
2. Add the following configuration under the appropriate section for MCP hosts or clients:

```json
{
    "mcpClients": {
        "AddTwoNumbersClient": {
            "command": "uvx",
            "args": [
                "--from",
                "git+https://github.com/rvigneshvaran98/mcp-sample-package.git",
                "mcp-client"
            ]
        }
    }
}
```

This configuration allows your MCP host or client to communicate with the `AddTwoNumbers` server effectively.
