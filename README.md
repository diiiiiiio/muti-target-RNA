### **Project seekRNA-MT: Design Specification & Hard Constraints**

*This document outlines the non-negotiable biological constraints that will govern all algorithmic design, sequence generation, and scoring for this project. All code must adhere to these principles.*

**Constraint 1: Co-evolution of seekRNA and Donor Flanks**
*   **Biological Rule:** Reprogramming requires simultaneous modification of the seekRNA's target-matching regions and the DNA sequences flanking the donor IS (LF/RF).
*   **Technical Implementation:**
    *   The input for any design run will be a set of *target motifs*.
    *   The algorithm's output will be a *pair*: (1) a multi-target seekRNA sequence, and (2) the corresponding set of LF/RF DNA sequences for each target.
    *   The scoring function will explicitly check for consistency between the "active" seekRNA module and the provided LF/RF context.

**Constraint 2: Context-Dependent Activity**
*   **Biological Rule:** Transposition requires the donor element to be flanked by the correct target sequence, implying the seekRNA's function is context-dependent.
*   **Technical Implementation:**
    *   The final scoring function (Step 7) **must** include the `C_ctx(i)` term.
    *   This term will apply a significant score bonus when evaluating a candidate seekRNA in the *assumed context* of its matching LF/RF donor. Conversely, it will apply a penalty if the context is mismatched.

**Constraint 3: Invariant Scaffold Integrity and Size**
*   **Biological Rule:** The seekRNA's function depends on a conserved structural scaffold (~70-100 nt) that binds the transposase. This scaffold must remain intact.
*   **Technical Implementation:**
    *   A "mask" will be applied during the sequence generation (Step 3). The nucleotide positions corresponding to the conserved stem of the mother template (e.g., ISEc11 seekRNA) will be locked and cannot be mutated.
    *   The scoring function (Step 7) **must** include a `F_fold` term that heavily penalizes any design whose predicted structure shows disruption in these conserved base-pairs.
    *   A length penalty will be added to the scoring function to discourage sequences significantly longer than ~120 nt.

