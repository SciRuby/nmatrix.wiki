# Linux

## Ubuntu

#### Verified to work on versions 12.04 (precise)

```bash
sudo apt-get install libatlas-dev libatlas3gf-base
sudo ln -s /usr/lib/libgslcblas.so.0.0.0 /usr/lib/libcblas.so
sudo ln -s /usr/lib/atlas-base/libatlas.so.3gf.0 /usr/lib/libatlas.so
gem install nmatrix
```
[thanks to [Eric MacAdie](http://www.macadie.net/2012/07/31/installing-nmatrix-from-sciruby/)]