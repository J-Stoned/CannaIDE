# Story 2.1: AI Recommendation Engine Development
**Detailed Technical Specifications**

## Story Description
As a cannabis facility developer, I need an intelligent AI recommendation engine so that CannaIDE automatically selects the best AI model (Claude Code or OpenAI) for each specific cannabis development task, equipment integration, or regulatory requirement.

## Technical Requirements

### Cannabis-Specific AI Task Classification
```python
class CannabisAIRecommendationEngine:
    def __init__(self):
        self.task_classifier = CannabisTaskClassifier()
        self.equipment_analyzer = EquipmentIntegrationAnalyzer()
        self.compliance_checker = MAComplianceAnalyzer()
        self.complexity_assessor = CodeComplexityAssessor()
    
    def recommend_ai_model(self, task_description, context):
        # Analyze task and recommend Claude Code vs OpenAI
        pass
```

### 4-AI Cannabis Development Task Categories

#### Claude Code SDK Preferred Tasks:
- **Complex Cannabis Logic**: Advanced cultivation algorithms, VPD calculations, yield optimization
- **MA Regulatory Compliance**: Cannabis regulations interpretation, audit trail design
- **Cultivation Decision Trees**: Multi-factor environmental decision systems
- **Equipment Integration Architecture**: Complex multi-system coordination

#### OpenAI SDK Preferred Tasks:
- **Code Generation**: Standard API endpoints, database models, CRUD operations
- **Cannabis Equipment Configurations**: Trolmaster settings, equipment parameter files
- **Template Generation**: Cannabis facility monitoring dashboards
- **Rapid Implementation**: Quick cannabis facility mockups and testing code

#### Gemini 2.5 API Preferred Tasks:
- **Advanced Data Analytics**: Aroya sensor data analysis, environmental pattern recognition
- **Visual Plant Analysis**: Image-based plant health assessment, deficiency detection
- **Predictive Modeling**: Yield prediction, harvest optimization, equipment failure prediction  
- **Multi-Modal Analysis**: Complex sensor data correlation, facility optimization algorithms

#### Perplexity API Preferred Tasks:
- **Real-Time Research**: Live MA cannabis regulation updates, equipment specifications
- **Market Intelligence**: Cannabis pricing trends, optimal harvest timing research
- **Troubleshooting Support**: Equipment issue resolution, firmware updates
- **Compliance Monitoring**: Real-time regulatory changes affecting cannabis operations
### ACMJ Facility-Specific Contexts
```python
class ACMJFacilityContext:
    def __init__(self):
        self.equipment_specs = {
            "lighting": "TSRGrow LED systems",
            "environmental": "Aroya complete monitoring",
            "co2_control": "Trolmaster automation",
            "irrigation": "Bluelab reservoir monitoring",
            "facility_size": "12,877 sq ft",
            "rooms": ["Flower A", "Flower B", "Veg", "Mother"]
        }
        self.compliance_requirements = "Massachusetts Cannabis Control Commission"
        self.cultivation_focus = ["clone", "vegetative", "flowering", "drying", "curing"]
```

### Enhanced 4-AI Recommendation Algorithm
```python
def analyze_cannabis_task(self, prompt, file_context, data_type=None):
    # Visual/Image Analysis
    if self.contains_visual_keywords(prompt, ["image", "photo", "plant health", "visual"]):
        return "gemini2.5"  # Advanced visual analysis
    
    # Real-time Research Needs
    if self.contains_research_keywords(prompt, ["latest", "current", "regulations", "market"]):
        return "perplexity"  # Real-time information
    
    # Advanced Data Analytics
    if self.contains_analytics_keywords(prompt, ["analyze", "predict", "pattern", "correlation"]):
        return "gemini2.5"  # Advanced analytics capabilities
    
    # Equipment Integration Analysis
    if self.contains_equipment_keywords(prompt, ["TSRGrow", "Aroya", "Trolmaster"]):
        if self.is_complex_integration(prompt):
            return "claude_code"  # Complex equipment logic
        else:
            return "openai"  # Simple configuration
    
    # Cannabis Compliance Analysis
    if self.contains_compliance_keywords(prompt, ["MA", "Massachusetts", "CCC", "regulatory"]):
        if self.requires_current_info(prompt):
            return "perplexity"  # Real-time regulation updates
        else:
            return "claude_code"  # Regulatory expertise
    
    # Cultivation Logic Analysis  
    if self.contains_cultivation_keywords(prompt, ["VPD", "yield", "cultivation", "growth"]):
        return "claude_code"  # Cannabis domain expertise
    
    # Default to OpenAI for standard coding tasks
    return "openai"
```

### Cannabis Equipment Intelligence
- **TSRGrow Integration**: Claude Code for spectrum optimization, OpenAI for basic control
- **Aroya System**: Claude Code for plant analytics, OpenAI for data parsing
- **Trolmaster Control**: Claude Code for automation logic, OpenAI for configuration
- **MA Compliance**: Claude Code for regulatory interpretation, OpenAI for form generation

### Real-Time Learning System
```python
class AIRecommendationLearning:
    def __init__(self):
        self.success_tracker = TaskSuccessTracker()
        self.user_feedback = UserFeedbackCollector()
        self.performance_metrics = AIPerformanceMetrics()
    
    def learn_from_cannabis_tasks(self, task_type, ai_used, success_rate):
        # Continuously improve recommendations based on cannabis facility development results
        pass
```
## Acceptance Criteria
- [ ] AI recommendation engine correctly identifies cannabis equipment integration tasks (95% accuracy)
- [ ] Claude Code SDK recommended for complex cultivation logic and MA compliance
- [ ] OpenAI SDK recommended for boilerplate code and simple configurations
- [ ] ACMJ facility context (TSRGrow, Aroya, Trolmaster) influences recommendations
- [ ] Real-time learning improves recommendations based on user feedback
- [ ] Recommendation explanation provided to user for transparency
- [ ] Cannabis domain keywords properly classified and routed
- [ ] Performance metrics track recommendation success rates

## Technical Specifications
- Recommendation decision completes within 200ms
- 95%+ accuracy for cannabis facility task classification
- Support for 50+ cannabis development task types
- Real-time learning from user interactions
- Integration with both Claude Code and OpenAI SDKs
- ACMJ facility specifications drive recommendation logic

## Development Tasks
1. Build cannabis task classification system with equipment keywords
2. Implement ACMJ facility context integration
3. Create AI model recommendation algorithm
4. Build real-time learning system for recommendation improvement
5. Implement user feedback collection for cannabis tasks
6. Create cannabis equipment integration intelligence
7. Build MA regulatory compliance task detection
8. Implement recommendation explanation system
9. Create performance metrics tracking
10. Build cannabis cultivation logic classification

## 4-AI Cannabis-Specific Test Cases
- **Complex Cultivation Logic**: "Calculate optimal VPD for flowering stage" → **Claude Code**
- **Equipment Configuration**: "Generate Trolmaster CO2 settings file" → **OpenAI**  
- **Plant Health Analysis**: "Analyze plant images for nutrient deficiencies" → **Gemini 2.5**
- **Current Regulation Research**: "What are the latest MA cannabis testing requirements?" → **Perplexity**
- **Advanced Analytics**: "Predict yield based on Aroya environmental data" → **Gemini 2.5**
- **Compliance Architecture**: "Build audit trail for cannabis batch tracking" → **Claude Code**
- **Market Research**: "Current Massachusetts cannabis wholesale prices" → **Perplexity**
- **Data Processing**: "Parse Aroya sensor readings into JSON" → **OpenAI**

## Dependencies
- Claude Code SDK integration (from Story 1.3)
- OpenAI SDK integration (from Story 1.3)
- Cannabis domain knowledge base
- ACMJ facility specifications database
- Performance monitoring framework

## Testing Requirements
- Unit tests for task classification accuracy
- Integration tests with both AI SDKs
- Cannabis equipment task validation tests
- MA compliance task detection tests
- Performance tests for recommendation speed
- User feedback learning validation tests

## Definition of Done
- AI recommendation engine accurately routes cannabis development tasks
- ACMJ facility context influences all recommendations
- Real-time learning improves system over time
- Cannabis domain expertise properly leveraged
- Performance metrics demonstrate recommendation success
- User transparency through recommendation explanations

**Estimated Effort**: 1-2 weeks

**Ready to proceed with Story 2.2: Simultaneous SDK Operation Framework?**
