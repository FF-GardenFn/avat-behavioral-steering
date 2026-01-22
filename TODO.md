# AVAT Project TODO

---

## Critical Issues (Must Address Before Execution)

- [x] **Phase Transition Evidence Gap** - Reframed H2 as exploratory hypothesis with explicit caveats
  - Location: `README.md`, `proposal.md`
  
- [x] **Misalignment Measurement Validity** - Documented keyword matching limitations, added requirements for LLM-based classifiers
  - Location: `implementation/key_functions.py` lines 117-146
  
- [x] **Instrumental Convergence Claims** - Added critical assumptions and falsification criteria
  - Location: `theory/theoretical_framework.md` line 64
  
- [x] **Layer Selection Justification** - Clarified empirical determination requirement using eigenvalue concentration
  - Location: `setup.md`, `theory/theoretical_framework.md` lines 8-21

---

## High Priority

- [x] **Placeholder Code** - Marked all placeholder implementations with explicit warnings
  - Location: `implementation/key_functions.py` lines 200, 237, 279
  
- [x] **Confound Orthogonalization Validation** - Added validation protocols and falsification criteria
  - Location: `validation/confound_analysis.md` section 5.3
  
- [x] **Vector Compositionality Assumption** - Documented linearity assumptions and required non-linearity tests
  - Location: `theory/theoretical_framework.md` lines 26-34
  
- [x] **Power Analysis Missing** - Added mandatory power analysis requirement before execution
  - Location: `setup.md`

---

## Medium Priority

- [x] **Cross-Model Transfer Assumptions** - Documented alignment requirements for valid transfer
  - Location: `theory/experimental_design.md` lines 195-219
  
- [x] **Behavioral Threshold Detection** - Documented simple implementation limitations, specified PELT requirements
  - Location: `implementation/key_functions.py` lines 152-165
  
- [x] **Safety Boundary Definition** - Added empirical grounding requirements for safety margins
  - Location: `theory/experimental_design.md` lines 320-326
  
- [x] **Consciousness References** - Removed all consciousness/welfare claims, reframed as behavioral alignment
  - Location: `theory/theoretical_framework.md` lines 137-150

---

## Literature Notes

**Key papers supporting activation steering:**
- Turner et al. (2023). Activation Addition. arXiv:2308.10248 - Demonstrates behavioral steering
- Rimsky et al. (2023). CAA. arXiv:2312.06681 - Contrastive activation addition on Llama
- Chen et al. (2025). Persona Vectors. arXiv:2507.21509 - Behavioral trait control

**Papers questioning claims:**
- None of the above demonstrate phase transitions
- None validate instrumental agency as linear direction
- Linearity assumption is testable but unproven

**Deductive conclusion:**
- D1: Activation steering works for behavioral modulation (supported)
- D2: Compositionality is plausible but requires validation (hypothesis)
- D3: Phase transitions are speculative (no evidence)
- D4: Instrumental agency induction is strong claim (requires careful testing)

