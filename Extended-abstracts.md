This page collects extended abstracts for the workshop. Its primary purpose is coordination between speakers, but participants could also use it to decide which talks they can safely skip in the beginning.

## Monday

### Morning

Install Lean+mathlib+leanproject+VSCode+extension. Download projects `mathematics_in_lean` and `lftcm2020`, including oleans (they come for free since `leanproject` is used). Basics of git, enough to `git pull` in `lftcm2020` all week long. Open at least on PR on GitHub using git (editing a markdown file online does not qualify) from a non-master branch, see the PR merged and switch back to master and get up to date.

### Afternoon

Warm welcome, amazing first Lean proof. Play the Natural Number game enough to know about `refl` (without long explanations about definitional vs propositional equality), `rw`, `induction`. Quickly see `intros`, `exact`, `apply`, `use`, `split`, `cases`.

## Tuesday

### Morning

Feel comfortable with the basic VSCode interface, open the right folder, open Lean files, open and close the Info view. Open MIL inside VSCode. Understand tactic state, including the recent widget goodies. Very quick and rough introduction to type theory and what Lean does to check proofs, `#check` and `λ`. Prove stuff by computing and applying lemmas (`rw`, `exact`, `apply`, `calc`, `ring`, `linarith`). Implicit argument (not instance implicit). Learn how to find lemmas.

### Afternoon

Logic session: be familiar with all kinds of quantifiers and logical connectives in Lean. Easy proofs in real analysis redone from scratch, using nothing beyond `data.real.basic`.

Numbers session: understand how to go back and forth between number types. `norm_cast` and its friends, `norm_num`. Prove that `1/(n+1)` goes to zero when `n` goes to infinity.

Set session: notations for set membership, set builder, inclusion, intersection etc. Image and preimage. Prove there is no no surjective function from a set to its power set. `finset` vs `finite` vs `fintype`. `Union`, `bUnion`, `sUnion` if possible (can be put in the Wednesday topology session if time is missing).

## Wednesday

### Morning

Structures. Defining terms whose type is a structure using curly braces or anynomous constructors. Dot notation. Classes and instances. Instance implicit arguments. Extending structures.

### Afternoon

Algebra session. Redefine groups with their morphisms and subobjects. Define instances both abstract (eg. products) and concrete (eg. int as a group). Explain how to choose what is a `simp` lemma. As exercise, redo the same for rings.

Topology session. Redefine naively topological spaces and metric spaces. Explain the issue the forgetful inheritance solves, refactor the naive attempt. As exercises, maybe put normed spaces on top (maybe using a custom real vector space class)?

## Thursday

### Morning

Orders, including Galois connections.

Groups, rings and fields.

### Afternoon

Linear algebra. Semimodules, modules and vector spaces; matrices and vectors; linear maps, bilinear forms, sesquilinear and quadratic forms. Choosing a basis, using a matrix or a linear map. Exercise idea: define the linear equivalence between bilinear forms and matrices?

Category theory.