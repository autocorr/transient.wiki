# Home
Welcome to the Transient-VM Wiki.

# Getting Started
Note that the first vagrant provisioning will take some time to download the Linux-image and user-land software.

    $ git clone https://github.com/autocorr/transient
    $ cd transient
    $ vagrant up
    $ vagrant ssh

***

# Project Notes
## Near-term
* Simple build framework using python scripts
* Scripts for important packages like IRAF
* Editors: nano, vim, neovim, emacs, spacemacs
* Pipelines: iraf, sextractor, montage, casa

## Long-term
* Provisioning with Chef or Puppet?
* Tests for build scripts
* Integrated build system with Travis-CI for tests