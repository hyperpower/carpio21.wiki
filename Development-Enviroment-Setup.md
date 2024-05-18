# On MacOS

## Configure OpenMP

1. Install OpenMP by HomeBrew

`brew install libomp`

2. Add hint in ".zshrc"

`export OpenMP_ROOT=$(brew --prefix)/opt/libomp`

3. Restart VS Code, Cmake will find OpenMP