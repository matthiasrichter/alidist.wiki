## Custom build information for O2
All ALICE software packages can now be built using the **alibuild** script package. The actual information what should 
be built and how is specified in so called recipes in the repository **alidist**.

### Standard O2 installation

    pip install alibuild
or you can check out directly the package.

    git clone https://github.com/alisw/alibuild

Fetch a local clone of the alidist recipes. The repository contains different setups in separate branches. For O2 use branch **IB/v5-08/o2**

    git clone https://github.com/alisw/alidist
    cd alidist
    git checkout IB/v5-08/o2
    cd ..

Now the build process can be started. The default setup has a lot of dependencies since AliRoot is fully installed and a number of other packages. AliRoot, FairRoot and O2 are compiled with ROOT v6.06.04. **Note** the full installation needs close to 20 GB and ROOT 6 compilation needs temporarily about 12 GB to compile the LLVM interpreter. Lets hope that this will improve at some point.

### Custom O2 installation
A *development* recipe can be found in this repository.