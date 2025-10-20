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
  Configure LLVM passes??? Notes how to try by Ilnur.
  Who are our curator from ITMO? => We need to ask.
