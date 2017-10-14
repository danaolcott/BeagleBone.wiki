BeagleBoneBlack Projects Wiki!

This repository contains a series of projects aimed at controlling various components of the BeagleBoneBlack through user space programs, loadable kernel modules, and device drivers.  Many of the projects follow along with online resources for developing kernel modules.

The repo is organized as follows:
* cprogs - User space programs built in eclipse using the Windows toolchain for the BeagleBoneBlack.
* lkm - Loadable Kernel Modules.  Modules that do something, anything.  See comments in the myModule.c for details.  Some of these use workqueue for generating timed events, access to hardware io through linux/gpio.h or ioremap, and others.
* devices - Device Drivers.  
* sysfs - Collection of a few components that do something as a system (ie, a button and an LED) using kobject and attributes.  

