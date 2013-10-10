Installing `R` on a debian-based system is generally just a matter of

``` sh
apt-get install r-base
```

However, to get access to the latest verion of `R` (and packages) using `apt-get`, one needs to add a new software repository to `/etc/apt/sources.list.d`, update the available source lists and proceed with installation. 

See for example [here](http://superuser.com/questions/237247/how-do-i-add-a-apt-get-repository-without-editing-etc-apt-sources-list), [here](https://help.ubuntu.com/community/Repositories/CommandLine) or [here](http://askubuntu.com/questions/197564/how-do-i-add-a-line-to-my-etc-apt-sources-list) to get instructions on how to add such a new repository and the [DEBIAN PACKAGES OF R SOFTWARE](http://cran.r-project.org/bin/linux/debian/) page for the URL of the repo and all the details about the debian R packages.