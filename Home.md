This shows how to setup the buildsystem for an Coolstream Trinity (HD2),
other Coolstream Hardware should work the same way with small changes in the conf.

The hostsystem i use at this time is Ubuntu 15.10

* Install needed packages

`sudo apt-get install git make gcc g++ diffstat texinfo chrpath libsdl-dev`

* Create folder for buildsystem

`mkdir yocto`

* Clone poky project into the buildsystem folder

`cd yocto`

`git clone -b rocko git://git.yoctoproject.org/poky`

* Clone meta layer for neutrino and coolstream into the poky folder

`cd poky`

`git clone https://github.com/neutrino-hd/meta-coolstream.git`

`git clone https://github.com/neutrino-hd/meta-neutrino.git`

* We set the config example to an export variable

`export TEMPLATECONF=meta-hd51/example`

* Now we create the folder "build-hd2" with a shellscript (the script jumps automatic into the folder)

`. ./oe-init-build-env build-hd51`

* We have to adjust the config for your Coolstream and wishes 

`gedit conf/local.conf`

* After that you we can build the Image with

`bitbake neutrino-image`

We can find the final image in tmp/deploy/images/hd51

