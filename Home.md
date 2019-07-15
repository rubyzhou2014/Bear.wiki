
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

***

# CI tests
## Travis CI tutorial
https://docs.travis-ci.com/user/tutorial/
Don't need to install llvm, use python package instead: 
     
    pip install lit

## Several useful commands/configuration

    //A set of features that can be used in XFAIL, REQUIRES, and UNSUPPORTED directives.
    available_features 
    //For lit test formats which substitute variables into a test script, the list of substitutions to perform. Used by: ShTest. ShTest is a test runner.
    substitutions

## Other useful resources

https://medium.com/@kitasuke/writing-test-code-using-lit-for-swift-compiler-4eece6a32f22
https://www.atlassian.com/git/tutorials/making-a-pull-request
     




## _llvm-lit_
_lit is a testing tool provided by LLVM. _
_### Install LLVM tutorial link: https://xiaozhuanlan.com/topic/3169254807_
_Details are shown as below:_

_**Download the required software**_
     
    _#download llvm: _
    _svn co http://llvm.org/svn/llvm-project/llvm/trunk llvm_
    _#download clang under the tools directory: _
    _cd llvm/tools_
    _svn co http://llvm.org/svn/llvm-project/cfe/trunk clang_
    _#download compiler-rt，libcxx，libcxxabi under the projects directory_
    _cd ../projects_
    _svn co http://llvm.org/svn/llvm-project/compiler-rt/trunk compiler-rt_
    _svn co http://llvm.org/svn/llvm-project/libcxx/trunk libcxx_
    _svn co http://llvm.org/svn/llvm-project/libcxxabi/trunk libcxxabi_
    _#download extra tools under the clang tools directory_
    _cd ../tools/clang/tools_
    _svn co http://llvm.org/svn/llvm-project/clang-tools-extra/trunk extra_

_**Compile LLVM**_

    _brew install gcc_
    _brew install cmake_
    _mkdir build_
    _cd build_
    _cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON -DLLVM_TARGETS_TO_BUILD="AArch64;X86" -G "Unix Makefiles" .._
    _make j8_
    _make install_
