**1. Install the required software**

The following command will install Git, CMake, a compiler and the libraries used by Ruby Login Server.

Git will be used to download the source code, and CMake will be used to generate the build files.

```bash
$ sudo apt-get install git cmake build-essential libmysqlclient-dev libboost-system-dev libboost-iostreams-dev libboost-log-dev libcrypto++-dev libyaml-cpp-dev
```

**2. Download the source code**

```bash
$ git clone --recursive https://github.com/therubyproject/rubylogin.git
```

**3. Generate the build files**

```bash
$ cd rubylogin
$ mkdir build && cd build
$ cmake ..
```

**4. Build**

```bash
$ make
```