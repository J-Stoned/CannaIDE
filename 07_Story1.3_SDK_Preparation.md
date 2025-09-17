# Story 1.3: Core Dependencies & SDK Preparation
**Detailed Technical Specifications**

## Story Description
As a cannabis facility developer, I need both Claude Code SDK and OpenAI SDK properly installed and configured so that I can begin implementing dual AI assistance within the IDE.

## Technical Requirements

### Dual SDK Architecture
```python
class DualAIManager:
    def __init__(self):
        self.claude_client = ClaudeCodeClient()
        self.openai_client = OpenAIClient()
        self.credential_manager = SecureCredentialManager()
        self.connection_monitor = ConnectionMonitor()
    
    def initialize_sdks(self):
        # Initialize both SDKs with proper error handling
        pass
```

### Claude Code SDK Integration
- Install official Claude Code SDK from Anthropic
- Configure API authentication with secure key storage
- Set up Claude-specific configurations for cannabis development
- Implement Claude Code client initialization and connection testing
- Configure rate limiting and usage tracking

### OpenAI SDK Integration
- Install OpenAI Python SDK for Codex access
- Configure OpenAI API authentication with secure credential management
- Set up model selection (GPT-4, Codex, etc.) based on task requirements
- Implement OpenAI client initialization and connection testing
- Configure usage monitoring and cost tracking

### Secure Credential Management
```python
class SecureCredentialManager:
    def __init__(self):
        self.keyring_storage = KeyringStorage()
        self.env_config = EnvironmentConfig()
    
    def store_api_keys(self, claude_key, openai_key):
        # Secure storage using OS keyring services
        pass
    
    def retrieve_credentials(self):
        # Secure retrieval with fallback options
        pass
```
### Connection Testing & Validation
- Automated SDK connection verification on IDE startup
- Health check endpoints for both AI services
- Connection retry logic with exponential backoff
- User-friendly error messages for API issues
- Fallback strategies when one SDK is unavailable

### Cannabis-Specific AI Configurations
```yaml
# ai_config.yaml
claude_config:
  model: "claude-3-sonnet"
  cannabis_context: true
  massachusetts_compliance: true
  facility_types: ["cultivation", "processing", "dispensary"]
  
openai_config:
  model: "gpt-4"
  codex_enabled: true
  cannabis_domain: true
  code_generation_focus: true
```

## Acceptance Criteria
- [ ] Claude Code SDK installs and authenticates successfully
- [ ] OpenAI SDK installs and authenticates successfully
- [ ] API keys stored securely using OS keyring services
- [ ] Both SDKs can make successful test calls
- [ ] Connection status indicators display in IDE
- [ ] Rate limiting configured for both APIs
- [ ] Error handling works for API failures
- [ ] Cannabis domain context configured for both SDKs

## Technical Specifications
- Support for Claude-3-Sonnet and GPT-4 models
- API response time under 3 seconds for simple requests
- Secure credential storage using Windows Credential Manager
- Automatic retry logic with 3 attempts maximum
- Usage tracking for cost monitoring
## Development Tasks
1. Install Claude Code SDK with proper dependency management
2. Install OpenAI SDK with version compatibility checking
3. Implement secure credential storage system
4. Create API authentication modules for both services
5. Build connection testing and health monitoring
6. Configure cannabis domain context for both AIs
7. Implement rate limiting and usage tracking
8. Create user interface for API key management
9. Add connection status indicators to IDE
10. Build error handling and fallback systems

## Dependencies
- Claude Code SDK (official from Anthropic)
- OpenAI Python SDK
- Keyring library for secure credential storage
- Requests library for HTTP handling
- Async libraries for concurrent API calls
- Cannabis domain configuration files

## Testing Requirements
- Unit tests for each SDK integration
- Integration tests for dual SDK operations
- Security tests for credential management
- Performance tests for API response times
- Error handling tests for network failures
- Cannabis domain context validation tests

## Definition of Done
- Both AI SDKs installed and properly configured
- Secure API key management working
- Connection testing passes for both services
- Cannabis domain context configured
- Rate limiting and usage tracking operational
- Error handling provides clear user feedback
- All acceptance criteria verified through testing

**Estimated Effort**: 1-2 weeks
