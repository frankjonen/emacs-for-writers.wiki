***

> **Update on next release**
>
> The next release, *Cronus* slated for v1.5 won't happen. 
>
> **Why?** I moved from `Spacemacs` to `Doom` and don't have Spacemacs installed anymore for testing.
>
> Yesterday I started working on v2.0, *Deimos*. Named both after the events of this year in my personal life and the general 2020-ness we all experienced. 
>
> 2.0 will be focused on Doom but should be portable to Spacemacs quite easily. Doom's `config.el` has easy hooks to load `.doom.d` relative config files. *Deimos* will be a single file to be referenced from there. I wanted to set it up like that for a while and with the `.doom.d` setup it all just fell into place for me.
>
> **Another change:** I have a Linux laptop now (Pop! OS) so there'll be more focus on getting it right on Linux as well as macOS. Especially when it comes to an installation procedure.


***

<p style="text-align:center !important">— ### —</p>

***


I didn't want to do big updates but rather do lots of small ones, but here we are. I needed these tools, so here they come. This is what's coming in the next update. I'm doing cleanup on all the parts right now. When I'm doing these for myself I don't have a lot of time to make them nice, they just have to work and produce the right results.

**This update is more geared towards game conception and multi-part story development.**

***

## Installer
I found a good workaround to address the problem with 3rd party licenses (fonts in this case). Both installers are done. One for tech literate users who may want to read through and customise things and one for the average desktop user who just wants to click on something and doesn't really care what happens in the background. That installer is fully transparent as well though. No opaque macOS binary installer, just a set of scripts anyone can read through.

***

## Pathways
> Play the entire game before a single line of code is written or asset is created.
This methodology is so crucial to me that I'm committing time to learn about creating navigation controls for it for future versions.

In this version I'm using `org-mode` anchors and named elements to jump from *action* to *result* like a player would during the game. 

### Linear Decisions
Most games are 100% linear decision driven. A set of single decision paths that lead to a plethora of outcomes. Like a *Choose Your Own Adventure* book. These directly map to the anchor principle of `org-mode`. It turned out perfect for that.

### Compound Decisions
A set of linear decisions linked together. If *A*, *B*, and *C* are linked and all are positive, it can be treated as a linear decision. Easy. We just use an anchor. If one or more of them is negative, it creates exponential events that cascade through our decision path. This will be interesting to solve. Right now, because I don't have a lot of time to think this through properly, I'm just writing each outcome as if they were single events. If you have an idea to solve this in a more elegant way, file an issue up 👉 [here](https://github.com/frankjonen/emacs-for-writers/issues).

***

## Action and Dialogue
I pushed this forward because I needed it. Still needs some polish to be more accessible but right now it just works. It's `fountain-mode` right within the main outline. Screenplay parts, correctly formatted and mixed in with our regular outline tree elements. It's pretty damn cool and another example of the whole dancing on the shoulders of giants approach. Adding it was easy, now making it nice is a bit of work.

*** 

## Examples folder
This time it's more necessary than before to show how to work with pathways and screenplay pieces. The big example folder comes later, this is but a start to bring testable examples with each addition.

***

## Mission Control Layouts
The first iteration of a revamped (and more sustainable) layout setup allowing for more variants and flexibility. Instead of auto-selecting the startup document based on a partial name, you now select the document you want to work on, hit the key for the layout you want and it's *go* time!

***

There's still plenty more on the [roadmap](https://github.com/frankjonen/emacs-for-writers/wiki/Roadmap) to come. 