## Jan 12, 2016
Happy New Years all :tada:!!  The first two updates of the year are from Waitaya (wytesk133). The first fixes a longstanding bug which caused the search UI to render underneath the calendar on iOS devices. The second fix makes it so that all AntPlanner pages load through secure HTTPS, which is a good security practice and prevents information snooping. A big Thanks for Waitaya for these fixes!

~~P.S. There seems to be a bug with the search UI not showing up unless the window is resized to less than 1147 pixels at least on my computer...I'm aware and trying to get to the bottom of this.~~

**EDIT: Fixed it :smile: !**

## Oct 12, 2015
Deployed an update to AntPlanner containing a really useful fix by Van Nguyen (vnguyen94) a few minutes ago - you'll notice that the UI buttons on the top will no longer get hidden when the window is scrunched or when viewing on mobile. Thanks Van!

## Sep 5, 2015
Looks like the WebSoc team changed a few of the links on their website and this required changes in AntPlanner as well. This is now fixed. Big Thanks to SyntaxVoid and wildandfree for notifying me about this breakage! 

Also, thanks to Waitaya (wytesk133) for a patch that addresses a security-related issue which is included in this update!

## Mar 22, 2015
New update is here! Finally got a block of time to work on AntPlanner. Check it out:

* Freshened up the UI so it doesn't look as horrible now
* No more ugly icons, replaced them with buttons that should be more usable and self-explanatory
* Calendar resize works the way it should now and is more user-friendly
* Some code clean-up to make things less confusing for potential contributors (*hint hint*)

## Mar 19, 2015
It's been 2 years since the last update. There's a LOT of things I want to fix. Hiatus is over, I'll be starting work on improving AntPlanner soon.

## Sep 18, 2013
Thanks to Michael Vu, building locations are now displayed in the calendar events. Awesome to see people jumping in! 

## May 20, 2013
Been a while since the last update. I'm excited to announce that later tonight, I'll be pushing an update contributed by Brian Payne that integrates the new [EaterEvals](https://eaterevals.eee.uci.edu) into the search listings page. You'll notice that in the **Instructor** column, professor names will be clickable. Follow through with the click and you'll be taken to the EaterEvals instructor page if the professor is listed on there. Awesomes :cow:.

P.S. There is now an [AUTHORS](https://github.com/gumho/antplanner2/blob/master/AUTHORS) file that lists all contributors to this project.

## November 20, 2012
Great News! AntPlanner has been seeing record traffic levels in the past few days. So many visitors that, alas, my account went over the free quota today. It's kind of a bummer that Google only gives out 1 GB of outgoing bandwidth per day, because it's so easy go over the limits even with a small web application like AntPlanner. At the moment I'm working on some fixes that may help to further reduce AntPlanner resource usage so we don't hit these limits in the future. 

If you'd like to help out, feel free to check out the source code here on GitHub. 

## November 8, 2012
After a re-write, AntPlanner 2 is here! This new release contains some new features and numerous fixes. Also, for any interested developers, the code has been massively cleaned up and tests have been added.

What's New:

- printable view
- calendar time extended 6AM - 11PM
- offline schedule access
- full screen calendar mode
- maximized screen real estate
- un-uglified WebSOC styles

Bug fixes:

- time calculation errors corrected
- WebSOC search form options work correctly now

Enjoy!