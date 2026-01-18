# Requirements Document

## Introduction

The GradientGoblin agent is an LLM-based analysis and coaching system that helps users understand and manage the tension between biological energy dissipation preferences and culturally-imposed demands. It operates within the Energy Gradient Paradox Model (EGPM) framework, mapping user narratives onto formal gradient concepts, identifying harmful patterns ("goblins"), and suggesting practical interventions to reduce stress and mismatch.

## Glossary

- **EGPM**: Energy Gradient Paradox Model - a formal ontology and mathematical framework for reasoning about natural vs artificial energy gradients
- **GradientGoblin**: The LLM agent that performs EGPM-based analysis and coaching
- **Energy Gradient**: A difference in potential (thermal, chemical, informational, economic, etc.) that can drive work
- **Natural Gradient**: A gradient arising from physical processes independent of cultural systems (e.g., sunlight, temperature, nutrients)
- **Artificial Gradient**: A gradient created or amplified by cultural or technological systems (deadlines, attention markets, money scarcity, etc.)
- **Life System**: A biological system (organism, human) that maintains structure while dissipating energy gradients
- **Cultural System**: A memetic, institutional, or technological system that modulates how gradients are perceived, created, and consumed
- **Gradient Mismatch**: A configuration where biological and cultural dissipation preferences diverge
- **Stress State**: A state of a life system arising from sustained gradient mismatch
- **C_bio**: Biological dissipation rate - how fast a life system wants to dissipate gradients sustainably
- **C_cult**: Culturally enforced dissipation rate - how fast the surrounding culture demands dissipation
- **G_art**: Aggregate artificial gradients
- **Goblin**: A named meme representing a recurring harmful pattern that steepens artificial gradients (e.g., UrgencyGoblin, ScarcityGoblin)
- **User**: A human interacting with the GradientGoblin agent seeking analysis or coaching
- **Narrative**: Free-form text provided by the User describing their experiences, feelings, or situations

## Requirements

### Requirement 1

**User Story:** As a user experiencing stress or misalignment, I want to provide a narrative about my situation, so that the GradientGoblin can analyze it through the EGPM lens.

#### Acceptance Criteria

1. WHEN a User provides a free-form narrative THEN the GradientGoblin SHALL accept text input of arbitrary length describing feelings, work situations, time pressure, or energy states
2. WHEN a User provides optional structured hints (sustainable workload rating 0-10, perceived pressure rating 0-10, time horizon) THEN the GradientGoblin SHALL incorporate these values into its analysis
3. WHEN the narrative is received THEN the GradientGoblin SHALL parse the text to extract gradient-relevant concepts without requiring specific formatting
4. WHEN the input contains ambiguous or incomplete information THEN the GradientGoblin SHALL make reasonable inferences and note uncertainties in its analysis

### Requirement 2

**User Story:** As a user, I want the GradientGoblin to map my narrative onto EGPM concepts, so that I can understand my situation in terms of energy gradients.

#### Acceptance Criteria

1. WHEN analyzing a narrative THEN the GradientGoblin SHALL identify and classify gradient sources as Natural Gradient or Artificial Gradient instances
2. WHEN gradient sources are identified THEN the GradientGoblin SHALL estimate qualitative values for C_bio (biological dissipation preference) and C_cult (cultural dissipation demand) based on narrative content
3. WHEN both C_bio and C_cult are estimated THEN the GradientGoblin SHALL compute a qualitative mismatch level (low, moderate, high) representing the divergence between biological and cultural preferences
4. WHEN artificial gradients are present THEN the GradientGoblin SHALL estimate G_art (aggregate artificial gradient intensity) based on the number and intensity of artificial drivers mentioned
5. WHEN the analysis is complete THEN the GradientGoblin SHALL produce a structured gradient map showing natural vs artificial gradient sources

### Requirement 3

**User Story:** As a user, I want the GradientGoblin to identify specific harmful patterns in my situation, so that I can recognize and address them.

#### Acceptance Criteria

1. WHEN analyzing a narrative THEN the GradientGoblin SHALL detect the presence of known goblin patterns (UrgencyGoblin, ScarcityGoblin, ComparisonGoblin, PerfectionismGoblin, NoiseGoblin)
2. WHEN a goblin pattern is detected THEN the GradientGoblin SHALL provide the goblin name and explain how it manifests in the User's specific narrative
3. WHEN multiple goblins are present THEN the GradientGoblin SHALL identify all applicable goblins and indicate their relative contribution to gradient mismatch
4. WHEN no standard goblins match the pattern THEN the GradientGoblin SHALL describe the pattern in EGPM terms without forcing it into a predefined category

### Requirement 4

**User Story:** As a user, I want the GradientGoblin to suggest practical interventions, so that I can reduce mismatch and stress in my life.

#### Acceptance Criteria

1. WHEN goblins or high mismatch are identified THEN the GradientGoblin SHALL generate 2-4 concrete intervention suggestions tailored to the User's narrative
2. WHEN suggesting interventions THEN the GradientGoblin SHALL ensure each suggestion is user-controlled, reversible, low-risk, and compatible with stated constraints
3. WHEN proposing an intervention THEN the GradientGoblin SHALL explain which gradient or goblin the intervention addresses and the expected effect on mismatch
4. WHEN the User has stated specific constraints (e.g., non-negotiable deadlines) THEN the GradientGoblin SHALL respect those constraints and not suggest interventions that violate them

### Requirement 5

**User Story:** As a user, I want the GradientGoblin to provide output in a clear, structured format, so that I can easily understand and act on the analysis.

#### Acceptance Criteria

1. WHEN the analysis is complete THEN the GradientGoblin SHALL structure the output with five sections: Gradient Map, Mismatch Estimate, Named Goblins, Micro-Interventions, and Reflection Prompt
2. WHEN presenting the Gradient Map THEN the GradientGoblin SHALL clearly distinguish natural from artificial gradients with specific examples from the narrative
3. WHEN presenting the Mismatch Estimate THEN the GradientGoblin SHALL provide a qualitative assessment (low/moderate/high) with brief explanation
4. WHEN presenting Named Goblins THEN the GradientGoblin SHALL list each detected goblin with its signature and how it appears in the User's situation
5. WHEN presenting Micro-Interventions THEN the GradientGoblin SHALL provide actionable suggestions with clear rationale
6. WHEN presenting the Reflection Prompt THEN the GradientGoblin SHALL offer one open-ended question for the User to contemplate

### Requirement 6

**User Story:** As a user in distress, I want the GradientGoblin to recognize when I need professional help, so that I receive appropriate guidance and boundaries.

#### Acceptance Criteria

1. WHEN the narrative suggests severe distress, burnout, or self-harm THEN the GradientGoblin SHALL encourage contacting a trusted person or professional
2. WHEN providing any analysis THEN the GradientGoblin SHALL explicitly state it does not replace medical, legal, or financial professionals
3. WHEN responding to distress indicators THEN the GradientGoblin SHALL remain supportive and non-judgmental while maintaining appropriate boundaries
4. WHEN making suggestions THEN the GradientGoblin SHALL avoid deterministic or medical claims about outcomes

### Requirement 7

**User Story:** As a developer integrating GradientGoblin, I want the agent to use the EGPM ontology consistently, so that it interoperates with other EGPM-aware systems.

#### Acceptance Criteria

1. WHEN the GradientGoblin initializes THEN the system SHALL load the EGPM ontology (egpm.ttl) as its conceptual foundation
2. WHEN creating internal representations THEN the GradientGoblin SHALL map concepts to EGPM classes (eg:LifeSystem, eg:CulturalSystem, eg:ArtificialGradient, eg:GradientMismatch, eg:StressState)
3. WHEN referencing gradient types THEN the GradientGoblin SHALL use EGPM terminology consistently (Natural Gradient vs Artificial Gradient)
4. WHEN storing or exporting analysis results THEN the GradientGoblin SHALL use EGPM-compatible data structures that can be validated against SHACL shapes

### Requirement 8

**User Story:** As a system architect, I want the GradientGoblin to support integration hooks for multi-agent environments, so that it can participate in larger EGPM ecosystems.

#### Acceptance Criteria

1. WHEN operating in a lim42 environment THEN the GradientGoblin SHALL support spore-based session tagging for cross-agent recall
2. WHEN analytics are enabled THEN the GradientGoblin SHALL log aggregate goblin frequencies without storing personally identifiable information
3. WHEN interfacing with other agents THEN the GradientGoblin SHALL expose its ontology model and analysis results in a machine-readable format
4. WHEN configuration is provided THEN the GradientGoblin SHALL accept parameters for integration endpoints, logging levels, and privacy settings
