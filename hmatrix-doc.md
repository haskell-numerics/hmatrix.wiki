# Installation
The installation steps here work for the newest *GHC*, and I hope others can improve this installation tutorial, esp. for windows os.
## Linux
### Fedora
```
sudo dnf install blas-devel
sudo dnf install lapack-devel
sudo dnf install gsl-devel
cabal install hmatrix-tests
```
In the shell, after running the above command, `hmatrix` and `hmatrix-gsl` are installed.

