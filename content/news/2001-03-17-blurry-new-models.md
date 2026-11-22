+++
title = "Blurry new models?"
date = 2001-03-17T15:23:00+13:00
authors = ["ToiletDuck"]

[taxonomies]
archive = ["2001-03"]
+++

In CS1.1 all the models skins where increased from 128x128 to 512x512 to improve their detail. Unfortunatly Half-Life automatically resizes them to 256x256 unless told otherwise which causes them to be almost as blurry as the old skins. The only videocards which aren't effected by this problem are Nvidia's GeForces which have the maxium size automatically changed to 512x512 by default. Voodoo 1/2/3 owners can also ignore this fix because the maxium texture size they can display is 256x256. All other videocard owners read below to fix this problem:

> open your .../cstrike directory
> open your .../cstrike/autoexec.cfg file in notepad
> if autoexec.cfg does not exist, create one
> put gl_max_size "512" at the top of it (or wherever there's room)
> save and close the file

If your interested in seeing the difference in detail take a look at [this](http://www.cstrike.co.nz/images/news/detail.jpg) picture.
