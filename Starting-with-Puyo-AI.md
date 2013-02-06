# Prepare develop environment
Install following tools.
* cmake
* GNU make (on MacOSX / Linux / cygwin)
* Visual Studio (on Windows)

Following tools are optional.
* [gflags](https://code.google.com/p/gflags/)
* [glog](https://code.google.com/p/google-glog/)
* [gtest](https://code.google.com/p/googletest/)

# How to build
Generate make files using `cmake` command, and `make`.
```
$ cmake .
$ make
```

# How to run
Run duel server with passing two CPUs as arguments.
```
$ ./duel/duel cpu/sample/run.sh cpu/sample/run.sh
```

