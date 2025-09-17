# Technical Assumptions & Requirements
**CanaIDE Development Specifications**

## Core Technical Assumptions

### Simultaneous SDK Integration
- **Dual AI SDK Architecture**: Both Claude Code SDK and OpenAI SDK operating concurrently within the same codebase
- **Task Routing Logic**: Intelligent switching between Claude Code and Codex based on development context and task type
- **Shared Context Management**: Both SDKs accessing the same project context and cannabis domain knowledge
- **Conflict Resolution**: Error handling and fallback strategies when both SDKs are available for the same task

### AI Recommendation Engine
- **Meta-AI System**: AI assistant that analyzes development tasks and recommends optimal SDK usage
- **Smart Routing Layer**: Creates intelligent task distribution above the dual SDK integration
- **Context Analysis**: Evaluates code complexity, task type, and development phase to suggest best AI model
- **Learning Capability**: Improves recommendations based on development patterns and outcomes

### Integration Architecture
- **API Management Layer**: Single interface managing both Anthropic and OpenAI API calls
- **Context Sharing**: Cannabis facility knowledge and Massachusetts regulatory data available to both AI systems
- **Response Coordination**: Ability to combine outputs from both SDKs for complex development tasks
- **Resource Management**: Efficient API usage across both services to optimize development workflow

### Cannabis Domain Specialization
- **Massachusetts Regulatory Focus**: Compliance templates and monitoring for MA cannabis regulations
- **Facility Type Support**: Cultivation, processing, dispensary, and integrated facility templates
- **Industry Standards**: Seed-to-sale tracking, environmental monitoring, security integration
- **Compliance Automation**: Automated regulatory checking and reporting capabilities
### BMad Framework Integration
- **Hard-coded Framework**: Complete BMad-Method framework embedded within IDE functionality
- **Cannabis Workflow Adaptation**: BMad methodology customized for cannabis facility development
- **Project Orchestration**: BMad framework guides development workflow and project management
- **AI Integration**: BMad framework works with AI recommendation engine for optimal development guidance

### MCP Server Ecosystem
- **Configurable Servers**: Multiple MCP servers for different cannabis facility development contexts
- **Toggle Functionality**: Ability to enable/disable specific MCP servers based on development needs
- **Massachusetts Specific**: Servers configured for MA cannabis regulatory environment
- **Domain Expertise**: Environmental monitoring, inventory tracking, compliance, security

### Repository & Development Structure
- **GitHub Integration**: Clone and integrate both official SDKs into personal IDE project
- **Dependency Management**: Handle version compatibility between Claude Code SDK and OpenAI SDK  
- **Local Development**: All SDK integration testable locally within Claude Code development environment
- **Cross-platform Support**: Windows, macOS, Linux compatibility for IDE deployment

### Performance & Resource Requirements
- **API Rate Management**: Efficient usage of both Anthropic and OpenAI API limits
- **Memory Optimization**: IDE performance with multiple AI systems active
- **Response Coordination**: Fast switching between AI models without user experience delays
- **Caching Strategy**: Minimize redundant API calls through intelligent caching

## Development Environment
- **Primary Platform**: Windows with PowerShell support
- **Python Version**: 3.9+ for maximum compatibility
- **IDE Framework**: Electron + React/TypeScript or PyQt6/PySide6
- **Cannabis APIs**: Integration with Massachusetts regulatory APIs and industry tools
