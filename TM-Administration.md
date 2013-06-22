## Repository aggregation using `git-subtree`

### Add a repository to TM

``` sh
git subtree add -P _S4-tutorial git@github.com:lgatto/S4-tutorial.git master
```

### Installation

`git-subtree` is available in `git` version 1.8.3 (possibly 1.8.2, not 1.8.1). To install `git-subtree`, download the latest git source code and proceed as described in the [INSTALL](https://github.com/git/git/blob/master/contrib/subtree/INSTALL) file. 

### Reference

See the https://github.com/git/git/blob/master/contrib/subtree/ repo for details and in particular the [git-subtree.txt](https://github.com/git/git/blob/master/contrib/subtree/git-subtree.txt) file.