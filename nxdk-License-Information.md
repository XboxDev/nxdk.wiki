Since nxdk is composed of many different parts, not everything is under the same license. This page hopes to provide a brief overview for the current version of nxdk.

**Disclaimer: none of the information on this page may be accurate as the nxdk changes, or if you use an older version of the nxdk. Therefore caution should be taken to see what licenses are in affect for your given version of the nxdk.**

---

**Also see discussion about the accuracy, correctness and nature of this article at https://github.com/XboxDev/nxdk/issues/447.**

---

# Library Folder
## HAL

*(Ongoing effort to change the license of this: https://github.com/XboxDev/nxdk/issues/449)*

* audio.c &rarr; foundation from Cromwell audio driver which is **GPL 2.0**
* audio.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* debug.c &rarr; Base code from OpenXDK therefore **GPL 2.0**
* debug.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* fileio.c &rarr; Base code from OpenXDK therefore **GPL 2.0**
* fileio.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* font_sasteroids2.h &rarr; from svgalib.org
* font_terminal.h &rarr; public domain
* font_unscii_16.h &rarr; public domain
* input.c &rarr; Base code from OpenXDK therefore **GPL 2.0**
* input.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* io.c &rarr; Base code from OpenXDK therefore **GPL 2.0**
* io.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* keyboard.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* led.c &rarr; copyright and related rights waived by Lucas Eriksson via **CC0**
* led.h
* mouse.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* pad.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* video.c &rarr; Base code from OpenXDK therefore **GPL 2.0**
* video.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* xbox.c &rarr; Base code from OpenXDK therefore **GPL 2.0**
* xbox.h &rarr; Base code from OpenXDK therefore **GPL 2.0**

## libcxx 
Under **Apache 2.0**
## libjpg 
Under **IJG License**, **Modified BSD License**, **xlib License**
## libpng 
Under **PNG Reference Library License V2**

## net
### lwip 
Under **BSD License**
### nforceif 
Under **BSD License**
### pktdrv 

*(Ongoing effort to change the license of this: https://github.com/XboxDev/nxdk/issues/317)*

Under **Academic Free License V2** (might include something different, too)

## nxdk 
Under **MIT License** unless otherwise noted

## pbkit

*(Ongoing effort to change the license of this: https://github.com/XboxDev/nxdk/issues/448)*

* nv20_shader.h &rarr; from renouveau (GPL)
* nv_objects.h &rarr; from renouvau (GPL)
* nv_regs.h &rarr; Can't find license information
* outer.h &rarr; based on nv10reg.h and maybe from video.h
* pbkit.c &rarr; **LGPL V2.1** 
* pbkit.h &rarr; **LGPL V2.1**

## pdclib 
Under **CC0**

## sdl
* SDL2 &rarr; **zlib License**
* SDL2_image &rarr; **zlib License** 
* SDL2_ttf &rarr; **zlib License**
* ft2build.h &rarr; **FreeType Project LICENSE**
* ftmodule.h &rarr; **FreeType Project LICENSE**
* ftoption.h &rarr; **FreeType Project LICENSE**

## usb

*(Ongoing effort to replace this: https://github.com/XboxDev/nxdk/issues/438)*

* core &rarr; Base code from OpenXDK therefore **GPL 2.0**
* host &rarr; Base code from OpenXDK therefore **GPL 2.0**
* include &rarr; Base code from OpenXDK therefore **GPL 2.0**
* misc &rarr; Base code from OpenXDK therefore **GPL 2.0**
* sys &rarr; Base code from OpenXDK therefore **GPL 2.0**
* bulk.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* hub.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* ochi.h &rarr; Base code from OpenXDK therefore **GPL 2.0**
* usb_wrapper.h &rarr; Base code from OpenXDK therefore **GPL 2.0**

## winapi 
Under **MIT License** unless otherwise noted

## xboxkrnl
* libxboxkrnl.lib &rarr; **CC0** (Binary output of xboxkrnl.exe.def)
* ntstatus.h &rarr; **CC0**
* xboxdef.h &rarr; **CC0**
* xboxkrnl.exe.def &rarr; **CC0**
* xboxkernl.h &rarr; **CC0**

## xboxrt
* c_runtime &rarr; **BSD-like** and **MIT License**
* libc_extensions &rarr; **MIT** 
* vcruntime &rarr; **MIT** unless otherwise noted

## zlib 
Under **zlib License**