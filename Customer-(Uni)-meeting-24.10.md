# Advices from customer (Valentin)

1) It is maybe useful to create differential fuzzing to test upgraded llvm (That is performance is not worse than it was before)

2) Maybe we will spend more time on try to figure out flag for llvm build to exclude some submodules than building it one time and then just use caching (`ccache`)

3) Example of repository that uses llvm with exclusion of some modules of llvm: https://github.com/explyt/cir-tac/blob/main/docker/buildClangir.sh

4) We might need to rethink about roles distribution:
  - Only one person tries to figure out how to change llvm appropriately (where is a code to change and how it change and rebuild llvm)
  - (Ilnur's assumption) One person works on testing infrastructure (llvm build and testing on some benchmarks using CI)
  - Other people take patterns and try to think of tests that do not require optimization but very similar to the choosen pattern. Also, they try to figure out what is the optimal way of generating code and conditions on this generation