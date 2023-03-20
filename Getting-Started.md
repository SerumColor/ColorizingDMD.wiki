# Capturing a ROM dump

Before a ROM colorization can begin you need frame dumps of the ROM. This is normally done using the ball scroller and manually playing a game in VPX. Typically you will want to block the ball through's in the VPX game so it does not drain.

## Generating a ROM Dump yourself

The dump files are just huge text files with, for each frame, a timecode followed by hexadecimal numbers representing the number of the color of the pixel in the orange shade.

![scree194](https://user-images.githubusercontent.com/6610039/226224064-4e68a1ca-d56c-4613-8571-cd5335f9a3f0.png)

1. In the directory "VPinMame", to create a directory "dmddump" 
2. Ingame, press F1 and check both "Show DMD Window" and "Use external DMD (dll)". Click "OK" to confirm.
You may have to restart the table to make it work and then everything that is displayed on the DMD is then dumped in a file called "name_of_the_rom.txt" placed in this "dmddump" directory.

What is difficult for a complete colorization is that you must get ALL the frames possible for ALL the situations.
If you restart a table that already has a dump in the "dmddump" directory the new frames will be appened at the end of the file, so the previous content won't be deleted.

But you may cheat: in Visual Pinball, there is a debug mode that you can trigger pressing Esc ingame and clicking on "Debugger/Intera.Ed". Then you check "Ball Control". Now play normally... except that you may control the ball with your mouse and then bring it wherever you want to trigger any event that will be recorded in your dump file!

## Get the ROM dumps from somewhere else

VPUniverse has some ROM dumps available here: [VPUniverse ROM Dumps](https://vpuniverse.com/files/category/94-rom-frame-dumps/)

# Toolbar

# Video Tutorials

- [Introduction to DMD colorization with SERUM](https://www.youtube.com/watch?v=PJWOm6L_Lhc)
- [1 - Create dump file & import it in ColorizingDMD](https://www.youtube.com/watch?v=FEp3y3GlFkg) 
- [2 - EXTRA - Fixed and dynamic content + comparison masks](https://www.youtube.com/watch?v=kUIhbbca99w) 
- [3 - Tools to draw masks & to colorize](https://www.youtube.com/watch?v=TZ_PHG7AgPY) 
- [4 - filtering frames & shape mode](https://www.youtube.com/watch?v=wDLBGetwRxA)
- [5 - color management, palette & sets](https://www.youtube.com/watch?v=-6n6nGLOVm8)
- [6 - fixed and dynamic colorization](https://www.youtube.com/watch?v=lCPKP2OaFO8)
- [7 - gradiant & color rotation](https://www.youtube.com/watch?v=-sdKHHZMvDk)
- [8 - let's colorize a dynamic frame!](https://www.youtube.com/watch?v=ycpR8W81wtI)
- [9 - Advanced - Sprite detection](https://www.youtube.com/watch?v=6Kv8P4iwU0U)
- [10 - Advanced - Multi frame colorization & advanced copy/paste](https://www.youtube.com/watch?v=IGc_IOfT36M)
- [11 - Advanced - SortingCDump](https://www.youtube.com/watch?v=eC-v2WyXsGE&t=199s)

# External Resources

- [Pincab Pasion Colorizing Tutorial](https://www.pincabpassion.net/t15414-comprehensive-tuto-about-colorizingdmd)
- [Discord Channel of Serum](https://discord.gg/aK2dNaB6xR)
