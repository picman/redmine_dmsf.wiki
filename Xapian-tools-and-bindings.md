# How to manually install the latest Xapian tools and bindings from sources

Go to the [Xapian download page](https://xapian.org/download). Check the latest stable sources and then follow the following build and instalation procedure. Replace _1.4.10_ with the latest stable version if needed.

**1. Remove obsolete gem xapian-full-alaveteli**

`sudo gem uninstall xapian-full-alaveteli`

**2. Remove Xapian packeges**

`sudo apt-get remove xapian-omega ruby-xapian`

**3. Install Xapian tools and binding from sources**

dependencies

`sudo apt-get install libmagic-dev build-essential`

_a) Xapian Core_

`wget https://oligarchy.co.uk/xapian/1.4.10/xapian-core-1.4.10.tar.xz`

`tar -xf xapian-core-1.4.10.tar.xz`

`cd xapian-core-1.4.10`

`./configure`

`make`

`sudo make install`

_b) Xapian Omega_

`wget https://oligarchy.co.uk/xapian/1.4.10/xapian-omega-1.4.10.tar.xz`

`tar -xf xapian-omega-1.4.10.tar.xz`

`cd xapian-omega-1.4.10`

`./configure`

`make`

`sudo make install`

_c) Xapian bindings_

`wget https://oligarchy.co.uk/xapian/1.4.10/xapian-bindings-1.4.10.tar.xz`

`tar -xf xapian-bindings-1.4.10.tar.xz`

`cd xapian-bindings-1.4.10`

`./configure`

`make`

`sudo make install`