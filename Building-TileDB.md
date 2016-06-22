<a name=build-requirements />
# Requirements

TileDB has been tested on **Ubuntu Linux** (v.15.10) and **Mac OS X El Capitan** (v.10.11.2), but TileDB should work with any reasonably recent version of Linux Ubuntu or Mac OS X. Moreover, it has been tested with g++ v.5.2.1 on Ubuntu and Clang Apple LLVM version 7.3.0 on Mac OS X.

### Library Dependencies

TileDB has minimal dependencies, relying only on the following standard libraries:

* [zlib][zlib-link] (for compression)
* [OpenSSL][openssl-link] (for the MD5 hash)
* [MPI][mpich-link] (for multi-processing operations)
* [OpenMP][openmp-link] (for multi-threaded operations)

### Other Software

In case you wish to run the TileDB code tests, or generate the TileDB code documentation, you will also need:

* [Google Test][google-test] (for code testing)
* [Doxygen][doxygen] (for code documentation)

<a name=build-linux />
# Build on Linux Ubuntu

### Step 1 - Install zlib, OpenSSL and MPI

Simply run:

    sudo apt-get install zlib1g-dev
    sudo apt-get install libssl-dev
    sudo apt-get install mpich

Note that we have tested with the [mpich][mpich-link] version of MPI, but one may alternatively install [OpenMPI][openmpi-link].

### Step 2 - Install Google Test

You first need to install two useful programs, [cmake][cmake-link] and [GNU wget][wget-link]. Simply run:

    sudo apt-get install cmake
    sudo apt-get install wget

Then get the [Google Test][google-test] development release:

    wget https://github.com/google/googletest/archive/release-1.7.0.tar.gz
    tar xf release-1.7.0.tar.gz

Compile the sources: 

    cd googletest-release-1.7.0
    cmake .
    make

Move the header and library files:

    sudo mv include/gtest /usr/include/gtest
    sudo mv libgtest_main.a libgtest.a /usr/lib/

### Step 3 - Install Doxygen

If you wish to compile the TileDB code documentation, you need [Doxygen][doxygen]. Simply run:

    sudo apt-get install doxygen

### Setp 4 - Clone the TileDB Repo

Install `git` if you have not already done so, by running:

    sudo apt-get install git

Then, run:

    git clone https://github.com/Intel-HLS/TileDB.git

This will create a directory `TileDB` in you current working directory, containing the TileDB source files.

### Step 5 - Build TileDB

Now you are ready to build TileDB. First, enter the TileDB source file directory:

    cd <TileDB source file directory path>

Then, create the **TileDB C API library** by running

    make CXX=mpic++ -j X

where `X` is the number of jobs to run simultaneously (typically equal to the number of available cores - this will speed up the make process significantly).

On our test machine, the actual command was:

    make CXX=mpic++ -j 4

To create the **examples**, run:

    make examples CXX=mpic++ -j 4

To run the **code tests**, run:

    make test CXX=mpic++ -j 4

To run in **debug** mode, add flags `BUILD=debug VERBOSE=X` to the ``make`` commands described above, substituting `X` with 0, 1 or 2, depending on the debugging level you wish to have (0 means no printout messages, 1 means moderate printout messages, 2 means many printout messages).  

Note that the compiler may complain about missing OpenSSL and/or MPI header files, or the linker may complain about missing the corresponding libraries. In this case you may have to run:

    make CXX=mpic++ INCLUDE_PATHS="-I<your-openssl-include-path> -I<your-MPI-include-path>" LIBRARY_PATHS="-L<your-openssl-lib-path> -L<your-mpi-lib-path>" MPILIB=-lmpich -j 4

You can create the **Doxygen documentation** by running:

    make doc

Finally, you can **clean up** the built files by running:

    make clean

<a name=build-mac />
# Build on Mac OS X

Mac OS X uses **Clang** as its default C++ compiler, which unfortunately does not support OpenMP. Therefore, building TileDB as described above for Linux Ubuntu will fail. What you need to do first is to install another version of g++. We have tested TileDB with the **Homebrew version of g++**. 

### Step 1 - Install Homebrew

First, you need to install [Homebrew][homebrew], which is a package manager for Mac OS X. After installing Homebrew, you will be able to install packages to your Mac by running:

    brew install <package-name>

You can find the installation guidelines on its website, but an easy way to install Homebrew is by running the following command:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

### Step 2 - Install Homebrew g++

(You may skip this step if you have a relatively recent g++ compiler installed with OpenMP support)

Run the following command to install the Homebrew g++ version. Note that this may take a while (it took around 30 minutes on our test machine). Note that the `--without-multilib` flag is important: it will enable OpenMP for this compiler.

    brew reinstall gcc --without-multilib

This will install the Homebrew g++ version 5.3.0, which can be found here:

    /usr/local/bin/g++-5

Note that g++ is updated frequently so the g++ version number installed by Homebrew may be greater than 5.3.0.

### Step 3 - Install zlib and OpenSSL

Simply run

    brew install lzlib
    brew install openssl

### Step 4 - Install Google Test

You first need to install two useful programs, [cmake][cmake-link] and [GNU wget][wget-link]. Simply run

    brew install cmake
    brew install wget

Then get the [Google Test][google-test] development release:

    wget https://github.com/google/googletest/archive/release-1.7.0.tar.gz
    tar xf release-1.7.0.tar.gz

Compile the sources. Make sure that the `CXX` and `CC` flags are set to your newly installed g++ and gcc compiler.

    cd googletest-release-1.7.0
    CXX=g++-5 CC=gcc-5 cmake .
    make

Move the header and library files:

    sudo mv include/gtest /usr/include/gtest
    sudo mv libgtest_main.so libgtest.so /usr/lib/

**Note:** The last commands may not work on your Max OS due to Apple's System Integrity Protection. If that is the case, you need to reboot your system and press `cmd+r` while it is booting to enter the recovery mode. Then go to Utilities > Terminal from the menu at the top, and run the following commands:

    csrutil disable
    reboot 

This will reboot your system, and then you will be able to move the header and library files as described above.

### Step 5 - Install Doxygen

If you wish to compile the TileDB code documentation, you need [Doxygen][doxygen]. Simply run:

    brew install doxygen

### Setp 6 - Clone the TileDB Repo

Install `git` if have not already done so, by running:

    brew install git

Then, run:

    git clone https://github.com/Intel-HLS/TileDB.git

This will create a directory `TileDB` in you current working directory, containing the TileDB source files.

### Step 7 - Build TileDB

Now you are ready to build TileDB. First, enter the TileDB source file directory:

    cd <TileDB source file directory path>

Then, create the **TileDB C API library** by running

    make CXX=g++-5 INCLUDE_PATHS=<header paths> LIBRARY_PATHS=<library paths> -j X

and properly substituting `<header paths>` with the appropriate paths to the header files of the installed libraries, `<library paths>` with the appropriate paths to the installed library binaries, and `X` with the number of jobs to run simultaneously (typically equal to the number of available cores - this will speed up the make process significantly).

On one of our test machines, the actual command was:

    make CXX=g++-5 INCLUDE_PATHS=-I/usr/local/opt/openssl/include -j 4

whereas in another one it was:

    make CXX=g++-5 INCLUDE_PATHS=-I/usr/local/Cellar/openssl/1.0.2d_1/include/ -j 4

To create the **examples**, run:

    make examples CXX=g++-5 INCLUDE_PATHS=-I/usr/local/opt/openssl/include -j 4

To run the **code tests**, run:

    make test CXX=g++-5 INCLUDE_PATHS=-I/usr/local/opt/openssl/include -j 4

To run in **debug** mode, add flags `BUILD=debug VERBOSE=X` to the ``make`` commands described above, substituting `X` with 0, 1 or 2, depending on the debugging level you wish to have (0 means no printout messages, 1 means moderate printout messages, 2 means many printout messages).  

You can create the **Doxygen documentation** by running:

    make doc

Finally, you can **clean up** the built files by running:

    make clean

<a name=build-test />
# Test If It Works

Try running the [tutorial][tutorial-link] examples. For example,

    ./examples/bin/release/tiledb_workspace_group_create

should create a directory called `my_workspace` in your current working directory.

Moreover, you can try running the current Google tests, e.g.,

    make test CXX=mpic++ INCLUDE_PATHS=-I/usr/local/opt/openssl/include -j 4

which should show that all tests passed.

[zlib-link]: http://www.zlib.net/
[openssl-link]: https://www.openssl.org/
[openmp-link]: http://openmp.org/
[mpich-link]: https://www.mpich.org/
[openmpi-link]: https://www.open-mpi.org/
[homebrew]: http://brew.sh/
[google-test]: https://github.com/google/googletest
[cmake-link]: https://cmake.org/
[wget-link]: https://www.gnu.org/software/wget/
[tutorial-link]: http://istc-bigdata.org/tiledb/tutorials/
[doxygen]: http://www.stack.nl/~dimitri/doxygen/