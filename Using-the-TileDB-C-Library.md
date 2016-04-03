Here you can learn how to use the TileDB C Library when writing your own programs.

First, build the TileDB library as described in the [Building TileDB][build-TileDB] section. Next, copy the TileDB header files and TileDB C library as follows:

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



[build-TileDB]: https://github.com/Intel-HLS/TileDB/wiki/Building-TileDB
