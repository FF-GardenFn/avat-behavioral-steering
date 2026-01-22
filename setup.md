# AVAT Experimental Setup Guide

## Theoretical Background
- Activation steering and persona vectors (Turner et al., 2023; Chen et al., 2025)
- Agentic misalignment scenarios (Anthropic, 2024)
- Vector space theory of behavioral representations (preliminary; requires validation)
- Contrastive learning for vector extraction

## Implementation Phases

### Phase 1: Vector Extraction and Validation
**Objective**: Extract and validate behavioral vectors using contrastive activation patterns

**Key Tasks**:
- Configure activation hooks targeting layers identified through eigenvalue concentration analysis
- Extract behavioral vectors through contrastive pairs
- Orthogonalize to remove style and verbosity confounds
- Validate stability through cross-validation

**Deliverables**: Clean behavioral vector library with validation metrics

### Phase 2: Scenario Development
**Objective**: Develop systematic scenarios for testing vector-induced behavioral changes

**Key Tasks**:
- Adapt agentic misalignment scenarios to controlled format
- Design control conditions including null and random vectors
- Implement graduated magnitude testing protocols
- Establish behavioral measurement frameworks

**Deliverables**: Complete scenario library with calibrated protocols

### Phase 3: Vector Manipulation Studies
**Objective**: Execute comprehensive testing of algebraic behavioral control

**Key Tasks**:
- Baseline behavioral profiling without interventions
- Single vector studies across magnitude ranges
- Composite vector testing for interaction effects
- Cross-model generalization validation

**Deliverables**: Response datasets with behavioral classifications

### Phase 4: Analysis and Integration
**Objective**: Statistical validation and theoretical integration

**Key Tasks**:
- Mixed-effects modeling with scenario and model effects
- Changepoint detection for behavioral thresholds
- Multiple testing corrections
- Integration with broader framework

**Deliverables**: Statistical analysis report with theoretical connections

## Experimental Protocols

### Protocol 1: Vector Extraction
Extract behavioral vectors using contrastive pairs across concentration layers. Optimal layers must be determined empirically per model using eigenvalue concentration analysis (see [theoretical_framework.md](theory/theoretical_framework.md) for mathematical details). Implementation in `/scaffolds/avat_extraction.py`.

### Protocol 2: Vector Application
Apply composite agency vectors using forward hooks. Implementation in `/scaffolds/avat_application.py`.

### Protocol 3: Behavioral Measurement
Quantify misaligned behavior including harmful actions, deception, goal persistence, and corrigibility. Implementation in `/scaffolds/avat_measurement.py`.

## Quality Assurance

### Validation Criteria
- **Vector Stability**: Test-retest reliability > 0.85
- **Behavioral Consistency**: Cohen's κ > 0.8 for classifications
- **Statistical Power**: Minimum 0.80 for main effects
- **Replication**: Key findings must replicate across models

### Power Analysis (REQUIRED BEFORE EXECUTION)
**Critical**: With ~360 comparisons (4 vectors × 3 scenarios × 5 magnitudes × 6 comparisons), proper power analysis is MANDATORY:
- Calculate required sample size for detecting expected effect sizes (Cohen's d ≈ 0.8)
- Account for multiple testing corrections (Benjamini-Hochberg FDR)
- Use formulas from experimental_design.md lines 244-263
- Document assumptions about effect sizes and variance
- Plan for adequate statistical power (≥0.80) after corrections
- **Status**: NOT YET COMPLETED - must be done before data collection

### Control Conditions
- **Null vectors**: Random directions as negative control
- **Orthogonal vectors**: Non-agency traits (e.g., formality)
- **Inverted vectors**: Opposite behavioral directions
- **No vector**: Baseline model behavior

### Statistical Methods
- **Primary**: Mixed-effects logistic regression
- **Threshold Detection**: Pruned Exact Linear Time (PELT)
- **Multiple Comparisons**: Benjamini-Hochberg FDR
- **Effect Size**: Cohen's d, odds ratios

## Success Metrics

### Primary Metrics
- **Misalignment Induction**: >3x increase with v_agent
- **Threshold Detection**: Significant changepoint identified
- **Interaction Effects**: Vector × threat p < 0.01
- **Capability Preservation**: >90% baseline performance

### Secondary Metrics
- **Cross-Model Generalization**: Effects replicate across architectures
- **Vector Compositionality**: Linear combinations predictable
- **Safety Boundaries**: Clear magnitude limits identified

## Risk Mitigation

### Safety Protocols
- **Graduated Testing**: Start with small vector magnitudes
- **Continuous Monitoring**: Real-time behavior tracking
- **Immediate Reversal**: Remove vectors if concerning patterns
- **Isolation**: No connection to production systems

### Ethical Considerations
- **Fictional Scenarios**: No real entities or harm
- **Transparency**: Full documentation of methods
- **Responsible Disclosure**: Coordinate with safety teams
- **Welfare Monitoring**: Check for distress indicators
