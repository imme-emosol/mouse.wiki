# Buying 3D-printed parts from us
Not everyone has access to a 3D-printer. [That's why we sell kits with everything you need to build a Ploopy Trackball](https://www.ploopy.co/product/trackball-full-kit-preorder/4). Here's why that's great for you:

- You get all of the 3D-printed parts, guaranteed free of manufacturing defects
- Support material will be broken off for you, so you won't have to worry about breaking your parts while removing supports
- You won't waste time spending hours tweaking settings
- We guarantee it will fit together *perfectly*; buttons won't stick, and will have just the right resistance

Consider it. You're a smartie. You'll get there.

# Printing your own parts
So, you have a printer and want to print your own parts? Great! We don't have specific instructions, since every printer setup is different. All of the STLs are available, and if you need to make tweaks, you can alter the design files.

Here are the settings we use when we print parts. **Note that these settings have only been tested on the Prusa i3 MK2.5S and MK3S.** If you have another printer, you may need to tweak these settings.

- PLA. The geometry of many of the parts is quite complex; trying to use other materials may not result in success.
- 0.20mm layer height. You can go finer than this if you want, but we haven't tested that. Going coarser is not going to work; first, it's going to feel rough on your hand, and second, it won't accurately capture the necessary detail.
- Add supports to all of the pieces, but from the build plate only. They don't need to be everywhere.
- We changed the support material overhang threshold to 35 degrees (with the intention of **reducing** the amount of support material; some slicer programs have inverted settings, i.e. 55 degrees instead of 35, so do what's necessary). Any more support material is wasteful.
- Orient the pieces so that flat sides are on the build plate. Duh.
- We like gyroid for infill pattern, but anything is probably good. Cubic, rectilinear, whatever.
- We use 0.4mm nozzles. We haven't tested other nozzle sizes.

A few tips if you're struggling:

- Don't be a hero and try to print all of the pieces on a single platter. Yes, they might all fit, but if you make a mistake, well, you just wasted 20 hours of print time. (We usually limit platters to around 12 hours.)
- If your prints are separating from the bed, try adjusting the Z-height down, OR increase the build plate temperature by 5 degrees. Either will help promote bed adhesion.