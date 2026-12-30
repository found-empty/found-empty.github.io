---
title: mutant_strain
weight: 2
---

mutant_strain changes your code in small ways (`<` becomes `<=`, `&&` becomes `||`) and checks whether your tests notice. Every mutant that survives points at a test that runs the code but doesn't really check it.

- **Works with your toolchain.** GCC or Clang, Ninja or Makefiles, C++ or C, built with CMake and tested with CTest. No compiler plugin.
- **Action items, not just a score.** Tests that kill nothing, functions no test checks, and a hint for each survivor.
- **Sanitizers count.** A mutant caught by ASan or UBSan is killed, and reported separately.

It is alpha, version 0.1.0, installed from its repository. It runs real projects from start to finish; its options and reports can still change.
