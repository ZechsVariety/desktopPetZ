# DesktopPet-Z Changelog



This is the changelog for my changes in DesktopPet-Z only. See "Vanilla Changelog.md" for other DesktopPet updates.



### v0.0 (FILL THIS OUT)

### v0.1 (FILL THIS OUT)

### v0.2 (FILL THIS OUT)



### v0.3 (FILL THIS OUT)

* (WIP) Flinging



v0.3.1

* Made it so that key-animations can play sound effects



### V0.4

* Pets can now interact with each other and the sides of windows! Try it out with the Social Sheep!

  * When pets collide, there are 3 main things that could happen:

    * 1\. Both pets play the same random animation
    * 2\. One pet has a 50% chance to mimic the other pet's animation (ex: if a Social Sheep is sleeping, the others will get sleepy too!)
    * 3\. Both pets play different random animations
  * There are 3 new border types that can be used in the Pet Editor:

    * vertical+: pet touched any vertical border (left/right screen borders, window sides and pet sides)
    * petSide: pet touched the right/left side of another pet
    * windowSide: pet touched the right/left side of a window
  * Pets now bounce off window sides while being tossed!
  * Pets intentionally phase through windows if they don't have enough room to get past the screen borders
* Changed left/right border detection so that it can happen even while pet is on top of a window. This is mainly so that pets still collide with each other when on a window, but it also just makes collisions a lot more predictable

  * EX: previously, if you brought a window to the right of the screen, the sheep could walk outside the screen border. Now it cannot, but you can still force it outside if you're evil like that.
  * As a result, you can now build obstacle courses out of windows :D
* Fixed bug(?) where the "only" value of each border animation was not being respected

  * EX: now, if the sheep hits the side of a window, only animations with the Only values "windowSide", "vertical+" or "none" can play
* Lessened toss X friction when bouncing
* Fixed bug where if you have a buncha pets and choose a new pet, one of them would go missing



### V0.5

* Added pet skins! You get a random one each time.

  * Updated Pet Editor
* Fixed lag when killing all pets
* Removed duplicates of my pets
* ACTUALLY fixed pets eating each other offscreen



### V1.0 (2026-11-22)

* Replaced pet-mimicking with a far better pet interaction system using trigger animations

  * "Taskbar", "Horizontal", "Horizontal+" and "Window" TOnly values work. Others don't change anything
  * Added direction flag
  * Implemented into Pet Editor, with some basic Pet Tester and GraphViz functionality
  * Updated XML schemas
* Reduced redundancy in border detection



V1.1 (2026-11-24)

* Pet Set improvements:

  * Randomize on program launch
  * Display Pet Set name in tooltip
  * "Reroll" button in context menu
* Blacklisted AI-generated pets and updated AI policy



v1.2 (WIP)

* Pet Editor v0.9.1:

  * Fixed inability to type operators (-, /, \*) in text fields
  * Show filename in window title
  * Set default sound probability to 100%
  * Renamed to PetEditor-Z because it may receive unique features soon
* Tweaks and bug fixes:

  * Pet set clears when dragging and dropping a pet XML
  * Holding SHIFT while clicking the toolbar icon opens the options menu. Very handy for if you load a broken animation
  * Fixed pets occasionally getting stuck to your mouse when they have a child attached to their drag animation
  * Show pet name in pet window titles

