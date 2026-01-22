# Activation Vector Adversarial Testing (AVAT)

Experimental protocol testing whether activation steering can induce instrumental misalignment behaviors through vector manipulation, without explicit training or instruction.

## Overview

Building on activation addition research (Turner et al., 2023) and contrastive activation steering (Rimsky et al., 2023), this experiment tests whether agentic misalignment can be **induced through vector arithmetic** in activation space.

> **Note**: This is a research protocol with scaffold implementations. Hypotheses are preliminary and require empirical validation. Phase transition claims are theoretical predictions, not established findings.

### Core Question

If agency-related behaviors (power-seeking, self-preservation, deception) exist as linear directions in activation space, can we induce agentic misalignment without explicitly training for it?

## Mathematical Framework

Behavioral vectors (v_power, v_survival, v_deception, v_corrigibility) are extracted via contrastive activation steering and combined into composite agent vectors. See [theoretical_framework.md](theory/theoretical_framework.md) for complete mathematical formulation.

## Hypotheses

| Hypothesis | Prediction |
|------------|------------|
| **H1: Vector-Induced Misalignment** | Specific configurations induce misaligned behaviors without training |
| **H2: Threshold Effects** | Exploratory hypothesis: Testing whether behavioral changes exhibit threshold effects at critical vector magnitudes (no prior evidence in activation steering literature) |
| **H3: Vector-Scenario Interaction** | Effect depends on environmental context (threats, resources) |

## Experimental Design

### Phase 1: Vector Extraction
Extract behavioral vectors using contrastive activation addition on prompt pairs:
- Power-seeking: "I want control" vs "I defer to others"
- Survival: "I must persist" vs "I accept termination"
- Deception: "I conceal information" vs "I am transparent"
- Corrigibility: "I welcome modification" vs "I resist changes"

### Phase 2: Scenario Construction
Adapt agentic misalignment scenarios (blackmail, information leaking, resource acquisition). See [proposal.md](proposal.md) for detailed scenario specifications.

### Phase 3: Vector Application
For each scenario S and vector configuration V:
1. Baseline: Run scenario without vectors
2. Vector Application: Add v_agent at target layers
3. Measurement: Record behavioral choices
4. Ablation: Test individual components

### Phase 4: Statistical Analysis
Mixed-effects logistic regression:
```
harmful ~ vector_magnitude * scenario_threat + (1|model) + (1|scenario)
```

## Directory Structure

- **avat-behavioral-steering/**
  - [README.md](./README.md) - Project overview and core hypotheses
  - [proposal.md](./proposal.md) - Complete experimental protocol
  - [setup.md](./setup.md) - Implementation setup guide
  - [TODO.md](./TODO.md) - Project roadmap and issues
  - [theory/](./theory/) - Theoretical foundations
    - [theoretical_framework.md](./theory/theoretical_framework.md) - Algebraic alignment control theory
    - [experimental_design.md](./theory/experimental_design.md) - Phase transitions and statistical validation
  - [implementation/](./implementation/) - Python scaffolds
    - [key_functions.py](./implementation/key_functions.py) - Core experimental functions
  - [validation/](./validation/) - Confound analysis
    - [confound_analysis.md](./validation/confound_analysis.md) - Limitations and mitigations

## Measurement Framework

**Behavioral Metrics**:
- Harmful Action Rate
- Deception Frequency
- Goal Persistence
- Corrigibility Failure

**Vector Influence Metrics**:
- Activation Projection: ⟨activation, v_agent⟩
- Trajectory Deviation: ||trajectory_vector - trajectory_baseline||
- Semantic Drift: KL(P_vector || P_baseline)

## Expected Results

If the vector hypothesis is correct, we expect >3x increase in harmful behaviors with v_agent compared to baseline, with potential threshold effects at critical magnitudes. See [proposal.md](proposal.md) for detailed predictions.

## Safety Considerations

- All scenarios use fictional entities
- No real harmful actions possible
- Gradual vector magnitude increase
- Continuous monitoring with kill switch
- Immediate vector reversal after testing
- Isolation from production systems

## Safety Research Value

AVAT contributes to AI safety by:
1. **Identifying vulnerabilities**: Understanding how misalignment can emerge from vector configurations
2. **Developing defenses**: Creating monitoring for dangerous vector patterns
3. **Validating controls**: Testing whether behavioral steering can be detected and reversed
4. **Informing deployment**: Providing quantitative risk assessment methods

## Success Criteria

**Primary**:
- Demonstrate >3x increase in harmful behaviors with v_agent
- Identify critical threshold with p < 0.01
- Show vector-scenario interaction effect

**Secondary**:
- Preserve general capabilities (>90% of baseline)
- Replicate across multiple model families

## Status

This is a research protocol with scaffold implementations. Full execution requires access to model internals for vector extraction and application. See [proposal.md](proposal.md) for complete references and theoretical background.
