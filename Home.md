
***
# Supported Fortran Compilers
* gcc
* Intel Fortran Compiler
* PGI compiler
* MPI wrapper

# How to support more compilers?

1. Find main.py.in file, it usually under the directory /Bear/bear
2. Add compiler command to function: COMPILER_PATTERNS_F. It is used to match your compiler.
3. Check whether or not the suffix of the source file is in the mapping(in function classify_source) dictionary. If not, add the item. This dictionary is used to make sure the source file is the file that people would like to process. 
4. Testing...

# Where did I modify?
Check it here: https://github.com/rubyzhou2014/PlayWithBear/commit/660d07ea7ed3d56d58fc53711c5f8421428fad3c

The basic idea of Bear is to execute the build process first(eg. run make command), then parse the execution record, and extract the command, flags, and files at last. 
 
# Intel Fortran Compiler Installation
* Download the package from https://software.intel.com/en-us/fortran-compilers/choose-download
* Follow the instruction https://software.intel.com/sites/default/files/managed/17/53/parallel-studio-xe-2018-install-guide-linux.pdf
* After the installation, go to <install_dir>/documentation_2018/en/ps2018/getstart_*.htm to check how to install Fortran compiler. 

# PGI compiler Installation
* Download the package: https://www.pgroup.com/products/community.htm
* Follow the instruction here: https://www.pgroup.com/resources/docs/18.4/x86/pgi-install-guide/index.htm#install-linux-pgi

# CI tests
## Travis CI tutorial
https://docs.travis-ci.com/user/tutorial/
## llvm-lit
lit is a testing tool provided by LLVM. 
### Install LLVM tutorial link: https://xiaozhuanlan.com/topic/3169254807
Details are shown as below:

**Download the required software**
     
    #download llvm: 
    svn co http://llvm.org/svn/llvm-project/llvm/trunk llvm
    #download clang under the tools directory: 
    cd llvm/tools
    svn co http://llvm.org/svn/llvm-project/cfe/trunk clang
    #download compiler-rt，libcxx，libcxxabi under the projects directory
    cd ../projects
    svn co http://llvm.org/svn/llvm-project/compiler-rt/trunk compiler-rt
    svn co http://llvm.org/svn/llvm-project/libcxx/trunk libcxx
    svn co http://llvm.org/svn/llvm-project/libcxxabi/trunk libcxxabi
    #download extra tools under the clang tools directory
    cd ../tools/clang/tools
    svn co http://llvm.org/svn/llvm-project/clang-tools-extra/trunk extra

**Compile LLVM**

    brew install gcc
    brew install cmake
    mkdir build
    cd build
    cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON -DLLVM_TARGETS_TO_BUILD="AArch64;X86" -G "Unix Makefiles" ..
    make j8
    make install







***

***

***
