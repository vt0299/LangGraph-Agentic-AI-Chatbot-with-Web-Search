# 🤖 LangGraph Agentic AI Chatbot with Web Search

A sophisticated chatbot application built with LangGraph that provides two distinct modes of operation: a basic conversational chatbot and an advanced chatbot with web search capabilities. The application features a modern Streamlit-based user interface and leverages Groq's high-performance language models.

## 🌟 Features

### Core Capabilities
- **Dual Mode Operation**: Choose between basic chatbot or web-enabled chatbot
- **LangGraph Integration**: Built on LangGraph's stateful graph architecture for robust conversation flow
- **Web Search Integration**: Real-time web search capabilities using Tavily Search API
- **Multiple LLM Support**: Currently supports Groq models with extensible architecture
- **Interactive UI**: Clean and intuitive Streamlit-based interface
- **State Management**: Persistent conversation state across interactions

### Supported Models
- **Groq Models**:
  - llama3-8b-8192
  - llama3-70b-8192
  - gemma2-9b-it

## 🏗️ Architecture

The application follows a modular architecture with clear separation of concerns:

```
src/langgraphagenticai/
├── LLMS/                    # Language model implementations
│   └── groqllm.py          # Groq LLM configuration
├── graph/                   # Graph building and management
│   └── graph_builder.py    # StateGraph construction logic
├── nodes/                   # Graph node implementations
│   ├── basic_chatbot_node.py      # Basic conversation node
│   └── chatbot_with_Tool_node.py  # Tool-enhanced chatbot node
├── state/                   # State management
│   └── state.py            # Graph state definition
├── tools/                   # External tool integrations
│   └── search_tool.py      # Tavily web search tool
├── ui/                      # User interface components
│   ├── streamlitui/        # Streamlit UI implementation
│   │   ├── loadui.py       # UI loading and configuration
│   │   └── display_result.py # Result display logic
│   ├── uiconfigfile.py     # UI configuration parser
│   └── uiconfigfile.ini    # UI configuration settings
└── main.py                  # Application entry point
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- Groq API key (get one at [Groq Console](https://console.groq.com/keys))
- Tavily API key for web search (get one at [Tavily](https://app.tavily.com/home))

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd Chatbot_with_Web
   ```

2. **Create and activate virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

### Configuration

1. **API Keys**: You'll need to provide API keys through the Streamlit interface:
   - **Groq API Key**: Required for all functionality
   - **Tavily API Key**: Required only for "Chatbot With Web" mode

2. **UI Configuration**: Modify `src/langgraphagenticai/ui/uiconfigfile.ini` to customize:
   - Page title
   - Available LLM options
   - Use case options
   - Model options

## 🎯 Usage

### Running the Application

```bash
python app.py
```

This will launch the Streamlit application in your default web browser.

### Using the Interface

1. **Select LLM Provider**: Choose "Groq" from the dropdown
2. **Choose Model**: Select from available Groq models
3. **Enter API Key**: Provide your Groq API key
4. **Select Use Case**:
   - **Basic Chatbot**: Simple conversational AI
   - **Chatbot With Web**: AI with real-time web search capabilities
5. **For Web Search**: Enter your Tavily API key when using "Chatbot With Web" mode
6. **Start Chatting**: Type your message in the chat input field

### Use Cases

#### Basic Chatbot
- Simple question-answering
- General conversation
- Creative writing assistance
- Code help and explanations

#### Chatbot With Web Search
- Real-time information queries
- Current events and news
- Research assistance
- Fact-checking and verification
- Market data and trends

## 🔧 Technical Details

### Graph Architecture

The application uses LangGraph's StateGraph to manage conversation flow:

- **State Management**: Maintains conversation history using typed dictionaries
- **Node Processing**: Modular nodes handle different aspects of conversation
- **Tool Integration**: Seamless integration of external tools like web search
- **Conditional Routing**: Smart routing between chatbot and tool nodes

### Key Components

#### State Definition
```python
class State(TypedDict):
    messages: Annotated[List, add_messages]
```

#### Graph Builder
- Constructs different graph topologies based on use case
- Manages node connections and edge definitions
- Handles tool integration and conditional routing

#### Node Types
- **BasicChatbotNode**: Handles simple LLM interactions
- **ChatbotWithToolNode**: Manages tool-enhanced conversations
- **ToolNode**: Executes external tool calls (web search)

## 📦 Dependencies

### Core Dependencies
- **langchain**: LangChain framework for LLM applications
- **langgraph**: Graph-based workflow orchestration
- **langchain_community**: Community tools and integrations
- **langchain_core**: Core LangChain functionality
- **langchain_groq**: Groq LLM integration
- **streamlit**: Web application framework
- **tavily-python**: Web search API integration
- **faiss-cpu**: Vector similarity search (for future enhancements)

## 🛠️ Development

### Project Structure

The codebase follows Python best practices with:
- Clear module separation
- Type hints and documentation
- Error handling and validation
- Configurable components

### Extending the Application

#### Adding New LLM Providers
1. Create a new class in `src/langgraphagenticai/LLMS/`
2. Implement the `get_llm_model()` method
3. Update UI configuration to include new provider

#### Adding New Tools
1. Define tool functions in `src/langgraphagenticai/tools/`
2. Update `get_tools()` function to include new tools
3. Modify graph builder to handle new tool routing

#### Customizing UI
1. Modify `uiconfigfile.ini` for basic configuration changes
2. Update Streamlit components in `ui/streamlitui/` for advanced customization

## 🔍 Troubleshooting

### Common Issues

1. **API Key Errors**:
   - Ensure API keys are correctly entered
   - Check API key validity and quotas
   - Verify network connectivity

2. **Import Errors**:
   - Ensure all dependencies are installed
   - Check Python version compatibility
   - Verify virtual environment activation

3. **Graph Setup Failures**:
   - Check selected use case configuration
   - Verify tool availability for web search mode
   - Review error messages in Streamlit interface

### Debug Mode

The application includes comprehensive error handling and logging. Check the console output for detailed error messages and stack traces.

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch
3. Make your changes with proper documentation
4. Add tests if applicable
5. Submit a pull request

## 🙏 Acknowledgments

- **LangChain Team**: For the excellent LangChain framework
- **LangGraph**: For the powerful graph-based orchestration
- **Groq**: For high-performance language model inference
- **Tavily**: For reliable web search API
- **Streamlit**: For the intuitive web application framework

## 📞 Support

For questions, issues, or contributions, please:
1. Check existing issues in the repository
2. Create a new issue with detailed description
3. Provide relevant error messages and system information

---

**Built with ❤️ using LangGraph, Streamlit, and modern AI technologies**

## Output

![Alt text](images/1.png)
![Alt text](images/2.png)
![Alt text](images/3.png)
