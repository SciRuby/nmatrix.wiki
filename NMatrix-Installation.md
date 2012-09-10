## Linux

### Ubuntu

#### Verified to work on versions 12.04 (precise)

```bash
sudo apt-get install libatlas-dev libatlas3gf-base
sudo ln -s /usr/lib/libgslcblas.so.0.0.0 /usr/lib/libcblas.so
sudo ln -s /usr/lib/atlas-base/libatlas.so.3gf.0 /usr/lib/libatlas.so
gem install nmatrix
```
[thanks to [Eric MacAdie](http://www.macadie.net/2012/07/31/installing-nmatrix-from-sciruby/)]

## Mac OS X

### Lion 10.7.4

#### Xcode

Download Xcode from the App Store and run Install Xcode. Run Xcode and open its Preferences pane. Go to the Downloads tab and install Command Line Tools.

#### Homebrew

You will need [Homebrew](http://mxcl.github.com/homebrew/). Make sure everything's OK with `brew doctor`.

#### Upgrade GCC

Check your version of GCC:

    gcc -v

If it's less than 4.3, you need to upgrade. First, check the path to the Xcode directory:

    xcode-select -print-path

Check if that directory exists. If not, you will need to run something like:

    sudo xcode-select -switch /Applications/Xcode.app/Contents/Developer

Otherwise, you will see the following error when compiling:

    Error: No developer directory found at /Developer. Run /usr/bin/xcode-select to update the developer directory path.

You can now install a newer GCC:

    brew install https://raw.github.com/Homebrew/homebrew-dupes/master/gcc.rb

`/usr/bin/gcc` and `/usr/bin/g++` should be symlinks. Point them to the newer version:

    sudo ln -nfs /usr/local/bin/gcc-4.7 /usr/bin/gcc
    sudo ln -nfs /usr/local/bin/g++-4.7 /usr/bin/g++

#### Compile NMatrix

Clean up any previous attempts to compile:

    rm -rf tmp

```bash
export C_INCLUDE_PATH=/System/Library/Frameworks/Accelerate.framework/Versions/Current/Frameworks/vecLib.framework/Versions/Current/Headers/
export CPLUS_INCLUDE_PATH=/System/Library/Frameworks/Accelerate.framework/Versions/Current/Frameworks/vecLib.framework/Versions/Current/Headers/

git clone https://github.com/SciRuby/nmatrix.git
cd nmatrix
bundle
bundle exec rake compile
```

This will fail. If you open the Makefile - possibly under `tmp/x86_64-darwin11.4.0/nmatrix/1.9.3/Makefile` - you can try replacing the `CC` and `CXX` values with either `clang` and `clang++` or `gcc-4.7` and `g++-4.7`.