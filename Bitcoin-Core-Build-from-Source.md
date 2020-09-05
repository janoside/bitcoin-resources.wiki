### Build Bitcoin Core from Source

1. Before compiling Bitcoin Core, you'll need to install Berkeley DB 4.8:

       wget http://download.oracle.com/berkeley-db/db-4.8.30.zip
       unzip db-4.8.30.zip
       cd db-4.8.30
       cd build_unix/
       ../dist/configure --prefix=/usr/local --enable-cxx
       make
       make install
    
2. [Compile Bitcoin Core](https://bitzuma.com/posts/compile-bitcoin-core-from-source-on-ubuntu/)