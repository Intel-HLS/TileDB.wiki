Here you can learn how to use the TileDB C Library when writing your own programs.

First, build the TileDB library as described in the [Building TileDB][build-TileDB] section. Next, copy the TileDB header files and TileDB C library as follows (assuming that you built the library in release mode):

    sudo mkdir /usr/include/tiledb
    sudo cp <local TileDB repo path>/core/incude/c_api/* /user/include/tiledb
    sudo cp <local TileDB repo path>/core/release/libtiledb.a /user/lib

Now, let's create a simple C++ program, called `my_program.cc`

    #include <tiledb/c_api.h>
    #include <cstdio>
     
    int main () {
      // Initialize TileDB context
      TileDB_CTX* tiledb_ctx;
      tiledb_ctx_init(&tiledb_ctx, NULL);
 
      // Print version
      printf("TileDB version: %s\n", TILEDB_VERSION);

      // Finalize TileDB context
      tiledb_ctx_finalize(tiledb_ctx);

      return 0;
    }

You can compile this program as follows:

    g++ -c my_program.cc -o my_program.o

You can link the object file, creating the binary program, as follows:

    g++ my_program.o -o my_program -ltiledb -lz -lcrypto -fopenmp

Then run the program:

    ./my_program
    TileDB Version: 0.1

**Note:** The above would work on Linux Ubuntu. For Mac OS X, substitute `g++` with the new g++ compiler installed, e.g., `g++-5` as explained in the [Building TileDB][build-TileDB] section. Moreover you may have to set up the path to the header files of OpenSSL when compiling, e.g., 

    g++-5 INCLUDE_PATHS=-I/usr/local/opt/openssl/include -c my_program.cc -o my_program.o

[build-TileDB]: https://github.com/Intel-HLS/TileDB/wiki/Building-TileDB
