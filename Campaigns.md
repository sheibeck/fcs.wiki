Campaigns allow you to create session logs to track and detail your campaign world and adventures.

## Public Sessions
Marking a session as public will make the session show up on the Public Campaign Summary page. Any extra details (see below) will not show up in the campaign summary which will allow you to add these details but keep them for the GM's eyes only.

## Session Editing
The sessions can use markdown to format the text you type. This website uses ShodownJs for rendering markdown. The full list of supported markdown can be found at [ShowdownJs Github Page](https://github.com/showdownjs/showdown/wiki/Showdown's-Markdown-syntax).

### FateCharacterSheet Custom Tags
Additionally, there are custom tags specific to Fate Character Sheet. These tags will automatically populate the Important Things section when you use them. This allows you to see important things about your campaign at a glance. Currently, supported tags are:

* **#**_CharacterName_ or **#**"_Character Name_"
* **~**_CampaignAspect_ or  **~**"_Campaign Aspect_"
* **!**_Issue_ or **!**"_Issue Description_"
* **@**_FacePlace_ or **@**"_Face or Place Name_"

You must use double quotes for tags that have spaces in them. But for single-word tags, you do not need to use quotes.

You can associate extra details to any tag by enclosing the text in square brackets and making sure it comes right after the tagged item (be sure to include the space between the tag and the brackets). For example:

> **!**"_An impending issue_" **[**_this issue becomes active if the characters mess up_**]**

## Images
You can display images in your campaign session notes using the following syntax:

>![foo](http://urltoimage.com/foo.jpg =100x80)

To resize your image you can use specify dimensions as follows:

> ![foo](foo.jpg =100x80) simple, assumes units are in px

> ![bar](bar.jpg =100x*)  sets the height to "auto"

## Notes
* Copy a tag to your clipboard by clicking on the tagged item
* Filter your sessions logs by clicking on the Filter icon
* The number inside the badge next to each tag denotes how many times this tag has been used in your session logs (this does not include tags used inside extra info)
* Highlighted items are a list of all the extra details that have been added to this tag. These items will not show up in the public campaign summary
