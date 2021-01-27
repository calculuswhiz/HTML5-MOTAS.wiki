Welcome to the HTML5-MOTAS wiki!

This is where I'll be charting my progress and posting updates on the project.

Any demos will be hosted here on the [github page](https://calculuswhiz.github.io/HTML5-MOTAS/).

## 27 January 2021
Well, the repo has working code now. I've added some OGG renders of the midi tracks for future use. Also, I've added some "remastered" files using a custom soundfont using MuseScore3. It's noticeably missing a few things, though. Maybe I'll get back to it sometime.

## 21 January 2021
- The rat is apparently saying "yes" and "no" when it moves. Cool. Anyway, I got it working.
  - Fun AS2 fact: Dynamic Text box values used to be bound to variables. Nowadays, you give the textbox an instance name and set the `text` property.
- <s>Next, I plan to stop being lazy and clone the repo locally in order to manage it, so the actual repo should get an update soon! Yay!</s> Never mind, that was easy.

## 19 January 2021
- Floor logic works, and the rat puzzle works!
- Also, the JPEXS decompiler just got an update that seems to fix the issue with the variables getting dropped!
- Last touch is that I have to get the rat to rotate and "talk". Once that's done, I'm off to work on the demo page.

## 17 January 2021
- Floor logic recoded. To give some context to what I have to deal with, the floor actions were decompiled as:
```js
if(name_3 eq "1")
{
	stop();
}
else if(name_3 eq "2")
{
	stop();
}
else if(name_10 eq "two")
{
	if(name_11 eq "three")
	{
		if(name_12 eq "three")
		{
			if(name_13 eq "two")
			{
				if(name_14 eq "four")
				{
					if(name_15 eq "one")
					{
						if(name_16 eq "one")
						{
							if(name_17 eq "four")
							{
								gotoAndStop("newroute");
								play();
							}
						}
					}
				}
			}
		}
	}
}
```
After translation and refactoring, this becomes:
```js
if (exportRoot.floorSln.every(
	(tileState, i) => exportRoot['floor' + (i + 1)].pos === tileState
))
{
	this.gotoAndPlay('newRoute');
}
else
	this.stop();
```
Gotta love ES6. Will begin testing this next.

## 16 January 2021
- I suspect a lot of the game's variables and symbols were borked by the decompiler. Also, using Strings where Booleans or Numbers should have gone is just such an antipattern, so I've decided to just re-code the game logic myself. I'm working on the diskbox trap logic then the floor puzzle next. Level 3 is much more complex than the two preceding ones...
- Mild setback with losing some progress as I overwrote some initialization scripts on accident. (The Animate action editor makes it very easy to do that.) I'm just about caught back up though. Luckily, I'd published the original scripts before, so there was at least a non-zero checkpoint to return to. Still, very frustrating. Adobe doesn't seem to be interested in improving the UI/UX for the action editor, so I'll just have to keep a spare Sublime Text tab open and use it as a copy buffer. Seriously, the editor has not noticeably improved in any way for the past 5 years at least. I can't believe this dumb thing costs as much as it does.
- Sorry about not updating. Once again, work has picked up a bit. Silver lining here is this stupid Adobe license is costing me 30 bucks a month, so I'm more motivated to get my money's worth from this.
- I have published a GH page (link above). If all goes right, any demos will be hosted there. Nothing important is on there for now, though.

## 04 January 2021
- Made significant progress on level 3.
- Since repeated AS2 translation is tedious, I decided to make a transpiler for it. A bit of a WIP, but hopefully, this should make my future work more efficient.
- Made some custom preloader animations. A preloader is needed because the game relies on the inventory being ready.
- I'm really hoping Jan's coding and flash skills improved over the next few levels as reading the old code and guessing intentions without any comments to read is really quite a bear. (Sorry, Jan. Still love the game!) There are just so much code repetition and odd design choices all over the place.

## 03 January 2021
I worked out some kinks with the new inventory system, and I'm done with the new level 2. Began working on level 3.

No, I've not uploaded any of the re-done levels yet. I'll do that when I've caught up to where I was before. (Make a demo maybe?)

## 01 January 2021
Happy New Year! (Or Happy Holidays if you don't celebrate Gregorian new years.) 

I got the new efficient inventory working with the re-done level 1! I'm a little too busy coding this to make a new demo. I'll try to make one once I'm back on level 3. Also, Firefox is now telling me that I shouldn't be making synchronous AJAX calls anymore, so that'll be fun...

I'll go ahead and release the library code I'm using just in case something happens.

PS- I have become aware of the [Ruffle](https://github.com/ruffle-rs/ruffle) project. It looks super cool, but browsing around on Homestarrunner.com it still appears to be a bit glitchy. I hope it takes off someday, but right now, I don't think I'll be using it.

## 30 December 2020
Ok, interesting discovery made. Turns out `call(_root.textlocked)` (and other similar references to texts) actually refers to a frame label in `mysteryoftimeandspace.fla`. Then the script maps it to a section in the `general_<language>.txt` file. What this means is that I won't have to guess intentions (as much) anymore! Yay!

## 29 December 2020
Hi, yes, I am still working on this. Progress is slow. Flash conversion is not an easy task:
- I basically had to start all over with the FLA files because the original game was English-only. Yes, this is a big deal because instead of being hard-coded into the file, I had to figure out how to load translation files into the game. This isn't trivial in the browser due to CORS restrictions. I got this figured out using a localhost webserver.
- I wanted to re-write the inventory system too. Loading 8 different resource-intensive html pages into `iframes` is just too slow.
- Since it's been a while since I logged into Windows, I keep getting interrupted by updates.
- There are also references to text variables not found in the locale files (those are all named mytxt<number>). I have to figure out what maps to what now, so that's annoying.
- The SWFs are still ActionScript 2. AS2 is total garbage.
- I program for a living also, so I'm usually burned out when I get home. On the side, I also have carpentry/lutherie/music projects I want to get done. Now that things have slowed down a bit for Christmas/New Years, I finally have time to work on this.

At any rate, I seem to have re-coded mystery1 again. Now I have to figure out the new inventory system. Shouldn't be too bad, I figure. My primary motivator is that this dumb Adobe license is costing me 30+ bucks a month. Oh, and Animate *requires* Creative Cloud to be installed. Waste of space, let me tell ya. 

Anyway, enough ranting. Should be able to make decent progress again in the coming days.

## 17 December 2020
- Ugh. Finally found a free moment to work on this again. Time to buy an Adobe license. Let's see if I remember anything!

## 29 July 2020
- Oops! I let time get away from me... Busy with other stuff. Just completed the language loader for different locales.

## 07 July 2020
- I've obtained all the game's SWFs via Reddit. Now I don't have to go hunt them down!

## 05 July 2020
- I have gotten lv2 working! https://youtu.be/REcKwCJa_Wg
- Graphical menu is now working! You can even use the pin on the disk box now!

## 04 July 2020
### Level 1:
- It seems I have a rough port of mystery1.swf! https://youtu.be/75NyVnrxaTY
### Level 2:
- All game logic appears to be functioning as expected. Problem is now with the dynamic menu. (See below)
### Notes: 
- Many objects will probably have different colors than the original game. Unfortunately, my tool set doesn't let me animate stuff with color effects (other than alpha).
- The midi won't loop if you sit there long enough.
- Currently have a rough GUI working using DOM Elements. However, I have run into the wall of menu items being able to interact with each other. I really need to work on that inventory system now. Preferably, it will have the original too.

## 03 July 2020 
- Downloaded game files.
- Converted SWFs to .FLA using FFDec.
- It seems MOTAS was made with AS2... Lovely. This basically means I need to keep the decompiler open because Adobe Animate doesn't recognize certain code attached to buttons.
- The inventory system is a separate SWF. Gonna have to figure that one out...