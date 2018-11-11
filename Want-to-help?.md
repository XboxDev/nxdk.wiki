nxdk stills needs a lot of love and if you want to contribute there are some points which need attention.

[Please look at our existing issues, feature requests and bug reports](https://github.com/XboxDev/nxdk/issues).<br>
[You can also help us by reviewing open Pull Requests](https://github.com/XboxDev/nxdk/pulls).

---

**Further tasks which should be addressed:**

* Promote the README or wiki exclusively, and avoid redundant of information.
* The Makefiles are quite bad; standardizing it and adding support for CMake would be great.
* Network via lwip is working, but it doesn't load any network-config (but already supports DHCP) and performance is rather poor.
* There's also a rudimentary USB driver. It has an abstract gamepad driver / API. Having a libusb frontend would be very beneficial and allow for a large number of applications + we could address bugs in the gamepad driver more easily.
* Write more documentation and information about nxdk on this wiki.
* [Move each task on this list to GitHub issues instead](https://github.com/XboxDev/nxdk/issues/new).