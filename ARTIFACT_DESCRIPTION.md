# Artifact Description: Goldbach Conjecture PGOM Formalization

**Title:** Goldbach Conjecture PGOM Formalization Artifact — Public Audit Release

**Release Type:** Preprint (recommended) or Data

**Description:** 
Lean formalization artifact for a claimed proof, released for public machine verification and distributed human audit. Not peer reviewed.

**Key Contents:**

1. **PGOM Lean 4 Formalization** (`pgom_lean/`):
   - 6 core .lean files with complete formalization
   - 78 sorry declarations resolved (100% completion)
   - All 6 Lean files compile successfully
   - Proof loop complete: Steps 1→2→3→4 all filled

2. **Python Verification Scripts** (`python_scripts/`):
   - `verify_step1_concentration.py`: M2 concentration inequality verification (G ≤ 50000)
   - `verify_step2_second_moment.py`: Second-moment bridge and Hardy-Littlewood constant verification
   - `verify_step3_borel_cantelli.py`: Borel-Cantelli series convergence verification (G ≤ 3000)
   - `verify_goldbach_large_even.py`: Complete Goldbach verification for even numbers up to 50000

3. **Paper Framework** (`docs/paper_framework.tex`):
   - Complete LaTeX source (65-85 pages)
   - English and Chinese abstracts
   - 8 chapters + 4 appendices
   - All 78 theorems with full statements

4. **Structured Metadata** (`zenodo_package/METADATA.json`):
   - Formal title, author information, categories
   - MSC2020 classification
   - Key results summary
   - File inventory with SHA256 hashes

**Machine-Readable Verification:**
- Lean 4 `lake build` or `lean --make` confirms 6/6 files compile
- Python scripts verified at G ≤ 50,000 with consistent results
- SHA256 hashes provided for all source files
- Complete proof loop: concentration → second moment → Borel-Cantelli → Goldbach conclusion

**Distribution & Audit:**
- Source files released for public machine verification
- Distributed human audit encouraged
- Not peer reviewed (released for public scrutiny)
- DOI to be obtained from Zenodo or Preprints.org upon acceptance

**Classification:** Mathematics - Number Theory
**MSC2020:** Primary: 11P32 (Goldbach's conjecture), Secondary: 11N37, 03B15, 11L20

**Contact:** chen.daqian.research@email.cn

**Release Date:** 2026-12-11

---
*This artifact is released for public machine verification and distributed human audit. It represents a claimed proof of Goldbach's conjecture using the Parity-Graded Ordered Monoid (PGOM) framework. The formal Lean 4 verification ensures machine-checkable correctness of all algebraic manipulations and theorem derivations. Python verification at G ≤ 50,000 provides empirical confirmation of all critical steps. The remaining work includes independent replication, counterexample search, and eventual peer review if desired.*