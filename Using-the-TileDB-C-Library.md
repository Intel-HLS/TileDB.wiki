Here you can learn how to use the TileDB C Library when writing your own programs.

First, build the TileDB library as described in the [Bui]

Let's create a simple C++ program, called `my_program.cc`

    #include <tiledb/c_api.h>
  2 #include <cstdio>
  3 
  4 int main () {
  5   // Initialize TileDB context
  6   TileDB_CTX* tiledb_ctx;
  7   tiledb_ctx_init(&tiledb_ctx, NULL);
  8 
  9   // Print version
 10   printf("TileDB version: %s\n", TILEDB_VERSION);
 11 
 12   // Finalize TileDB context
 13   tiledb_ctx_finalize(tiledb_ctx);
 14 
 15   return 0;
 16 }
