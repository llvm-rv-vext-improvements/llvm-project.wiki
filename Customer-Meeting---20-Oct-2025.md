Ilnur:

- We got repository and repository for with Nix build
- We created a tasks board
- Branch Protection Rules
- Open XianChan as submodule

Our questions

1. LLVM build is 6 hours, because there is a 2000 minutes limits on GitHub Actions limit. Also need to run functional tests. 

  Arseny will ask about it. Need 1 hour for debug build. Need more than 5 GB storage (GitHub limit is ).

2. Our goal.

  Priority number one is pipeline and examples how to work with simulator.
  Priority number 2 -- optimizations. They really what they to have been done.

Andrey

  Can docker image be built not via Docker file, but using Nix package manager?
  But there should be an intruction how to run.
  Now we have an environment, env variables, dependencies. including Verilator.
  In future there will be a target to build upstream LLVM, our LLVM, processor
  Arseny: We do not need to build upstream, but our main branch.
          Also add feature flags for out optimizations.
          We do not really need fresh sync with upstream.
          It is easier to frezze an LLVM version for now, and live without merging headache.          

Next Week Goals:

  CI development via Nix
  Every member should build an LLVM
  Every member should touch a simulator
  Andrey works on CI
  Other member are work on compiler optimiazations (divide patterns)

Tips Arseny:
  LLVM build tips:
    - Build llvm with only necessary components (Need to find out which components are necessary)
    - Also, debug mode might be necessary but it requires more disk space (and may be time to build)
  First steps to dive in to optimization:
    - Check OPT pipeline on godbolt
    - Check passes (optimization phases) that change final assembly
    - Try to find them in LLVM code and build with "printf" to make sure that we found the right optimization code
  Find Issues related specified patterns:
    - Try to google with key words to find issue in llvm repo
