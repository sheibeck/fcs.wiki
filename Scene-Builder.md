**Currently in BETA**

Scene builder is a Virtual Table Top made specifically for playing Fate roleplaying games. You can use the characters and adversaries that you already created right here on FateSheetSheet.com. View the [Scene Builder Demo](https://youtu.be/mgzfMfuXPmM).

## Requirements
This feature requires a modern internet browser (Chromium browsers [Chrome, Edge, etc] and Firefox) and requires a subscription. Players who join your scene online do not need a subscription to play.

## Features
Scene builder supports the following features:
* Import characters and adversaries and create ad-hoc NPCs
* Invite other players to play online with you in your scene
* Send rolls, invoke aspects, and use your stunts and extras right from your character sheet to scene builder chat
* Communicate with other players via chat, audio, and video.
  * Audio/Video communications require a computer with a camera and microphone.

## Playing Online
The owner of a scene can begin an online game by clicking the "Start Game" button. The chat log will prompt you when the game is launched and let you know that it is "waiting for players...". Once the server has initialized, the scene owner and players should click the "Join Game" button and you will be logged in. The browser will prompt you to allow our website to use your Camera and Microphone.

Once you've connected, share the URL to this scene with your players. A player can navigate to the scene in their browser and then click the "Join Game" button.

1. Scene Owner - Launch the game by clicking the "Start Game Button"
2. All players - Click the "Join Game" button (including the Scene Owner)

### Settings
The settings panel will allow you to update your user name. You can also enable/disable using audio and video as well as choose the devices for audio and video. After making changes in your settings you will need to exit the game and join it again for these changes to take effect.

![Scene Settings](https://user-images.githubusercontent.com/7874656/93627319-c69e9d00-f9b2-11ea-92ac-a8707d05999f.png)

## Instructions
### Scene
| Toolbar  | Description |
| ------------- | ------------- |
| ![Scene Toolbar](https://user-images.githubusercontent.com/7874656/95000766-9ef22c00-0591-11eb-842e-872e9627282e.png) | 1. **New Turn**: Reset all initiative trackers <br> 2. **Add Scene Aspect**: Add a new aspect to the Scene <br> 3. **Add Zone**: Add a new zone to the scene <br> 4. **Fate SRD**: Open a window with Fate SRD for rules <br> 5. **Export Chat to Campaign** Export the chat log to a campaign <br> 6. **Settings**: View the Scene settings <br> 7. **Copy Scene Url**: Copy the scene url to the clipboard <br> 8. **Help**: View help document <br> 9. **Show/Hide Chat**: Show or hide the chat log <br> 10. **Clear Chat Log**: Clear the chat log <br> 11. **Clear Scene**: Clear the entire scene |

#### Pan & Zoom
* Zoom in and out: Alt + MouseWheel
* Drag game board: Right-Clicking anywhere and drag your mouse
* Scroll game board: MouseWheel for up/down, Shift + MouseWheel for left/right

### Zone
| Toolbar  | Description |
| ------------- | ------------- |
![Zone Toolbar](https://user-images.githubusercontent.com/7874656/93627051-58f27100-f9b2-11ea-890a-7d3639333fff.png)| 1. **Add Zone Aspect**: Add an aspect to the zone <br> 2. **Add Character**: Search your and your players characters and add them to the scene <br> 3. **Add Adversary**: Search and add adversaries<br> 4. **Add NPC**: Create an ad-hoc character <br> 5. **Edit Zone Image**: Add an image to the zone via a Url <br> 6. **Move Zone Forward**: Move this zone in front of another zone <br> 7. **Move Zone Backward**: Move this zone behind another zone <br> 8. **Delete Zone**: Remove this zone and all objects in it |

#### Adding & Deleting
Adding a zone creates an empty zone in the scene. Removing a zone will delete any objects that are in that zone.

#### Moving & Resizing
You can move a zone by grabbing the drag handle, located in the upper left corner, and dragging the zone to where you'd like. Clicking the drag handle will also engage resize mode. You'll see small, square indicators around the zone that you can grab and drag to resize the zone.

### Zone Objects
A zone object is anything that exists in a zone. This can be a character, adversary, or NPC.

| Toolbar  | Description |
| ------------- | ------------- |
![Zone Object Toolbar](https://user-images.githubusercontent.com/7874656/95000846-5dae4c00-0592-11eb-883c-3eae562146f2.png) | 1. **Drag Object**: Click on this drag the object in the zone <br> 2. **Hide All**: Hide all sections of the object (Aspects, Skills, Stress, etc.) <br> 3. **Show All**: Show all sections of the object (Aspects, Skills, Stress, etc.) <br> 4. **Play Character**: Open the sheet and allow playing this character/adversary with Scene Builder <br> 5. **Refresh Data**: Update this object with the latest information from its connected sheet |
![Zone Object Toolbar](https://user-images.githubusercontent.com/7874656/93626995-47a96480-f9b2-11ea-97fd-b163656b8bff.png) | 1. **Initiative Tracker**: Track whether this object has taken an action yet <br> 2. **Create Advantage/Boost**: Create a temporary aspect or boost on this thing <br> 3. **Move To Zone**: Move this thing to another zone <br> 4. **Change Color**: Choose a color for this object <br> 5. **Make a Copy**: Make a new copy of this thing (not available for Characters) <br> 6. **Edit Portrait**: Set a portrait for this thing via a Url <br> 7. **Delete Object**: Delete this object |

#### Editing/Removing objects
When adding Characters and Adversaries, you choose from things that have already been created on FateCharacterSheet.com and they are imported to the table. Modifying items on the table (or removing them from the table) does not affect the original object. Removing any object from the table will cause you to lose any modifications that you've made to the object since adding it to the table. *Delete with caution!*.

#### Moving objects
If an object is behind another thing, click anywhere on that object to bring it to the front.

## Connection Troubleshooting
* Our connections use WebRTC via your browser to make Peer to Peer connections. If your browser does not support WebRTC then you will not be able to use the online gaming functionality.
* If a player has trouble connecting, make sure the game server is still running, then the player should refresh their browser and try using the "Join Game" button again.
* If the game server disconnects, everyone should refresh their browser and join the game again starting with the game host (the person who owns the scene). Once the host has started the game server and logged in, then everyone should refresh and join the game. 
  * Each time the game launches it gains a new random Id and the players need to refresh to get the new id from the scene, so it's important that they refresh AFTER the game server has started up.
* If the host disconnects, but the game server still appears to be running, try just hitting the "Join Game" button again. If that doesn't work, you'll need to perform the steps above with restarting the game server and having everyone join the game again.

## FAQ
* **Q**. When I'm playing a character from the VTT, I can't save it. 
  * **A**. Make sure that you are the owner of the character. You cannot save characters that you did not create on your own account.
* **Q**. The buttons don't show up for rolling my skills to the Scene Builder chat.
  * **A**. Make sure you launch the character sheet from the Scene Builder scene itself by clicking on the Play Character button located in the lower section of the left gray bar on your character.
* **Q**. I'm clicking the blue buttons on my character sheet, but they are not sending it to the Scene Builder chat.
  * **A**. Make sure that the game is running. Try closing your character sheet and re-opening it using the Play Character link from the Scene.
  * **A**. For fields like consequences, skills, and approaches make sure there is a value set in the field your.
* **Q**. Do my players need a subscription to use the VTT?
  * **A**. No, your players do not need a subscription to play in your scenes. You do need a subscription to create and run a scene.
* **Q**. I'm trying to add a character that one of my players created, but they aren't showing up when I search
  * **A**. If the player just added their character it could take a minute or two for them to show up in the search.
* **Q**. I created an adversary and I want to add it to my scene but it isn't showing up in the search.
  * **A**. If you recently created it, wait for a minute or two and it should show up. Additionally, if you marked the *private* checkbox when you saved your adversary then you will want to check the "Search Only My Adversaries" checkbox when you search from Scene Builder. When this box is not checked, it will only search public adversaries.
* **Q**. How do I set my character portrait so that it will show up when I add them to a Scene?
  * **A**. Go to your character sheet and scroll to the bottom. You will see a character portrait input box. Make sure that you paste a URl to an image by right-clicking an image in your browser and copying the **image address**.







