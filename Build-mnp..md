# How to build mnp

'libcurl' is required to build mnp. `apt-get install libcurl4` and `sudo apt install libcurl4-openssl-dev` 
'cmake' is required to build mnp. `apt-get install libcurl4`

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

