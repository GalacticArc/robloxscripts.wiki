# DISCLAIMER

I take no responsibility for any issues this module causes. The code is public, you have full access to everything this module does and uses for data.

This module is **NOT** a replacement for the regular Roblox filter, this runs before the official Roblox one, so don't think this is a replacement. In fact, that's against their ToS to remove their filter. This is entirely just to help your game against the scams, and improve your players experience.

# Getting started

The filter is unofficial filter to help combat against spam. its fairly simple, and this will guide you how to create rules and custom lists. The idea of it is that spammers will keep changing their spam, so we should keep changing our filters to account for that using community ran filters.

### Installing the filter module

This is easy! All you need to do is create a folder called "ChatModules" (If there isn't one already), under the "Chat" service on studio, create a new ModuleScript instance, and paste the code from the file below

Example:

![](https://i.imgur.com/nF2DavC.png)

A simple word replacement is as simple as
{ text = "oof" }


### Creating rules

It will replace any sentence with "oof" with hashtags
For example:
> "Hello, i love the oof sound!"

Will turn into 

> "Hello, i love the ### sound!"

# Example file

The example below has 2 rules for a blacklist you can use as a reference

https://github.com/GalacticArc/robloxscripts/blob/master/example-blacklist.json