## Binary installation

The authoritative source is [R Installation and Administration manual](http://cran.r-project.org/doc/manuals/r-release/R-admin.html).

R installation is straightforward. Binaries [are available](http://www.r-project.org/) for the respective operating systems. Several GNU/Linux systems provide packages for R and its packages; it is even possible to add specific CRAN apt sources for [debian](http://cran.r-project.org/bin/linux/debian/) and [ubuntu](http://cran.r-project.org/bin/linux/ubuntu/).

## Installing from source

On a debian-based system, the following will install all dependencies:

```
sudo apt-get install \
  build-essential gfortran f2c libpng12-dev libjpeg62-dev \
  liblapack-dev libblas-dev libatlas-base-dev libreadline6-dev \
  libx11-dev texinfo texlive texlive-latex-extra \
  tcl8.5-dev tk8.5-dev libcairo2-dev libxt-dev libxt6 ttf-inconsolata
```

(Note that some of these might not be strictly needed)

The latest sources can be downloaded from [ftp://ftp.stat.math.ethz.ch/Software/R](ftp://ftp.stat.math.ethz.ch/Software/R). 
To automate installation, one could 

``` sh
## getting the latest R-devel src
rtgz=R-patched.tar.bz2
rsrc=R-patched
rm -f $rtgz
wget ftp://ftp.stat.math.ethz.ch/Software/R/$rtgz
rm -rf $rsrc

## installation
tar xjf $rtgz
cd $rsrc
```

Then, the following `configure` and `make` command will install R in the default location, 
i.e `/usr/local/bin`, `/usr/local/lib`, ... which can be changes with `./configure --prefix=/path/to/R/`.

``` sh
./configure --with-jpeglib --with-libpng --with-lapack --with-blas --with-tcltk --with-recommended-packages --enable-R-profiling --enable-memory-profiling --with-cairo  --enable-R-shlib  --enable-R-static-lib
make
make check-devel
make dvi pdf info
sudo make install
sudo make install-dvi install-pdf install-info
```
More details can be found with `./configure --help` and the 
[R Installation and Administration](http://cran.us.r-project.org/doc/manuals/R-admin.html) manual.


For windows, see the [the Windows toolset](http://cran.r-project.org/doc/manuals/R-admin.html#The-Windows-toolset) 
page and [Rtools](http://cran.r-project.org/bin/windows/Rtools/) pages for details.