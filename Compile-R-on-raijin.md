http://pj.freefaculty.org/blog/?p=315

module load gcc/4.9.2

cd ~/src
 wget http://zlib.net/zlib-1.2.8.tar.gz
 tar xzvf zlib-1.2.8.tar.gz
 cd zlib-1.2.8
 ./configure --prefix=$HOME/packages
make
make install

export PATH=$HOME/packages/bin:$PATH
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$LD_LIBRARY_PATH
export CFLAGS=”-I$HOME/packages/include”
export LDFLAGS=”-L$HOME/packages/lib”