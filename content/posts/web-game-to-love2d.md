+++
title = "From ExcaliburJs to Love2D"
date = 2025-10-28T22:41:00-05:00
description = "While searching for a way to make games for muOS for RG35xx h, I ended up using Love2D"
+++

Hello! I have a new update today after like... Three months? Oh well.

Last post, when talking about [Mento Rin Editor](@/projects/mento-rin-editor.md#what-s-next) I mentioned that I was preparing a project to help my brother get some practice. While there was an agreement, I was not able to find a lawyer under the allocated budget for the project, so, unfortunately, I had to cancel that.

I advanced a little with the web cart mini games, but I was growing frustrated with the experience.

## Scrolling the tiles, but not the camera

Most engines and frameworks I tried, are batteries included for modern games development. Surprisingly, making a retro style game is harder than expected. From using low resolution, to pixel bleeding, to big classes or features that I won't be using.

One frustrating aspect I found, when using ExcaliburJS, was trying to move a tilemap, or to be precise, an infinite scrolling background. If using a tilemap, there's no simple way for scrolling all of it in one go. We have to scroll each layer. Perhaps using a custom plugin to implement the needed rendering was the way to go, but I was done by that point. _I wasn't having FUN_ making the games. I was just dreading going to program that.

## muOS and the RG35xx h

A few months back, I finally decided to get a gaming handheld. The one I choose was the [Anbernic RG35xx h](https://handhelds.wiki/Anbernic_RG35XX_H). After wiping out the included SDCard, I installed [muOS](https://muos.dev) and some games I own, through PortMaster, and some alternate versions of the games I have in Steam but that they didn't have a port (Like the games from Collections of retro games). I tested it, and I enjoyed it way more than my Nintendo 3DS.

## Getting a custom game to run

After a while, I checked how muOS was running application. Did a quick SDL2 test. I cross-compiled a sample program using Docker and Void Linux and I was able to get something in the script through application and a muos launch script. That was progress.

After that, I tested other libraries. The one I spent the most trying to get running was [Raylib](https://www.raylib.com/) as it has all the minimum stuff required to get something in the screen, but I was not able to get a successfully running build. I was able to compile the DRM version, but the SDL backend one for Linux Desktop didn't work. I think the issue was because I was using Ubuntu to cross-compile instead of using Raspbian. Anyways, I stopped trying that and decided to bite the bullet and turned to try [Love2D](https://love2d.org)

## Prototyping with Love2D

After a quick base example with Love2D, I got something up and running on muOS (which, btw, uses a framebuffer GLES renderer, that's why the DRM build didn't work). At first, I was not able to use the muOS-Keys SDL mappings so it was recognized as a Gamepad for Love2D, but after manually loading the Environment Variable with muOS-Keys bindings as the Gamepad Settings, I was able to get that up and running and ready to work.

I quickly was able to do a simple infinite scrolling tilemap, add a basic player controlled ship, and a static animated enemy. I ported the shoot code from the ExcaliburJS prototype and I was up and running with it!

## Now I get why it is called Love2D

It has been a joy to use, and more importantly, _I'm having FUN_ using it to make simple retro-styled games. It has enough basic functions so I can do the return to roots I mentioned like two and a half years ago. I'm relearning to make games, and perhaps I would be able to join a GameJam in the near future.

While I lost the ability to make a web build, I'm able to run the prototype in muOS. I learned a little more of PortMaster, so I will be able to run it through PortMaster instead of the Application Launcher.

I'm still far from completed the seven mini-games I set out to do. I have advanced with the first one, implementing a button mapping for it (although, without an UI to change the bindings) and I got collisions working too (not using the including physics).

## Next Steps

Next, I will be porting the movement patterns I have in the ExcaliburJS prototype and with them, I can code the enemies the player must face in this first game. After that will be a couple of bosses, the UI, sounds and music. I expect not taking too long to finish the first of the seven games. So far, progress is going well. Wish me luck!

Until next time. Take care. Stay Hydrated and Healthy
