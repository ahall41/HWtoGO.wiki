HWtoGO is a set of scripts enabling a Hauptwerk (HW) XML Organ Definition File (ODF) to be transformed into one for GrandOrgue (GO).

The scripts are all within the folder Organs, with (usually) one PHP file per sample set. Each script needs to be tailored to the individual organ on question, as 
* The HW XML is not well documented
* Some information is usually missing (or maybe can't be found easily)

If you wish to run the scripts yourself, they assume that each sample set is in its own folder under {HOME}/GrandOrgue/Organs (where {HOME} is your home directory) - change the ROOT constant as appropriate. 

There are some potentially useful folders:
* GOClasses: contains classes for creating the GO ODF, with one class representing each potential GO object
* HWClasses: contains classes for reading HW data.

One day I might get round to documenting all of this (and maybe adding in a few things I found on the way). Meanwhile here are some documents I wrote earlier (which may not be up to date!):
* [Hautpwerk to Grandorgue](https://docs.google.com/document/d/1CzquIQPMDtnSwdi6K4Dj2IFDkYmKwNw12Q0YLBPnRdw/edit?usp=sharing)
* [Hauptwerk Configuration File Decoded](https://docs.google.com/document/d/1FnRYzV56y8Q2hIhYvTHWCTc1xeq5ENzTMH13_Kv_BAw/edit?usp=sharing)

