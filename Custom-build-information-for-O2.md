# Custom build information for O2
* [Standard O2 installation](#standard-o2-installation)  
* [Custom O2 installation](#custom-o2-installation)  
* [Setting up a development version of O2](#setting-up-a-development-version-of-o2)  

All ALICE software packages can now be built using the **alibuild** script package ([alisw.github.io/alibuild](https://alisw.github.io/alibuild/)). The actual information what should be built and how is specified in so called recipes in the repository [alidist](https://github.com/alisw/alidist).

### Standard O2 installation
The standard installation comes with a lot of packages, read below if you want to install a reduced set.

#### Preparation
Make your local software folder, all command sequences expect that your current working directory is this local folder.

The official way to install the `alibuild` package is using `pip` which will install it in the system if the recommended command is used `pip install alibuild`  
Alternatively one can check out directly the package.

    git clone https://github.com/alisw/alibuild

Fetch a local clone of the alidist recipes. The repository contains different setups in separate branches. For O2 use branch **IB/v5-08/o2**

    git clone https://github.com/alisw/alidist
    cd alidist
    git checkout IB/v5-08/o2
    cd ..

Now the build process can be started. The default setup has a lot of dependencies since AliRoot is fully installed and a number of other packages. AliRoot, FairRoot and O2 are compiled with ROOT v6.06.04. **Note** the full installation needs close to 20 GB and ROOT 6 compilation needs temporarily about 12 GB to compile the LLVM interpreter. Lets hope that this will improve at some point.

    alibuild/aliBuild build O2

### Custom O2 installation
A *development* recipe can be found in this repository.

    cd alidist
    git remote add matthiasrichter https://github.com/matthiasrichter/alidist
    git remote update matthiasrichter
    git branch --track DevelopmentBuild/o2-minimal matthiasrichter/DevelopmentBuild/o2-minimal
    git checkout DevelopmentBuild/o2-minimal
    cd ..

Build process is now the same as in the standard installation. Once the remote repository and the remote tracking branch is set up, one can switch arbitrarily between the different branches using `git checkout branchname`.

### Setting up a development version of O2
The code base can be cloned directly from the local alibuild mirror. In order to receive updates directly, the remote url is adjusted to the remote repository. An additional fork can be added

    git clone -s sw/MIRROR/o2 O2
    git remote set-url origin https://github.com/AliceO2Group/AliceO2
    git remote add choose_name_of_the_fork url_of_the_fork # https://github.com/myfork/AliceO2
