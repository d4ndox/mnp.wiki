# How to build mnp

'libcurl' and cmake is required to build mnp. 

```bash
sudo apt-get install libcurl4
sudo apt-get install libcurl4-openssl-dev
sudo apt-get install cmake
```

```bash
$ cd mnp
$ mkdir build
$ cd build
$ cmake -DCMAKE_BUILD_TYPE=Release ../
$ make
$ sudo make install
```

# Verify

gpg_key : https://github.com/d4ndox/mnp/blob/master/doc/d4ndo%40proton.me.pub

*Please also help audit the source code.*

