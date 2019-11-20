# Installing woolz

directory structure:
```
/data0/MouseAtlas/build
/data0/MouseAtlas/src
```

in *src* run:
```
git clone https://github.com/ma-tech/Woolz.git
git clone https://github.com/ma-tech/External.git
git clone https://github.com/ma-tech/WlzIIPSrv.git
```

according to Woolz/build.sh, woolz requires (from External):
jpeg
tiff
nifti

add to .profile (or .bash_profile):
```
export MA=/data0/MouseAtlas/build/
export LD_LIBRARY_PATH="$MA"/lib:$LD_LIBRARY_PATH
```

change into `src/External/jpeg`
then run:
```
tar -zxvf libjpeg-turbo-1.4.2.tar.gz
cd libjpeg-turbo-1.4.2/
autoreconf -fi
./configure --prefix $MA --disable-shared --enable-static --with-pic
make -j 8
make install
```

change into `src/External/tiff`
then run:
```
tar -zxvf tiff-4.0.3.tar.gz
cd tiff-4.0.3/
```
DO NOT: autoreconf -fi!
Instead:
```
./configure --prefix=$MA --disable-shared --enable-static --with-pic --with-jpeg-include-dir=$MA/include --with-jpeg-lib-dir==$MA/lib
make -j 8
make install
```

change into `src/External/nifti`
then run:
```
tar zxvf nifticlib-2.0.0.tar.gz
cd nifticlib-2.0.0/
cmake -i
```

set the following values, leaving the rest as default:
```
CMAKE_BUILD_TYPE = Release
CMAKE_INSTALL_PREFIX = /data0/MouseAtlas/build
```

then:
```
make -j 8
make install
```

change into `MouseAtlas/build/include`
then run:
```
ln -s nifti/*.h .
```

change into `src/Woolz`
then run: 
```
cp build.sh mybuild.sh
```
change value of MA that is exported
remove `—enable-test` from configure line
then run:
```
./mybuild.sh
make -j 8
make install
```

NOTE: if you get an error like: `/usr/bin/ld: cannot find -lfl` this means you need to *install flex-devel*

NOTE: if you get an error like:  `please use m4_pattern_allow` this means you need to run `libtoolize —-force` before the mybuild.sh (or perhaps mkdir m4)

NOTE: if that fails, perhaps with an error about a `missing install.sh`, try: `libtoolize --force ; autoreconf -fi`



# Install WlzIIPServer

change into `src/External/fcgi`
then run:
```
tar -zxf fcgi-2.4.0.tar.gz
patch -p0 < fcgi-2.4.0-patch-01
cd fcgi-2.4.0/
export PATH="$MA"/bin:$PATH
./configure --prefix=$MA
make -j 8
make install
```
NOTE: if you get an error like: `/usr/bin/ld: cannot find -lfcgi`
then run:
```
mkdir -p $MA/lib/.libs
cp /data0/MouseAtlas/src/External/Fcgi/fcgi-2.4.0/libfcgi/.libs/* /data0/MouseAtlas/build/lib/.libs
cd $MA/lib/
ln -s ./libs/* .
```
finally, rerun configure, make, make install

NOTE: when that failed I tried:
```
cd  /data0/MouseAtlas/build/lib/
rm -rf .lib
```
i then deleted all the flashing red files. then:
```
cp -r  /data0/MouseAtlas/src/External/Fcgi/fcgi-2.4.0/libfcgi/.libs/* .
ls -l
```
then deleted the two files flashing red and continued:
```
rm libfcgi.la
rm libfcgi++.la
cd /data0/MouseAtlas/src/External/Fcgi/fcgi-2.4.0/
make clean
./configure --prefix=$MA
make -j 8
```
when this complained about a process not being finished i did the following:
```
make -j 8
make install
```

change into `src/External/Log4Cpp`
then run:
```
tar -zxf log4cpp-1.0.tar.gz
patch -p0 < log4cpp-1.0.patch
cd log4cpp-1.0
./configure --prefix $MA --disable-shared --enable-static --with-pic
make -j 8
make install
```

NOTE: if you get an error like `make[1]: *** [PatternLayout.lo] Error 1 :`
then goto line 373 in `src/PatternLayout.cpp` and change the line:
```
component = new FormatModifierComponent(component, std::abs(minWidth), maxWidth, minWidth < 0);
```
to
```
component = new FormatModifierComponent(component, std::abs((double) minWidth), maxWidth, minWidth < 0);
```
finally, run make, make install

change into `src/WlzIIPServer`
if you run into github pull issues:
```
git stash
git pull
```
once git issues resolved, run:
```
autoreconf -fi
export CFLAGS='-O3 -mfpmath=sse'
export CXXFLAGS='-O3 -mfpmath=sse'
./configure --with-fcgi-incl=$MA/include --with-fcgi-lib=$MA/lib --with-nifti-incl=$MA/include --with-nifti-lib=$MA/lib --with-log4cpp-incl=$MA/include --with-log4cpp-lib=$MA/lib --with-wlz-incl=$MA/include --with-wlz-lib=$MA/lib --with-jpeg-includes=$MA/include --with-jpeg-libraries=$MA/lib --enable-openmp
make -j 8
make install
```



## run wlziipserver
put the following into a sh file and run:
```
# iip server
WLZIIPSRV=/data0/MouseAtlas/src/WlzIIPSrv/src/wlziipsrv.fcgi
WLZIIPSRVNAME=wlziipsrv
WLZIIPPORT=55010
export LOGFILE=$HOME/logs/iip_logs/"$WLZIIPSRVNAME".log
export LOGLEVEL="INFO"
export FILESYSTEM_PREFIX=/
export MAX_IMAGE_CACHE_SIZE=1000
export MAX_WLZOBJ_CACHE_COUNT=1000
export MAX_WLZOBJ_CACHE_SIZE=8000
export WLZ_TILE_HEIGHT=256
export WLZ_TILE_WIDTH=256
export COMPLEX_SELECTION=2
$WLZIIPSRV --port $WLZIIPPORT &
```

i run this via cron: `@reboot /data0/cron/startIIP.sh 

install nginx

copy the wlz files into nginx public folder 
`/data0/local/nginx/html`


### build nginx from source

create a new empty directory in which to install nginx & create symbolic link to that directory (should not be the directory you unzip the src into)
```
./configure  --with-http_ssl_module --prefix=/data0/local/nginx
```
Originally used this, but it doesn't seem to work now: 
```
./configure --sbin-path=/data0/local/nginx --conf-path=/data0/local/nginx --with-http_ssl_module --prefix=/data0/local/nginx
```
after that run:
```
make -j 8 
make install
```
there will be no site-enabled or sites-allowed… just proceed to edit nginx/conf/nginx.conf
to start run: ./data0/local/nginx/sbin/nginx &

## setup nginx
add to `/data0/local/nginx/conf/nginx.conf`:
```
 location /wlziip {
       include /etc/nginx/fastcgi_params; #or whatever you named it
       fastcgi_pass  127.0.0.1:55010;
 }
```
reboot the server







# List of packages to install before it can compile

* git
* build-essential
* bison-devel
* bson-devel
* flex-devel
* flex
* flex-devel
* vim
* autoreconf
* autoconf
* libtool
* nasm
* cmake
* zlib1g-dev 
* bison
* libjpeg62-dev
* libtiff-dev
* libpng-dev

