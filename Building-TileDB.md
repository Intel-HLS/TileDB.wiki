<a name=build-requirements />
# Requirements

TileDB has been tested on **Ubuntu Linux** (v.14.04) and **Mac OS X El Capitan** (v.10.11.2), but TileDB should work with any reasonably recent version of Linux Ubuntu or Mac OS X. Moreover, it has been tested with g++ v.4.8.4 on Ubuntu and Homebrew g++ v.5.3.0 on Mac OS X.

### Library Dependencies:
* [zlib][zlib-link] (for compression)
* [OpenSSL][openssl-link] (for the MD5 hash)
* [OpenMP][openmp-link] (for parallel operations)

<a name=build-linux />
# Build on Linux Ubuntu


<a name=build-mac />
# Build on Mac OS X

Mac OS X uses **Clang** as its default C++ compiler, which unfortunately does not support OpenMP. Therefore, building TileDB as described above for Linux Ubuntu will fail. What you need to do first is to install another version of g++. We have tested TileDB with the **Homebrew version of g++**. 

### Step 1 - Install Homebrew

First, you need to install [Homebrew][homebrew], which is a nice package manager for Mac OS X. After installing Homebrew, you will be able to install packages to your Mac by running:

    brew install <package-name>

You can find the installation guidelines on its website, but an easy way to install Homebrew is by running the following command:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

### Step 2 - Install Homebrew g++

Run the following command to install the Homebrew g++ version. Note that this may take a while (it took around 30 minutes on our test machine). Note that the `--without-multilib` flag is important: it will practically enable OpenMP for this compiler.

    brew reinstall gcc --without-multilib

This will install the Homebrew g++ version 5.3.0, which can be found here:

    /usr/local/bin/g++-5

If you try this at a much later time of this writing, the g++ version number will probably be different.

### Step 2 - Install Required Libraries

You need two libraries,  zlib and OpenSSL. Simply run

    brew install lzlib
    brew install openssl


<a name=build-test />
# Test If It Works


[zlib-link]: http://www.zlib.net/
[openssl-link]: https://www.openssl.org/
[openmp-link]: http://openmp.org/
[homebrew]: http://brew.sh/