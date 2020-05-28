# Fate of 20
Fate of 20 is a chrome extension that will let you interact with [Roll20](https://roll20.net) directly from your characters and adversaries. 

## Installation
In order to use this feature, you must meet the following criteria:
* **Have an account and subscription** at [Fate Character Sheet](https://fatecharactersheet.com/)
  * Currently, subscriptions are only available on [Beta](https://bit.ly/fcs-beta). On the beta site you can subscribe without paying any real money. Just use card # 4111 1111 1111 1111 and then put in any other details you want. Again, in the beta, this is only for test purposes, so you don't need your personal information here.
* **Use a web browser that can load chrome extensions**
  * The latest version of any of the following browsers: Chrome, Opera, Edge
* **Install the Fate of 20 chrome extension**
  * [Chrome Store](https://chrome.google.com/webstore/detail/fate-of-20/fmejbimehejoebbhmgimpjpjdfeplpia)
  * Manual Loading
    * Manual loading of the extension is the only way to install it during testing because the approval process on the Chrome Store takes a **very** long time. The code we use in our extension is viewable here on Github, so you can see that we aren't doing anything malicious, just passing messages. This is a safe extension. Once development slows down we'll publish the extension in the chrome store.
    * Download the extension [zip file](https://github.com/sheibeck/fcs/blob/develop/fateof20-extension/fateof20-extension.zip) and unzip it.
    * Manage Extensions in your browser of choice and enable Developer Tools. Choose "Load Unpacked Extension" and choose the folder you just unzipped. (If you download again for version updates, unzip to the same folder and be sure to click refresh on your extension and reload your browser)
    * Copy the extension Id and enter it on your Account page in Fatecharactersheet.com

## Play
Once you have met the criteria above, open up Roll20 and FateCharactersheet in your browser. When you open your characters you will see icons show up next to items on the character sheet. Clicking/modifying these items will send appropriate messages to your Roll20 campaign.

### This feature is currently in **BETA**. You can test this feature in our [beta environment](https://bit.ly/fcs-beta) which is accessible with your existing Fatecharacterssheet.com user/password. If you need any assistance please [leave a comment](https://github.com/sheibeck/fcs/issues/27) on the feature issue.

# FAQ
**Q:** **I can't subscribe or see any Roll20 buttons**
* **A:** Subscriptions and Roll20 support aren't enabled yet, but are coming soon. These are currently in testing and are coming soon!

**Q:** **When I click the icons on my character sheet, nothing happens**
* **A:** Make sure that roll20 is running and that you only have one open campaign.

**Q:** **Roll20 isn't showing any messages or I don't see any icons for roll20.**
* **A:** Make sure you have the latest version of the extension installed and you have an active subscription on fatecharactersheet.com. Launch (or refresh) your Roll20 game, then refresh your character sheet. Also, make sure you only have one active Roll20.net game running in your browser.

**Q:** **Roll20 isn't displaying my stunts/extras.**
* **A:** Make sure your Stunts and Extras are 1 per line and have a name and description separated by a colon
    * Quick Draw: You can spend a Fate Point to go first in any combat.
    * Sword of Ill-Omens: During combat this sword can make a mental attack on your enemies.

