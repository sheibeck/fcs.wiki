Fatecharactersheet.com is a website that allows you to create and manage your characters for various flavors of the Fate roleplaying system by Evil Hat. You can see the full list of supported character sheets by visiting the [character sheet list](https://fatecharactersheet.com/charactersheet). If you are interested in the technology we use you can view our [technology stack](https://github.com/sheibeck/fcs/wiki/Technology-Stack).

## Release Notes & Issues
[Latest Release](https://github.com/sheibeck/fcs/releases/latest)

[Known Issues](https://github.com/sheibeck/fcs/issues)

## Registration
You can register an account for free. This gives you unlimited characters, campaigns, and the ability to add adversaries.

### Subscriptions
Subscribing gives you access to the following enhanced features.

* **Roll20 integration**: Character sheets and Adversaries are integrated with Roll20. For more information about this please visit the [Fate of 20 Page](https://github.com/sheibeck/fcs/wiki/Fate-of-20)
  * Note: We are not affiliated with Roll20 in any manner.
* **Scene Builder**: Scene builder is our own custom Virtual Table Top build expressly for use with Fate roleplaying games. It's easy to use and allows you to leverage all of your existing Characters and Adversaries. For additional information visit the [Scene Builder Page](https://github.com/sheibeck/fcs/wiki/Scene-Builder)

#### How do I cancel my subscription?
Navigate to your [Account Page](https://fatecharactersheet.com/account) and click the **Manage** link next to Subscription.

## Campaigns
Campaigns allow you to create session logs to track and detail your campaign world and adventures.

### Public Sessions
Marking a session as public will make the session show up on the Public Campaign Summary page. Any extra details (see below) will not show up in the campaign summary which will allow you to add these details but keep them for the GM's eyes only.

### Session Editing
The sessions can use markdown to format the text you type. This website uses ShodownJs for rendering markdown. The full list of supported markdown can be found at [ShowdownJs Github Page](https://github.com/showdownjs/showdown/wiki/Showdown's-Markdown-syntax).

#### FateCharacterSheet Custom Tags
Additionally, there are custom tags specific to Fate Character Sheet. These tags will automatically populate the Important Things section when you use them. This allows you to see important things about your campaign at a glance. Currently, supported tags are (include the quotes when adding tags):

* **#**"_Character Name_"
* **~**"_Campaign Aspect_"
* **!**"_Issue Description_"
* **@**"_Face or Place Name_"

You can associate extra details to any tag by enclosing the text in square brackets and making sure it comes right after the tagged item (be sure to include the space between the tag and the brackets). For example:

> **!**"_An impending issue_" **[**_this issue becomes active if the characters mess up_**]**

### Images
You can display images in your campaign session notes using the following syntax:

>![foo](http://urltoimage.com/foo.jpg =100x80)

To resize your image you can use specify dimensions as follows:

> ![foo](foo.jpg =100x80) simple, assumes units are in px

> ![bar](bar.jpg =100x*)  sets the height to "auto"

### Notes
* Copy a tag to your clipboard by clicking on the tagged item
* Filter your sessions logs by clicking on the Filter icon
* The number inside the badge next to each tag denotes how many times this tag has been used in your session logs (this does not include tags used inside extra info)
* Highlighted items are a list of all the extra details that have been added to this tag. These items will not show up in the public campaign summary

## FAQ
**Q**: **I can't save a character. I only have the option to print.**
  * **A**: Make sure that you have a registered account and you are logged in.
  