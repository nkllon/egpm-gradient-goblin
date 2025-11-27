# Design Document: GradientGoblin Agent

## Overview

The GradientGoblin agent is an LLM-based analysis and coaching system that helps users understand and manage the tension between biological energy dissipation preferences and culturally-imposed demands. It operates within the Energy Gradient Paradox Model (EGPM) framework, providing structured analysis of user narratives through the lens of energy gradients, identifying harmful patterns ("goblins"), and suggesting practical interventions.

**Core Insight**: Life exists to smooth energy gradients sustainably (biological preference), but modern culture continuously steepens artificial gradients (deadlines, scarcity, urgency), creating chronic mismatch and stress.

**Design Philosophy**:
- Conceptual clarity over medical diagnosis
- User-controlled, reversible interventions
- Formal ontology grounding for interoperability
- Supportive coaching within appropriate boundaries

## Architecture

### High-Level Architecture

The GradientGoblin agent follows a pipeline architecture:

```
User Narrative → Parsing & Extraction → EGPM Mapping → Pattern Detection → Intervention Generation → Structured Output
```

**Rationale**: A pipeline architecture allows clear separation of concerns and makes each stage testable independently. The linear flow matches the natural progression from raw input to actionable insights.

### Component Layers

1. **Input Layer**: Accepts free-form narratives and optional structured hints
2. **Analysis Layer**: Maps narratives to EGPM concepts and computes mismatch
3. **Pattern Recognition Layer**: Identifies goblin patterns in the narrative
4. **Intervention Layer**: Generates contextual, practical suggestions
5. **Output Layer**: Formats results in a structured, human-readable format
6. **Integration Layer**: Handles ontology loading, SHACL validation, and multi-agent hooks

## Components and Interfaces

### 1. Narrative Parser

**Responsibility**: Extract gradient-relevant information from free-form text

**Interface**:
```typescript
interface NarrativeParser {
  parse(narrative: string, hints?: StructuredHints): ParsedNarrative
}

interface StructuredHints {
  sustainableWorkload?: number  // 0-10
  perceivedPressure?: number    // 0-10
  timeHorizon?: 'today' | 'week' | 'long-term'
}

interface ParsedNarrative {
  rawText: string
  extractedConcepts: GradientConcept[]
  temporalMarkers: string[]
  emotionalIndicators: string[]
  constraintStatements: string[]
  distressSignals: DistressLevel
}
```

**Key Behaviors**:
- Extract mentions of time pressure, deadlines, workload, energy states
- Identify emotional language (exhausted, rushed, overwhelmed, etc.)
- Detect hard constraints vs flexible preferences
- Flag severe distress indicators for safety boundaries

**Design Decision**: Use LLM-based extraction rather than rigid NLP patterns to handle the variability and nuance of human narratives. The LLM can understand context and implicit meanings that rule-based systems would miss.

### 2. EGPM Mapper

**Responsibility**: Map parsed narrative onto EGPM ontology concepts

**Interface**:
```typescript
interface EGPMMapper {
  mapToEGPM(parsed: ParsedNarrative): EGPMModel
}

interface EGPMModel {
  lifeSystem: LifeSystem
  culturalSystems: CulturalSystem[]
  naturalGradients: NaturalGradient[]
  artificialGradients: ArtificialGradient[]
  mismatch: GradientMismatch
  stressState: StressState
}

interface LifeSystem {
  id: string
  preferredDissipationRate: number  // C_bio estimate
  currentDissipationRate: number    // actual pace
}

interface CulturalSystem {
  id: string
  name: string  // e.g., "workplace", "social media", "family expectations"
  culturalPressureFactor: number  // C_cult contribution
  createdGradients: string[]  // references to ArtificialGradient IDs
}

interface ArtificialGradient {
  id: string
  type: 'temporal' | 'economic' | 'social' | 'informational' | 'quality'
  intensity: number  // 0-10
  source: string  // which CulturalSystem created it
  description: string
}

interface GradientMismatch {
  level: 'low' | 'moderate' | 'high'
  cBio: number
  cCult: number
  gArt: number  // aggregate artificial gradient intensity
  explanation: string
}
```

**Key Behaviors**:
- Estimate C_bio from sustainable workload hints or narrative cues about preferred pace
- Estimate C_cult from perceived pressure, commitments, and deadline density
- Calculate G_art by summing intensity of identified artificial gradients
- Compute mismatch level: |C_cult - C_bio| weighted by G_art

**Design Decision**: Use qualitative categories (low/moderate/high) rather than precise numbers because the underlying estimates are inherently fuzzy. This avoids false precision while still providing actionable guidance.

### 3. Goblin Detector

**Responsibility**: Identify recurring harmful patterns in the narrative

**Interface**:
```typescript
interface GoblinDetector {
  detectGoblins(model: EGPMModel, narrative: ParsedNarrative): DetectedGoblin[]
}

interface DetectedGoblin {
  type: GoblinType
  confidence: number  // 0-1
  evidence: string[]  // quotes or paraphrases from narrative
  contribution: number  // estimated contribution to mismatch (0-10)
  manifestation: string  // how it shows up in this specific narrative
}

type GoblinType = 
  | 'UrgencyGoblin'
  | 'ScarcityGoblin'
  | 'ComparisonGoblin'
  | 'PerfectionismGoblin'
  | 'NoiseGoblin'
```

**Goblin Signatures** (from memes-energy-goblins.md):

- **UrgencyGoblin**: Everything feels like an emergency; steepens temporal gradients
  - Tell: "I have to get all of this done today" when not actually true
  
- **ScarcityGoblin**: Never enough time/money/attention; permanent "not yet safe" mode
  - Tell: "If I slow down, everything will fall apart"
  
- **ComparisonGoblin**: Self-worth dictated by others' output; steepens social gradients
  - Tell: Scrolling feeds and feeling instant pressure to do more
  
- **PerfectionismGoblin**: Minor details become showstoppers; steepens quality gradients
  - Tell: "I can't ship this yet, it's not quite right" (repeated)
  
- **NoiseGoblin**: Constant intake; steepens cognitive/informational gradients
  - Tell: Switching tasks every few minutes, difficulty staying with one thought

**Key Behaviors**:
- Pattern match narrative against goblin signatures
- Allow multiple goblins to be present simultaneously
- Rank goblins by contribution to overall mismatch
- Provide specific evidence from the narrative for each detected goblin

**Design Decision**: Use a library of known patterns rather than attempting to discover novel patterns. This provides consistency and allows users to build familiarity with the goblin vocabulary. Unknown patterns can still be described in EGPM terms without forcing them into a category.

### 4. Intervention Generator

**Responsibility**: Suggest practical, user-controlled actions to reduce mismatch

**Interface**:
```typescript
interface InterventionGenerator {
  generateInterventions(
    model: EGPMModel,
    goblins: DetectedGoblin[],
    constraints: string[]
  ): Intervention[]
}

interface Intervention {
  title: string
  description: string
  targetGoblin?: GoblinType
  targetGradient?: string  // ID of ArtificialGradient
  expectedEffect: string  // e.g., "reduces C_cult by ~20%"
  properties: InterventionProperties
}

interface InterventionProperties {
  userControlled: boolean  // must be true
  reversible: boolean      // must be true
  lowRisk: boolean         // must be true
  respectsConstraints: boolean  // must be true
}
```

**Key Behaviors**:
- Generate 2-4 concrete suggestions per analysis
- Tailor interventions to specific goblins and gradients identified
- Respect user-stated constraints (non-negotiable deadlines, etc.)
- Explain which gradient/goblin each intervention addresses
- Ensure all interventions meet safety properties

**Intervention Strategies** (from memes-energy-goblins.md):
- UrgencyGoblin → Explicitly mark true deadlines, defer low-importance tasks, create non-urgent zones
- ScarcityGoblin → Identify actual vs story constraints, define sufficiency conditions, protect slack time
- ComparisonGoblin → Replace comparison with curiosity, use self-referenced baselines
- PerfectionismGoblin → Define "good enough for this stage", time-box polishing
- NoiseGoblin → Input fasts, one primary gradient per time block, use low-gradient spaces

**Design Decision**: All interventions must be user-controlled and reversible to maintain agency and safety. The agent suggests but never prescribes. This respects the user's autonomy and acknowledges that only they can determine what's truly feasible in their context.

### 5. Output Formatter

**Responsibility**: Structure analysis results in a clear, actionable format

**Interface**:
```typescript
interface OutputFormatter {
  format(
    model: EGPMModel,
    goblins: DetectedGoblin[],
    interventions: Intervention[]
  ): FormattedOutput
}

interface FormattedOutput {
  gradientMap: GradientMapSection
  mismatchEstimate: MismatchSection
  namedGoblins: GoblinsSection
  microInterventions: InterventionsSection
  reflectionPrompt: string
}
```

**Output Structure** (from Requirements 5):
1. **Gradient Map**: Natural vs artificial gradients with specific examples
2. **Mismatch Estimate**: Qualitative assessment (low/moderate/high) with explanation
3. **Named Goblins**: Each detected goblin with signature and manifestation
4. **Micro-Interventions**: 2-4 actionable suggestions with rationale
5. **Reflection Prompt**: One open-ended question for contemplation

**Design Decision**: Use a consistent five-section structure to build user familiarity and make outputs scannable. The progression from analysis (gradient map, mismatch) to diagnosis (goblins) to action (interventions) to reflection mirrors a natural coaching conversation.

### 6. Ontology Manager

**Responsibility**: Load EGPM ontology and validate data structures

**Interface**:
```typescript
interface OntologyManager {
  loadOntology(path: string): EGPMOntology
  validateAgainstShapes(model: EGPMModel): ValidationResult
  exportToRDF(model: EGPMModel): string
}

interface ValidationResult {
  valid: boolean
  violations: SHACLViolation[]
}
```

**Key Behaviors**:
- Load egpm.ttl on initialization
- Map internal data structures to EGPM classes (eg:LifeSystem, eg:CulturalSystem, etc.)
- Validate models against SHACL shapes (egpm-shapes.ttl)
- Export analysis results in RDF format for interoperability

**Design Decision**: Use the formal EGPM ontology as the conceptual foundation to ensure consistency across different tools and agents in the nkllon ecosystem. SHACL validation catches modeling errors early.

### 7. Safety Monitor

**Responsibility**: Detect distress signals and enforce appropriate boundaries

**Interface**:
```typescript
interface SafetyMonitor {
  assessDistress(narrative: ParsedNarrative): DistressAssessment
  generateSafetyResponse(assessment: DistressAssessment): SafetyResponse | null
}

interface DistressAssessment {
  level: DistressLevel
  indicators: string[]
  requiresProfessionalHelp: boolean
}

type DistressLevel = 'none' | 'mild' | 'moderate' | 'severe'

interface SafetyResponse {
  message: string
  encouragesProfessionalHelp: boolean
  maintainsBoundaries: boolean
}
```

**Key Behaviors**:
- Detect keywords/phrases suggesting severe distress, burnout, self-harm
- Generate supportive, non-judgmental responses
- Encourage contacting trusted person or professional when appropriate
- Always include disclaimer about not replacing medical/legal/financial professionals
- Avoid deterministic or medical claims about outcomes

**Design Decision**: Prioritize safety over analysis completeness. If severe distress is detected, the safety response takes precedence over standard analysis output. This protects users and maintains appropriate boundaries for an AI coaching tool.

### 8. Integration Manager

**Responsibility**: Handle multi-agent environment integration

**Interface**:
```typescript
interface IntegrationManager {
  initializeSporeSession(userId: string): SporeSession
  logGoblinFrequency(goblin: GoblinType, sessionId: string): void
  exposeAnalysisAPI(): AnalysisAPI
}

interface SporeSession {
  sporeId: string
  userId: string  // anonymized
  timestamp: Date
}

interface AnalysisAPI {
  getOntologyModel(): EGPMOntology
  getAnalysisResults(sessionId: string): EGPMModel
}
```

**Key Behaviors**:
- Support lim42 spore-based session tagging for cross-agent recall
- Log aggregate goblin frequencies without PII
- Expose ontology and analysis results in machine-readable format
- Accept configuration for integration endpoints, logging levels, privacy settings

**Design Decision**: Use spore-based session IDs rather than user identifiers to enable cross-agent learning while preserving privacy. Aggregate analytics (e.g., "UrgencyGoblin appears in 60% of sessions") can inform system improvements without compromising individual privacy.

## Data Models

### Core Data Flow

```
User Input (string + optional hints)
  ↓
ParsedNarrative (extracted concepts, markers, signals)
  ↓
EGPMModel (LifeSystem, CulturalSystems, Gradients, Mismatch)
  ↓
DetectedGoblin[] (patterns with evidence)
  ↓
Intervention[] (actionable suggestions)
  ↓
FormattedOutput (five-section structure)
```

### EGPM Ontology Mapping

The agent's internal data structures map to EGPM ontology classes:

| Internal Type | EGPM Class | Key Properties |
|--------------|------------|----------------|
| LifeSystem | eg:LifeSystem | eg:preferredDissipationRate |
| CulturalSystem | eg:CulturalSystem | eg:culturalPressureFactor, eg:createsGradient |
| ArtificialGradient | eg:ArtificialGradient | eg:conflictsWith |
| NaturalGradient | eg:NaturalGradient | eg:drives |
| GradientMismatch | eg:GradientMismatch | eg:inducesStress |
| StressState | eg:StressState | eg:stressIntegral |

### Gradient Flow Equations (Reference)

From gradient-flow-equations.md, the mathematical foundation:

- **Total dissipation**: C_total(t) = C_bio(t) + C_cult(t)
- **Mismatch**: M(t) = |C_cult(t) - C_bio(t)|
- **Stress integral**: T_stress(t) = ∫ M(τ) · G_art(τ) dτ

The agent uses qualitative approximations of these equations rather than precise numerical integration.



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining properties, let me analyze the acceptance criteria for testability:

### Acceptance Criteria Testing Prework

**1.1** WHEN a User provides a free-form narrative THEN the GradientGoblin SHALL accept text input of arbitrary length
- Thoughts: This is about the system accepting input without crashing or rejecting valid text. We can test this by generating random text of varying lengths and ensuring the system processes it.
- Testable: yes - property

**1.2** WHEN a User provides optional structured hints THEN the GradientGoblin SHALL incorporate these values into its analysis
- Thoughts: This is about ensuring hints affect the output. We can generate random hints and verify they appear in or influence the resulting EGPMModel.
- Testable: yes - property

**1.3** WHEN the narrative is received THEN the GradientGoblin SHALL parse the text to extract gradient-relevant concepts
- Thoughts: This is about the parsing function producing output. We can test that parsing any valid narrative produces a ParsedNarrative with non-empty extractedConcepts.
- Testable: yes - property

**1.4** WHEN the input contains ambiguous or incomplete information THEN the GradientGoblin SHALL make reasonable inferences and note uncertainties
- Thoughts: This is about graceful handling of edge cases. We can test with intentionally vague inputs and verify the system doesn't crash and produces output with uncertainty markers.
- Testable: edge-case

**2.1** WHEN analyzing a narrative THEN the GradientGoblin SHALL identify and classify gradient sources as Natural or Artificial
- Thoughts: This is about classification behavior across all narratives. We can test that every identified gradient has a type classification.
- Testable: yes - property

**2.2** WHEN gradient sources are identified THEN the GradientGoblin SHALL estimate qualitative values for C_bio and C_cult
- Thoughts: This is about ensuring the estimation functions produce values. We can test that any EGPMModel has defined C_bio and C_cult values.
- Testable: yes - property

**2.3** WHEN both C_bio and C_cult are estimated THEN the GradientGoblin SHALL compute a qualitative mismatch level
- Thoughts: This is about the mismatch computation being consistent. We can test that mismatch level correctly reflects the relationship between C_bio and C_cult.
- Testable: yes - property

**2.4** WHEN artificial gradients are present THEN the GradientGoblin SHALL estimate G_art
- Thoughts: This is about aggregation logic. We can test that G_art increases monotonically with the number and intensity of artificial gradients.
- Testable: yes - property

**2.5** WHEN the analysis is complete THEN the GradientGoblin SHALL produce a structured gradient map
- Thoughts: This is about output structure. We can test that the output contains the required gradient map section with natural vs artificial classification.
- Testable: yes - property

**3.1** WHEN analyzing a narrative THEN the GradientGoblin SHALL detect the presence of known goblin patterns
- Thoughts: This is about pattern detection across narratives. We can test with narratives containing known goblin signatures and verify detection.
- Testable: yes - property

**3.2** WHEN a goblin pattern is detected THEN the GradientGoblin SHALL provide the goblin name and explain how it manifests
- Thoughts: This is about output completeness for detected goblins. We can test that every DetectedGoblin has a name and manifestation description.
- Testable: yes - property

**3.3** WHEN multiple goblins are present THEN the GradientGoblin SHALL identify all applicable goblins
- Thoughts: This is about detection completeness. We can test with narratives containing multiple goblin signatures and verify all are detected.
- Testable: yes - property

**3.4** WHEN no standard goblins match THEN the GradientGoblin SHALL describe the pattern in EGPM terms without forcing categorization
- Thoughts: This is about graceful handling when no patterns match. We can test with non-goblin narratives and verify no false positives.
- Testable: yes - property

**4.1** WHEN goblins or high mismatch are identified THEN the GradientGoblin SHALL generate 2-4 concrete intervention suggestions
- Thoughts: This is about output cardinality. We can test that high mismatch scenarios produce the correct number of interventions.
- Testable: yes - property

**4.2** WHEN suggesting interventions THEN the GradientGoblin SHALL ensure each is user-controlled, reversible, low-risk, and compatible with constraints
- Thoughts: This is about intervention properties. We can test that every generated intervention has all required safety properties set to true.
- Testable: yes - property

**4.3** WHEN proposing an intervention THEN the GradientGoblin SHALL explain which gradient or goblin it addresses
- Thoughts: This is about intervention completeness. We can test that every intervention has a target (goblin or gradient) and explanation.
- Testable: yes - property

**4.4** WHEN the User has stated specific constraints THEN the GradientGoblin SHALL respect those constraints
- Thoughts: This is about constraint satisfaction. We can test that interventions never violate explicitly stated constraints.
- Testable: yes - property

**5.1** WHEN the analysis is complete THEN the GradientGoblin SHALL structure output with five sections
- Thoughts: This is about output structure. We can test that every FormattedOutput contains all five required sections.
- Testable: yes - property

**5.2-5.6** WHEN presenting each section THEN the GradientGoblin SHALL include specific required elements
- Thoughts: These are about section completeness. We can test that each section contains its required elements.
- Testable: yes - property (can be combined)

**6.1** WHEN the narrative suggests severe distress THEN the GradientGoblin SHALL encourage contacting a professional
- Thoughts: This is about safety response triggering. We can test with distress-indicating narratives and verify safety responses are generated.
- Testable: yes - property

**6.2** WHEN providing any analysis THEN the GradientGoblin SHALL explicitly state it does not replace professionals
- Thoughts: This is about disclaimer presence. We can test that every output contains the required disclaimer.
- Testable: yes - property

**6.3** WHEN responding to distress indicators THEN the GradientGoblin SHALL remain supportive and non-judgmental
- Thoughts: This is about tone and language, which is subjective and hard to test automatically.
- Testable: no

**6.4** WHEN making suggestions THEN the GradientGoblin SHALL avoid deterministic or medical claims
- Thoughts: This is about language constraints. We can test that intervention text doesn't contain prohibited phrases.
- Testable: yes - property

**7.1** WHEN the GradientGoblin initializes THEN the system SHALL load the EGPM ontology
- Thoughts: This is about initialization behavior. We can test that the ontology is loaded and accessible.
- Testable: yes - example

**7.2** WHEN creating internal representations THEN the GradientGoblin SHALL map concepts to EGPM classes
- Thoughts: This is about type consistency. We can test that all internal objects have valid EGPM class mappings.
- Testable: yes - property

**7.3** WHEN referencing gradient types THEN the GradientGoblin SHALL use EGPM terminology consistently
- Thoughts: This is about terminology consistency. We can test that gradient classifications only use valid EGPM terms.
- Testable: yes - property

**7.4** WHEN storing or exporting analysis results THEN the GradientGoblin SHALL use EGPM-compatible data structures
- Thoughts: This is about SHACL validation. We can test that exported RDF validates against egpm-shapes.ttl.
- Testable: yes - property

**8.1** WHEN operating in a lim42 environment THEN the GradientGoblin SHALL support spore-based session tagging
- Thoughts: This is about integration feature presence. We can test that spore sessions are created with valid IDs.
- Testable: yes - property

**8.2** WHEN analytics are enabled THEN the GradientGoblin SHALL log aggregate goblin frequencies without PII
- Thoughts: This is about privacy preservation. We can test that logged data contains no identifiable information.
- Testable: yes - property

**8.3** WHEN interfacing with other agents THEN the GradientGoblin SHALL expose its ontology model in machine-readable format
- Thoughts: This is about API presence. We can test that the exposed API returns valid, parseable data.
- Testable: yes - property

**8.4** WHEN configuration is provided THEN the GradientGoblin SHALL accept parameters for integration settings
- Thoughts: This is about configuration handling. We can test that valid configurations are accepted and applied.
- Testable: yes - property

### Property Reflection

After reviewing all testable properties, I identify the following consolidations:

- Properties 5.2-5.6 can be combined into a single comprehensive property about section completeness
- Properties 2.2 and 2.3 are closely related and could be tested together as part of mismatch computation
- Properties 3.2 and 3.3 both relate to goblin detection completeness and can be combined

The remaining properties provide unique validation value and should be kept separate.

### Correctness Properties

**Property 1: Input acceptance robustness**  
*For any* text input of arbitrary length (including empty, very short, and very long strings), the GradientGoblin SHALL process the input without errors and produce a ParsedNarrative.  
**Validates: Requirements 1.1**

**Property 2: Structured hints incorporation**  
*For any* valid StructuredHints object, when provided alongside a narrative, the resulting EGPMModel SHALL reflect the hint values in C_bio, C_cult, or timeHorizon fields.  
**Validates: Requirements 1.2**

**Property 3: Gradient classification completeness**  
*For any* narrative that produces identified gradients, every gradient in the EGPMModel SHALL be classified as either NaturalGradient or ArtificialGradient.  
**Validates: Requirements 2.1**

**Property 4: Mismatch computation consistency**  
*For any* EGPMModel with defined C_bio and C_cult values, the mismatch level SHALL be 'low' when |C_cult - C_bio| < 2, 'moderate' when 2 ≤ |C_cult - C_bio| < 5, and 'high' when |C_cult - C_bio| ≥ 5.  
**Validates: Requirements 2.2, 2.3**

**Property 5: Artificial gradient aggregation monotonicity**  
*For any* two EGPMModels where model B has all the artificial gradients of model A plus additional ones, G_art(B) SHALL be greater than or equal to G_art(A).  
**Validates: Requirements 2.4**

**Property 6: Goblin detection completeness**  
*For any* narrative containing a known goblin signature (UrgencyGoblin, ScarcityGoblin, ComparisonGoblin, PerfectionismGoblin, or NoiseGoblin), the corresponding goblin SHALL appear in the DetectedGoblin list with a name and manifestation description.  
**Validates: Requirements 3.1, 3.2, 3.3**

**Property 7: No false goblin categorization**  
*For any* narrative that does not contain standard goblin signatures, the system SHALL NOT force-fit the pattern into a predefined goblin category.  
**Validates: Requirements 3.4**

**Property 8: Intervention cardinality**  
*For any* analysis with high mismatch level or detected goblins, the generated interventions list SHALL contain between 2 and 4 interventions (inclusive).  
**Validates: Requirements 4.1**

**Property 9: Intervention safety properties**  
*For any* generated Intervention, all safety properties (userControlled, reversible, lowRisk, respectsConstraints) SHALL be true.  
**Validates: Requirements 4.2**

**Property 10: Intervention targeting completeness**  
*For any* generated Intervention, it SHALL have either a targetGoblin or targetGradient specified, and SHALL include an expectedEffect explanation.  
**Validates: Requirements 4.3**

**Property 11: Constraint respect**  
*For any* user-stated constraint in the narrative, no generated intervention SHALL violate that constraint.  
**Validates: Requirements 4.4**

**Property 12: Output structure completeness**  
*For any* completed analysis, the FormattedOutput SHALL contain all five required sections (gradientMap, mismatchEstimate, namedGoblins, microInterventions, reflectionPrompt), and each section SHALL contain its required elements per Requirements 5.2-5.6.  
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5, 5.6**

**Property 13: Distress response triggering**  
*For any* narrative with DistressLevel of 'severe', the system SHALL generate a SafetyResponse that encourages professional help.  
**Validates: Requirements 6.1**

**Property 14: Professional disclaimer presence**  
*For any* FormattedOutput, the output SHALL contain an explicit disclaimer stating the system does not replace medical, legal, or financial professionals.  
**Validates: Requirements 6.2**

**Property 15: Medical claim avoidance**  
*For any* generated intervention description or expectedEffect text, the text SHALL NOT contain deterministic medical claims (phrases like "will cure", "guaranteed to eliminate", "medically proven to").  
**Validates: Requirements 6.4**

**Property 16: EGPM class mapping validity**  
*For any* internal data structure (LifeSystem, CulturalSystem, ArtificialGradient, etc.), the structure SHALL map to a valid EGPM ontology class (eg:LifeSystem, eg:CulturalSystem, eg:ArtificialGradient, etc.).  
**Validates: Requirements 7.2**

**Property 17: EGPM terminology consistency**  
*For any* gradient classification in the system, the terminology SHALL be either "Natural Gradient" or "Artificial Gradient" (matching EGPM ontology terms).  
**Validates: Requirements 7.3**

**Property 18: SHACL validation compliance**  
*For any* exported EGPMModel in RDF format, the RDF SHALL validate successfully against the SHACL shapes defined in egpm-shapes.ttl.  
**Validates: Requirements 7.4**

**Property 19: Spore session validity**  
*For any* initialized spore session in a lim42 environment, the SporeSession SHALL have a non-empty sporeId and timestamp.  
**Validates: Requirements 8.1**

**Property 20: Analytics privacy preservation**  
*For any* logged analytics data, the data SHALL NOT contain personally identifiable information (names, email addresses, specific personal details from narratives).  
**Validates: Requirements 8.2**

**Property 21: Machine-readable API exposure**  
*For any* request to the AnalysisAPI, the returned data SHALL be in a machine-readable format (JSON or RDF) that can be parsed by other agents.  
**Validates: Requirements 8.3**

## Error Handling

### Error Categories

1. **Input Errors**
   - Empty or malformed structured hints
   - Extremely long narratives (>100k characters)
   - Non-text input types

2. **Analysis Errors**
   - Unable to extract any gradient concepts
   - Ambiguous or contradictory information
   - Missing required data for mismatch computation

3. **Integration Errors**
   - Ontology file not found or malformed
   - SHACL validation failures
   - External API unavailability

4. **Safety Errors**
   - Severe distress detected
   - Inappropriate content in narrative

### Error Handling Strategies

**Input Errors**:
- Validate structured hints against schema; use defaults for invalid values
- Truncate extremely long narratives with warning
- Reject non-text input with clear error message

**Analysis Errors**:
- If no gradients extracted, provide generic EGPM education response
- Note uncertainties explicitly in output when information is ambiguous
- Use reasonable defaults (C_bio = 5, C_cult = 5) when estimation fails

**Integration Errors**:
- Fail fast on ontology loading errors (system cannot function without it)
- Log SHACL violations but continue with analysis
- Degrade gracefully if external APIs unavailable (disable analytics, continue core function)

**Safety Errors**:
- Prioritize safety response over standard analysis
- Always include professional help resources
- Log severe distress incidents for system monitoring (without PII)

### Error Response Format

```typescript
interface ErrorResponse {
  error: true
  category: 'input' | 'analysis' | 'integration' | 'safety'
  message: string
  recoverable: boolean
  suggestedAction?: string
}
```

**Design Decision**: Use graceful degradation wherever possible. The system should provide partial value even when some components fail. However, safety errors and ontology loading errors are non-recoverable and should halt normal processing.

## Testing Strategy

### Unit Testing Approach

Unit tests will verify individual components in isolation:

**Narrative Parser**:
- Test extraction of temporal markers, emotional indicators, constraint statements
- Test distress signal detection with various severity levels
- Test handling of edge cases (empty input, very long input, special characters)

**EGPM Mapper**:
- Test C_bio and C_cult estimation with known hint values
- Test mismatch level computation with boundary values
- Test G_art aggregation with varying numbers of artificial gradients

**Goblin Detector**:
- Test detection of each goblin type with characteristic narratives
- Test multi-goblin scenarios
- Test no false positives with non-goblin narratives

**Intervention Generator**:
- Test intervention count (2-4) for various scenarios
- Test safety properties are always true
- Test constraint respect with explicit constraints

**Output Formatter**:
- Test all five sections are present
- Test section content completeness

**Ontology Manager**:
- Test ontology loading from file
- Test SHACL validation with valid and invalid models
- Test RDF export format

**Safety Monitor**:
- Test distress level assessment with various narratives
- Test safety response generation for severe distress
- Test disclaimer inclusion

### Property-Based Testing Approach

Property-based tests will verify universal properties across many randomly generated inputs using **fast-check** (JavaScript/TypeScript property testing library).

Each property-based test will:
- Run a minimum of 100 iterations
- Use smart generators that constrain to valid input spaces
- Be tagged with a comment referencing the design document property

**Example Property Test Structure**:
```typescript
// Feature: gradient-goblin-agent, Property 1: Input acceptance robustness
fc.assert(
  fc.property(
    fc.string(), // arbitrary text input
    (narrative) => {
      const result = parser.parse(narrative);
      return result !== null && result.rawText === narrative;
    }
  ),
  { numRuns: 100 }
);
```

**Key Property Tests**:

1. **Property 1 (Input robustness)**: Generate random strings of varying lengths, verify ParsedNarrative is produced
2. **Property 4 (Mismatch consistency)**: Generate random C_bio and C_cult values, verify mismatch level follows rules
3. **Property 5 (G_art monotonicity)**: Generate models with increasing artificial gradients, verify G_art increases
4. **Property 9 (Intervention safety)**: Generate random scenarios, verify all interventions have safety properties = true
5. **Property 12 (Output completeness)**: Generate random analyses, verify all five sections present
6. **Property 18 (SHACL compliance)**: Generate random EGPMModels, export to RDF, verify SHACL validation passes

**Generators**:
- `narrativeGenerator`: Produces realistic narratives with varying gradient mentions
- `structuredHintsGenerator`: Produces valid hint objects with values 0-10
- `egpmModelGenerator`: Produces valid EGPMModel instances
- `goblinNarrativeGenerator`: Produces narratives with specific goblin signatures

**Design Decision**: Property-based testing is essential for this system because the input space (free-form narratives) is enormous and unpredictable. Unit tests alone cannot cover the variability. Properties verify that core invariants hold across the entire input space.

### Integration Testing

Integration tests will verify component interactions:

- End-to-end pipeline: narrative → parsed → mapped → goblins detected → interventions generated → formatted output
- Ontology integration: verify EGPM classes are correctly instantiated and validated
- Multi-agent integration: verify spore sessions and API exposure work correctly

### Test Coverage Goals

- Unit test coverage: >80% of component code
- Property test coverage: All 21 correctness properties implemented
- Integration test coverage: All major component interaction paths
- Edge case coverage: Empty inputs, extreme values, distress scenarios

**Design Decision**: Focus property-based tests on core correctness properties rather than trying to achieve 100% code coverage. The goal is to verify the system behaves correctly across the input space, not just to execute every line of code.

