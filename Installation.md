The installation steps here work for the newest *GHC*, and I hope others can improve this installation tutorial, esp. for windows os.
# Linux
## Fedora
```
sudo dnf install blas-devel
sudo dnf install lapack-devel
sudo dnf install gsl-devel
cabal install hmatrix-tests
```
In the shell, after running the above command, `hmatrix` and `hmatrix-gsl` are installed.

# Windows
## Install with **OpenBLAS**
On windows OS, according to the original [installation help](https://github.com/haskell-numerics/hmatrix/blob/master/INSTALL.md), *OpenBLAS* is recommended. So the first step is to install `openblas`. In the [installation help](https://github.com/haskell-numerics/hmatrix/blob/master/INSTALL.md), it tells to download the compiled `openblas` from http://www.openblas.net/. However, if you install `hmatrix` according to that tutorial, `hmatrix` can be installed, but an error telling that the *libopenblas.dll* can't be accessed will be shown when you implement some code in **GHCi**. So you need to compile and install `openblas` from the source manully. As for compiling `openblas`, please refer to the [OpenBLAS wiki](https://github.com/xianyi/OpenBLAS/wiki/How-to-use-OpenBLAS-in-Microsoft-Visual-Studio). Since there are more information on the [OpenBLAS wiki](https://github.com/xianyi/OpenBLAS/wiki/How-to-use-OpenBLAS-in-Microsoft-Visual-Studio), I'll give the simple steps that work for compiling `openblas` and installing `hmatrix`.
1. Install *MinGW (GCC) compiler suite*, either either 32-bit (http://www.mingw.org/) or 64-bit (http://mingw-w64.sourceforge.net/), and install *msys* with *MinGW*. Note: there are some problems if you use *mingw-w64* through *msys2* to compile `openblas`. For details, please see [issue 1503](https://github.com/xianyi/OpenBLAS/issues/1503). So make sure you install *MinGW* and *msys* from http://mingw-w64.sourceforge.net/, which is important.
2. Download the [`openblas` source](https://github.com/xianyi/OpenBLAS) either by `git clone` or by *zip-file*.
3. Open `msys` terminal, in which `cd` to the `openblas` folder, and compile the souce by `make` command
```
cd ~/OpenBLAS
make
```
4. Install the library to a certain location.
```
make PREFIX=/your/installation/path install
```
5. Copy 
- the compiled `libopenblas.dll` ---> C:\Users\{yourname}\AppData\Local\Programs\stack\x86_64-windows\msys2-20161025\mingw64\bin, 
- files in *include* ---> C:\Users\{yourname}\AppData\Local\Programs\stack\x86_64-windows\msys2-20161025\mingw64\include,
- files in *lib* ---> C:\Users\{yourname}\AppData\Local\Programs\stack\x86_64-windows\msys2-20161025\mingw64\lib, 
- or any locations that are in the search path.
6. Install `hmatrix`.
```
stack install hmatrix --flag hmatrix:openblas
```
Or you can use `cabal` to install it.

After that, if the installation succeeds, it will work in *GHCi* without any errors.

## Install with normal **Blas** and **Lapack**
On windows, when you install `hmatrix` with `stack install hmatrix --flag hmatrix:openblas` with the `openblas` as a backend, `hmatrix` is always installed as a global-project, not into a specific `stack` snapshot. In order to install `hmatrix` into a `stack` snapshot, you need first to install `blas` and `lapack` packages. So the first step is to install `blas` and `lapack`. Although there are some rebuilt libraries and `.dll` [here](http://icl.cs.utk.edu/lapack-for-windows/lapack/#libraries) for `blas` and `lapack`, I have never installed `hmatrix` successfully with those prebuilt libraries. So I decided to compile those two libraries from sources manually. The compiling steps are as follows:
