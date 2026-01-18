# Implementation Plan

- [ ] 1. Set up project structure and load EGPM ontology
  - Create directory structure for core components (parser, mapper, detector, generator, formatter, ontology, safety, integration)
  - Set up TypeScript configuration with strict type checking
  - Install dependencies: RDF library (rdflib or n3), SHACL validator, fast-check for property testing
  - Implement OntologyManager to load egpm.ttl on initialization
  - _Requirements: 7.1_

- [ ] 2. Implement Narrative Parser
  - Create NarrativeParser interface and implementation
  - Implement extraction of gradient-relevant concepts (time pressure, deadlines, workload, energy states)
  - Implement extraction of temporal markers, emotional indicators, and constraint statements
  - Implement distress signal detection with severity levels (none/mild/moderate/severe)
  - _Requirements: 1.1, 1.3, 1.4, 6.1_

- [ ] 2.1 Write property test for input acceptance robustness
  - **Property 1: Input acceptance robustness**
  - **Validates: Requirements 1.1**

- [ ] 2.2 Write unit tests for narrative parser
  - Test extraction of temporal markers, emotional indicators, constraints
  - Test distress signal detection with various severity levels
  - Test edge cases (empty input, very long input, special characters)
  - _Requirements: 1.1, 1.3, 1.4_

- [ ] 3. Implement EGPM Mapper
  - Create EGPMMapper interface and implementation
  - Implement C_bio estimation from structured hints and narrative cues
  - Implement C_cult estimation from perceived pressure and commitments
  - Implement G_art calculation by aggregating artificial gradient intensities
  - Implement mismatch level computation: |C_cult - C_bio| with thresholds (low < 2, moderate 2-5, high ≥ 5)
  - Map internal structures to EGPM ontology classes (eg:LifeSystem, eg:CulturalSystem, eg:ArtificialGradient)
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 7.2_

- [ ] 3.1 Write property test for structured hints incorporation
  - **Property 2: Structured hints incorporation**
  - **Validates: Requirements 1.2**

- [ ] 3.2 Write property test for gradient classification completeness
  - **Property 3: Gradient classification completeness**
  - **Validates: Requirements 2.1**

- [ ] 3.3 Write property test for mismatch computation consistency
  - **Property 4: Mismatch computation consistency**
  - **Validates: Requirements 2.2, 2.3**

- [ ] 3.4 Write property test for G_art monotonicity
  - **Property 5: Artificial gradient aggregation monotonicity**
  - **Validates: Requirements 2.4**

- [ ] 3.5 Write unit tests for EGPM mapper
  - Test C_bio and C_cult estimation with known values
  - Test mismatch level computation with boundary values
  - Test G_art aggregation with varying numbers of gradients
  - _Requirements: 2.1, 2.2, 2.3, 2.4_

- [ ] 4. Implement Goblin Detector
  - Create GoblinDetector interface and implementation
  - Implement pattern matching for UrgencyGoblin (temporal gradient steepening, "everything is an emergency")
  - Implement pattern matching for ScarcityGoblin (resource scarcity, "never enough")
  - Implement pattern matching for ComparisonGoblin (social comparison, status gradients)
  - Implement pattern matching for PerfectionismGoblin (quality gradient steepening, "not quite right")
  - Implement pattern matching for NoiseGoblin (informational gradient steepening, constant switching)
  - Implement multi-goblin detection and ranking by contribution to mismatch
  - Ensure no false categorization when patterns don't match standard goblins
  - _Requirements: 3.1, 3.2, 3.3, 3.4_

- [ ] 4.1 Write property test for goblin detection completeness
  - **Property 6: Goblin detection completeness**
  - **Validates: Requirements 3.1, 3.2, 3.3**

- [ ] 4.2 Write property test for no false goblin categorization
  - **Property 7: No false goblin categorization**
  - **Validates: Requirements 3.4**

- [ ] 4.3 Write unit tests for goblin detector
  - Test detection of each goblin type with characteristic narratives
  - Test multi-goblin scenarios
  - Test no false positives with non-goblin narratives
  - _Requirements: 3.1, 3.2, 3.3, 3.4_

- [ ] 5. Implement Intervention Generator
  - Create InterventionGenerator interface and implementation
  - Implement intervention strategies for each goblin type (from memes-energy-goblins.md)
  - UrgencyGoblin → mark true deadlines, defer low-importance tasks, create non-urgent zones
  - ScarcityGoblin → identify actual vs story constraints, define sufficiency, protect slack time
  - ComparisonGoblin → replace comparison with curiosity, use self-referenced baselines
  - PerfectionismGoblin → define "good enough", time-box polishing
  - NoiseGoblin → input fasts, one primary gradient per time block, low-gradient spaces
  - Ensure all interventions are user-controlled, reversible, low-risk, and respect constraints
  - Generate 2-4 interventions per analysis
  - Link each intervention to target goblin/gradient and explain expected effect
  - _Requirements: 4.1, 4.2, 4.3, 4.4_

- [ ] 5.1 Write property test for intervention cardinality
  - **Property 8: Intervention cardinality**
  - **Validates: Requirements 4.1**

- [ ] 5.2 Write property test for intervention safety properties
  - **Property 9: Intervention safety properties**
  - **Validates: Requirements 4.2**

- [ ] 5.3 Write property test for intervention targeting completeness
  - **Property 10: Intervention targeting completeness**
  - **Validates: Requirements 4.3**

- [ ] 5.4 Write property test for constraint respect
  - **Property 11: Constraint respect**
  - **Validates: Requirements 4.4**

- [ ] 5.5 Write unit tests for intervention generator
  - Test intervention count for various scenarios
  - Test safety properties are always true
  - Test constraint respect with explicit constraints
  - _Requirements: 4.1, 4.2, 4.3, 4.4_

- [ ] 6. Implement Output Formatter
  - Create OutputFormatter interface and implementation
  - Implement five-section structure: Gradient Map, Mismatch Estimate, Named Goblins, Micro-Interventions, Reflection Prompt
  - Gradient Map: distinguish natural vs artificial gradients with specific examples
  - Mismatch Estimate: provide qualitative assessment (low/moderate/high) with explanation
  - Named Goblins: list each detected goblin with signature and manifestation
  - Micro-Interventions: provide 2-4 actionable suggestions with rationale
  - Reflection Prompt: offer one open-ended question for contemplation
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

- [ ] 6.1 Write property test for output structure completeness
  - **Property 12: Output structure completeness**
  - **Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5, 5.6**

- [ ] 6.2 Write unit tests for output formatter
  - Test all five sections are present
  - Test section content completeness
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

- [ ] 7. Implement Safety Monitor
  - Create SafetyMonitor interface and implementation
  - Implement distress level assessment (none/mild/moderate/severe)
  - Detect keywords/phrases suggesting severe distress, burnout, self-harm
  - Generate supportive, non-judgmental safety responses
  - Encourage contacting trusted person or professional when appropriate
  - Include disclaimer about not replacing medical/legal/financial professionals in all outputs
  - Ensure no deterministic or medical claims in intervention text
  - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [ ] 7.1 Write property test for distress response triggering
  - **Property 13: Distress response triggering**
  - **Validates: Requirements 6.1**

- [ ] 7.2 Write property test for professional disclaimer presence
  - **Property 14: Professional disclaimer presence**
  - **Validates: Requirements 6.2**

- [ ] 7.3 Write property test for medical claim avoidance
  - **Property 15: Medical claim avoidance**
  - **Validates: Requirements 6.4**

- [ ] 7.4 Write unit tests for safety monitor
  - Test distress level assessment with various narratives
  - Test safety response generation for severe distress
  - Test disclaimer inclusion
  - _Requirements: 6.1, 6.2, 6.4_

- [ ] 8. Complete Ontology Manager implementation
  - Implement SHACL validation against egpm-shapes.ttl
  - Implement RDF export for EGPMModel instances
  - Ensure consistent EGPM terminology usage (Natural Gradient vs Artificial Gradient)
  - Validate all internal structures map to valid EGPM classes
  - _Requirements: 7.2, 7.3, 7.4_

- [ ] 8.1 Write property test for EGPM class mapping validity
  - **Property 16: EGPM class mapping validity**
  - **Validates: Requirements 7.2**

- [ ] 8.2 Write property test for EGPM terminology consistency
  - **Property 17: EGPM terminology consistency**
  - **Validates: Requirements 7.3**

- [ ] 8.3 Write property test for SHACL validation compliance
  - **Property 18: SHACL validation compliance**
  - **Validates: Requirements 7.4**

- [ ] 8.4 Write unit tests for ontology manager
  - Test ontology loading from file
  - Test SHACL validation with valid and invalid models
  - Test RDF export format
  - _Requirements: 7.1, 7.2, 7.3, 7.4_

- [ ] 9. Implement Integration Manager
  - Create IntegrationManager interface and implementation
  - Implement spore-based session tagging for lim42 environments
  - Implement aggregate goblin frequency logging without PII
  - Implement machine-readable API exposure (JSON/RDF format)
  - Accept configuration parameters for integration endpoints, logging levels, privacy settings
  - _Requirements: 8.1, 8.2, 8.3, 8.4_

- [ ] 9.1 Write property test for spore session validity
  - **Property 19: Spore session validity**
  - **Validates: Requirements 8.1**

- [ ] 9.2 Write property test for analytics privacy preservation
  - **Property 20: Analytics privacy preservation**
  - **Validates: Requirements 8.2**

- [ ] 9.3 Write property test for machine-readable API exposure
  - **Property 21: Machine-readable API exposure**
  - **Validates: Requirements 8.3**

- [ ] 9.4 Write unit tests for integration manager
  - Test spore session creation with valid IDs
  - Test analytics logging contains no PII
  - Test API returns parseable data
  - _Requirements: 8.1, 8.2, 8.3, 8.4_

- [ ] 10. Wire components into main GradientGoblin agent
  - Create main GradientGoblin class that orchestrates all components
  - Implement end-to-end pipeline: narrative → parse → map → detect → generate → format
  - Handle errors gracefully with appropriate error responses
  - Prioritize safety responses over standard analysis when distress detected
  - Ensure ontology is loaded on initialization
  - _Requirements: All_

- [ ] 10.1 Write integration tests for end-to-end pipeline
  - Test complete flow from narrative input to formatted output
  - Test error handling for various failure scenarios
  - Test safety response prioritization
  - _Requirements: All_

- [ ] 11. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

