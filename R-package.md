The relevant master reference for R installation is the 
[R Installation and Administration](http://cran.r-project.org/doc/manuals/r-release/R-admin.html) 
guide. 

In addition to R, a few additional requirements must be met for a smooth package development experience. 
A functional TeX suite must be available, including several extra TeX packages and the inconsolata fonts.
These dependencies will most likely be handled by the OS package manager when used to install R. 

If `C/C++` code is to be included in the package, a compiler is needed. 
See the dedicated [`C/C++` page](https://github.com/lgatto/TeachingMaterial/wiki/R-and-C-code) page for details.

On **Windows**, [Rtools](http://cran.r-project.org/bin/windows/Rtools/), which includes the above, must be installed. Two blog posts, by [Steven Mosher](http://stevemosher.wordpress.com/ten-steps-to-building-an-r-package-under-windows/) and [Rob Hyn­d­man](http://robjhyndman.com/hyndsight/building-r-packages-for-windows/), are very helpful Windows specific step-by-step resources.