In this article, we describe how to build libtorrent on different platforms

# Windows
## Boost
1. Download the source code from http://www.boost.org/users/download/
2. Extract  in ```C:\Program files\Boost```
3. Run command line **as administrator**
4. In the command line run
```
cd C:\Program files\Boost\boost_A_B_C
bootstrap.bat
b2 variant=release address-model=64 link=static,shared
```
Here boost_A_B_C is the downloaded version of Boost (e.g. `boost_1_77_0`).

5. Add the following paths to `PATH`:
```
C:\Program Files\Boost\boost_A_B_C
C:\Program Files\Boost\boost_A_B_C\stage\lib
```
6. Create the ```BOOST_BUILD_PATH``` environment variable with the value `C:\Program Files\Boost\boost_A_B_C`

## openSSL
7. Download [openSSL](https://slproweb.com/products/Win32OpenSSL.html) (NOT Light version) and install it

## Libtorrent
8. Clone [libtorrent](https://github.com/arvidn/libtorrent/tree/master) with its submodules (use ```git clone --recurse-submodules link_to_git```)
9. Run command line **as administrator**
10. In the command line run
```
cd PATH_TO_LIBTORRENT\bindings\python
python setup.py build
python setup.py install
```
Here _PATH_TO_LIBTORRENT_ is the folder in which you have cloned libtorrent
