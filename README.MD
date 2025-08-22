# Kontent.ai AI Agent with MCP

This project demonstrates the integration of Kontent.ai tools with the Model Context Protocol (MCP) in a simple chatbot. It provides an AI assistant with the ability to interact directly with your Kontent.ai content management system through natural language conversations.

## Key Features

- **Kontent.ai Integration**: Direct access to the Kontent.ai Management and Delivery APIs through MCP
- **LLM Provider Flexibility**: Works with any LLM that follows OpenAI API standards (tested with OpenAI's GPT-4o mini)
- **Dynamic Tool Integration**: Tools are declared in the system prompt, ensuring compatibility across different LLMs
- **Server Configuration**: Simple JSON configuration for the Kontent.ai MCP server

## Requirements

- Python 3.10 or higher
- `python-dotenv`
- `requests`
- `mcp`
- `uvicorn`

## Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/yourusername/kontent-ai-agent.git
   cd kontent-ai-agent
   ```

2. **Create and activate a virtual environment:**

   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install the dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables:**

   Create a `.env` file in the root directory and add your API keys:

   ```plaintext
   OPENAI_API_KEY=your_openai_api_key_here
   KONTENT_API_KEY=your_kontent_api_key_here
   KONTENT_ENVIRONMENT_ID=your_environment_id_here
   ```

5. **Configure the server:**

   The project includes a `servers_config.json` file configured for Kontent.ai MCP server:

   ```json
   {
     "mcpServers": {
       "kontent-ai-stdio": {
         "command": "npx",
         "args": ["@kontent-ai/mcp-server@latest", "stdio"],
         "env": {
           "KONTENT_API_KEY": "${env:KONTENT_API_KEY}",
           "KONTENT_ENVIRONMENT_ID": "${env:KONTENT_ENVIRONMENT_ID}"
         }
       }
     }
   }
   ```

## Usage

1. **Run the chatbot:**

   ```bash
   python main.py
   ```

2. **Interact with the assistant:**
   
   The assistant will automatically connect to your Kontent.ai instance and can respond to queries to:
   - Create, modify, and manage content types
   - Add and edit content items
   - Manage taxonomy groups
   - Query content using the Delivery API
   - And more

3. **Exit the session:**

   Type `quit` or `exit` to end the session.

## Architecture

- **Tool Discovery**: Kontent.ai tools are automatically discovered from the configured MCP server
- **System Prompt**: Tools are dynamically included in the system prompt, allowing the LLM to understand available capabilities
- **Server Integration**: Supports the Kontent.ai MCP server through Node.js (npx)

### Key Components

- **Configuration**: Manages environment variables and server configurations
- **Server**: Handles MCP server initialization, tool discovery, and execution
- **Tool**: Represents individual tools with their properties and formatting
- **LLMClient**: Manages communication with the LLM provider (OpenAI)
- **ChatSession**: Orchestrates the interaction between user, LLM, and tools

## Examples of Use Cases

- Content model creation and management
- Bulk content operations
- Content querying and analysis
- Content taxonomy management
- Content publishing and workflow management

## License

This project is licensed under the [MIT License](LICENSE).