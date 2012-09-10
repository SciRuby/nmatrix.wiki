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

### Lion 10.7.4 and Xcode 4.3.2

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

#### Compile NMatrix

```bash
export C_INCLUDE_PATH=/System/Library/Frameworks/Accelerate.framework/Versions/Current/Frameworks/vecLib.framework/Versions/Current/Headers/
export CPLUS_INCLUDE_PATH=/System/Library/Frameworks/Accelerate.framework/Versions/Current/Frameworks/vecLib.framework/Versions/Current/Headers/

git clone https://github.com/SciRuby/nmatrix.git
cd nmatrix
bundle
bundle exec rake compile
bundle exec rake repackage
gem install pkg/nmatrix-0.0.2.gem
```