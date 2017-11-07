## Setting up

1- Prepare your workspace:

    mkdir my_Edison_Workspace

2- Get this layer:

    git clone git@github.com:htot/meta-intel-edison.git

3- Make things easier with 'make':

    ln -s meta-intel-edison/utils/Makefile.mk Makefile

4- Checkout the version you want to use:

    cd meta-intel-edison

    git checkout dizzy-uptodate

or

    git checkout dizzy-latest

or

    git checkout dizzy-rt

or

    git checkout morty

or

    git checkout pyro64

5- Download all the needed dependencies:

    make setup

**Warning: do not try to build using make image or flash using make flash**

## Cleaning up everything
From time to time bitbake gets mixed on what to build. This happens for instance when you switch branches (from morty to pyro64).

I didn't find a real easy way to clean up everthing with bitbake (i.e. similar to `make clean`). It most cases that won't be needed anyway. What seems to work for now is:

    make clean
    rem -rf bbcache/sstate-cache/*
    make setup

This will delete everything in out, remove the sstate-cache, but keep all the downloaded packages.

## Cleaning up just a single recipy
When working on a recipy (for instance u-boot), bitbake might not detect the change and refuse to rebuild the recipy. In that you can clean the recipy using:

    bitbake -c cleansstate u-boot