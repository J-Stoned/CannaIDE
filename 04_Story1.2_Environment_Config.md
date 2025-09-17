# Story 1.2: Development Environment Configuration
**Detailed Technical Specifications**

## Story Description
As a cannabis facility developer, I need automated development environment setup so that I can quickly initialize projects with proper Python environments, dependencies, and cannabis-specific configurations.

## Technical Requirements

### Virtual Environment Management
```python
class EnvironmentManager:
    def __init__(self):
        self.venv_handler = VirtualEnvHandler()
        self.dependency_manager = DependencyManager()
        self.cannabis_configs = CannabisProjectConfig()
    
    def create_cannabis_project_env(self, project_name):
        # Automated venv creation with cannabis facility dependencies
        pass
```

### Cannabis Facility Project Templates
- **Cultivation Monitoring System** - Environmental sensors, irrigation, lighting
- **Inventory Management System** - Seed-to-sale tracking, compliance integration
- **Security & Access Control** - Surveillance, door access, alarm systems
- **Quality Control System** - Testing protocols, batch tracking, compliance
- **General Cannabis Facility** - Base template with all common dependencies

### Environment Configuration
```yaml
# cannabis_project_config.yaml
project_type: "cultivation_monitoring"
python_version: "3.9+"
core_dependencies:
  - fastapi
  - sqlalchemy
  - redis
  - celery
cannabis_specific:
  - metrc-api-client
  - cannabis-compliance-tools
  - environmental-sensors-sdk
development_tools:
  - pytest
  - black
  - flake8
  - mypy
ai_integration:
  - claude-sdk
  - openai
```
### Automated Setup Process
1. Project type selection dialog
2. Python version validation and setup
3. Virtual environment creation
4. Dependency installation with progress tracking
5. Cannabis facility configuration templates
6. Git repository initialization
7. Initial project structure creation

### Cannabis-Specific Configurations
- Massachusetts regulatory compliance settings
- Common cannabis facility database schemas
- Environmental monitoring sensor configurations
- Seed-to-sale tracking system templates
- Security system integration templates

### Cannabis Facility Project Structure
```
cannabis_facility_project/
├── src/
│   ├── compliance/          # Regulatory tracking
│   ├── environmental/       # Sensor monitoring
│   ├── inventory/          # Seed-to-sale tracking
│   ├── security/           # Access control
│   └── core/               # Shared utilities
├── config/
│   ├── massachusetts_compliance.yaml
│   ├── environmental_sensors.yaml
│   └── database_schemas.sql
├── tests/
├── docs/
└── requirements/
    ├── base.txt
    ├── development.txt
    └── cannabis_specific.txt
```

## Acceptance Criteria
- [ ] User can select cannabis facility project type from template gallery
- [ ] IDE automatically creates virtual environment with correct Python version
- [ ] Cannabis-specific dependencies install without conflicts
- [ ] Project structure generates with appropriate cannabis facility modules
- [ ] Environment activation/deactivation works seamlessly within IDE
- [ ] Configuration files generate with Massachusetts compliance defaults
- [ ] Git repository initializes with cannabis-appropriate .gitignore
## Technical Specifications
- Support Python 3.9, 3.10, 3.11, 3.12
- Dependency resolution completes within 3 minutes
- Template generation under 30 seconds
- Automatic detection of existing Python installations
- Environment isolation verification

## Development Tasks
1. Create project template system with cannabis facility types
2. Implement virtual environment automation (venv/conda support)
3. Build dependency manager with cannabis-specific package handling
4. Create Massachusetts compliance configuration templates
5. Implement project structure generator
6. Add environment activation indicators in IDE
7. Create dependency conflict resolution system
8. Build project migration tools for existing cannabis projects

## Dependencies
- Virtual environment management (venv, virtualenv, conda)
- Package installation tracking (pip, poetry, pipenv)
- Cannabis facility domain packages
- Massachusetts regulatory API libraries
- Git integration libraries

## Testing Requirements
- Test environment creation across Python versions
- Verify cannabis dependency installation
- Test project template generation
- Validate compliance configuration accuracy
- Performance testing for large dependency sets

## Definition of Done
- Cannabis facility project templates available
- Automated environment setup works reliably
- Dependencies install correctly for all project types
- Massachusetts compliance configurations generate properly
- Environment management integrates seamlessly with IDE

**Estimated Effort**: 2-3 weeks
