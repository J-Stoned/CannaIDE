# Story 2.3: Intelligent Task Routing System
**Detailed Technical Specifications**

## Story Description
As a cannabis facility developer, I need intelligent routing of development tasks so that CannaIDE automatically routes complex cannabis cultivation logic to Claude Code, equipment configuration tasks to OpenAI, and compliance requirements to the appropriate AI based on task complexity.

## Technical Requirements

### Cannabis Task Routing Engine
```python
class CannabisTaskRouter:
    def __init__(self):
        self.cultivation_classifier = CultivationTaskClassifier()
        self.equipment_analyzer = EquipmentTaskAnalyzer()
        self.compliance_detector = MAComplianceDetector()
        self.complexity_scorer = TaskComplexityScorer()
        self.acmj_context = ACMJFacilityContext()
    
    def route_cannabis_task(self, task_description, project_context):
        # Intelligent routing based on cannabis domain expertise
        return self.determine_optimal_ai(task_description, project_context)
```

### Equipment-Specific Routing Rules
#### TSRGrow LED Tasks:
- **Complex**: Spectrum optimization algorithms, plant response modeling → **Claude Code**
- **Simple**: LED schedule configuration, basic control commands → **OpenAI**

#### Aroya System Tasks:
- **Complex**: Plant health analytics, substrate optimization algorithms → **Claude Code**  
- **Simple**: Sensor data parsing, basic alerts, dashboard widgets → **OpenAI**

#### Trolmaster Tasks:
- **Complex**: Multi-zone automation logic, environmental decision trees → **Claude Code**
- **Simple**: CO2 schedule setup, basic configuration files → **OpenAI**

#### MA Compliance Tasks:
- **Complex**: Regulatory interpretation, audit trail design, compliance algorithms → **Claude Code**
- **Simple**: Form generation, basic reporting templates, data entry → **OpenAI**

### Cannabis Cultivation Logic Routing
```python
class CultivationTaskClassifier:
    def classify_cultivation_task(self, task):
        complexity_indicators = [
            "VPD calculation", "yield optimization", "harvest prediction",
            "environmental interaction", "plant stress analysis",
            "growth stage transitions", "nutrient scheduling"
        ]
        
        if any(indicator in task.lower() for indicator in complexity_indicators):
            return {"ai": "claude_code", "reason": "Cannabis cultivation expertise required"}
        
        return {"ai": "openai", "reason": "Standard implementation task"}
```

### ACMJ Facility Context Routing
- **Room-Specific Logic**: Multi-room coordination, environmental balance → Claude Code
- **Equipment Integration**: TSRGrow + Aroya + Trolmaster coordination → Claude Code
- **Data Processing**: Sensor readings, basic calculations → OpenAI
- **UI Components**: Dashboards, monitoring widgets → OpenAI
### Dynamic Routing Decisions
```python
def route_dynamic_cannabis_task(self, task, context):
    # Real-time routing based on current development context
    if context.get("equipment") == "multiple":
        return "claude_code"  # Complex multi-equipment integration
    
    if context.get("compliance_required"):
        return "claude_code"  # MA regulatory expertise needed
    
    if context.get("cultivation_stage") in ["flowering", "harvest"]:
        return "claude_code"  # Critical growth phase logic
    
    return "openai"  # Standard development task
```

## Acceptance Criteria
- [ ] Cannabis cultivation tasks correctly routed to Claude Code (95% accuracy)
- [ ] Equipment configuration tasks appropriately distributed between AIs
- [ ] MA compliance requirements always routed to Claude Code
- [ ] ACMJ facility context influences routing decisions
- [ ] Multi-equipment integration tasks routed to Claude Code
- [ ] Simple configuration and UI tasks routed to OpenAI
- [ ] Task complexity scoring accurate for cannabis domain
- [ ] Routing explanations provided to developer

## Technical Specifications
- Routing decision completes within 100ms
- 95%+ accuracy for cannabis task classification
- Support for 100+ cannabis development task patterns
- Real-time context-aware routing
- Integration with AI Recommendation Engine
- ACMJ facility-specific routing rules

## Development Tasks
1. Build cannabis task classification system
2. Implement equipment-specific routing rules
3. Create cultivation logic complexity analysis
4. Build MA compliance task detection
5. Implement ACMJ facility context integration
6. Create dynamic routing decision engine
7. Build task complexity scoring system
8. Implement routing explanation system
9. Create cannabis domain pattern recognition
10. Build routing performance optimization

## Cannabis Routing Examples
- **"Create VPD optimization for flowering stage"** → Claude Code (cultivation expertise)
- **"Parse Aroya sensor JSON data"** → OpenAI (data processing)
- **"Design MA compliance audit trail"** → Claude Code (regulatory expertise)
- **"Generate Trolmaster CO2 schedule"** → OpenAI (configuration file)
- **"Build multi-room environmental coordination"** → Claude Code (complex logic)

## Dependencies
- AI Recommendation Engine (Story 2.1)
- Cannabis domain knowledge base
- ACMJ facility specifications
- Equipment integration protocols
- MA compliance requirements database

## Testing Requirements
- Task routing accuracy tests for cannabis domain
- Equipment-specific routing validation
- Cultivation logic classification tests
- MA compliance detection tests
- ACMJ facility context routing tests
- Performance benchmarking for routing speed

## Definition of Done
- Cannabis tasks intelligently routed to optimal AI system
- Equipment integration routing working correctly
- MA compliance tasks properly identified and routed
- ACMJ facility context influences all routing decisions
- Routing accuracy meets performance specifications
- Clear explanations provided for routing decisions

**Estimated Effort**: 1-2 weeks
