_You can simply download the compiled version of any piece in this repository from https://nun-singet-und-seid-froh.info. So, compiling the edition on your own is not necessary in most cases. Normally, you would want to compile the edition on your own only if you have changed something. If this is because you found an erratum in the edition, or want to improve something, we will be very happy if you share the improvement and create a pull request._

We have bundled the dependencies of the edition in a docker container. However you can install the dependencies separately, it might be most convenient to use the docker container:

## Prerequisites
You need the following programmes:

1. __git__ 
    + _linux_: `sudo apt-get install git`
    + _mac_: through Homebrew: `brew install git`
    + _windows_: https://gitforwindows.org/
2. __make__
    + _linux_: `sudo apt-get install build-essential`
    + _mac_: through Homebrew: `brew install make`
    + _windows_: http://gnuwin32.sourceforge.net/packages/make.htm
3. __docker__
    + _linux_: `sudo apt-get install docker`
    + _mac_: https://docs.docker.com/docker-for-mac/ 
    + _windows_: https://docs.docker.com/docker-for-windows/ 
  
## Compile

### Whole Edition
Having the above prerequisites installed, you can fetch and compile the whole repository by typing the following in a terminal:

```
git clone git@github.com:nun-singet-und-seid-froh/nun-singet-und-seid-froh.git
cd nun-singet-und-seid-froh/scores
make
```

### Single Pieces

If you want to compile only a certain piece, go into the directory of that piece and run `make` from there, for example:

```
cd scores/Es_kommt_ein_Schiff,_geladen/Es_kommt_ein_Schiff,_geladen(Reger,_Max)
make
```