# BC Outfit Manager (BCOM)

BCOM is an addon for BC that allows the player to save, apply, and modify any saved outfits from within BCOM. You can also import outfit codes you have saved from BCX.

## Installation:

You can install BCOM a few different ways.

### FUSAM:
You can find BCOM from the list of available addons to install.
### TamperMonkey:
Simply click this link: [https://utsumi24.github.io/BCOM/bcomloader.user.js](https://utsumi24.github.io/BCOM/bcomloader.user.js)
### Bookmark:
```
javascript:(()=>{fetch('https://utsumi24.github.io/BCOM/bcom.js?'+Date.now()).then(r=>r.text()).then(r=>eval(r));})();
```

## How to open BCOM:

Once you install BCOM, you can open it in a couple ways:

Click on your character and you'll see a new icon in the bottom left corner of the screen:
<img style="width: 50%; height: auto;" alt="Screenshot 2026-09-20 133604" src="https://github.com/user-attachments/assets/a7ef4ad7-fa4f-424c-a69d-e10738edf6a1" />

The other way is to type `/bcom` in a chatroom. You can also type in a person's name after the command `/bcom <name>` to open it for their character to apply outfits to.

## Outfit Manager
The outfit manager may look like there is a lot going on, so refer to the image below to see what buttons do what.

<img style="width: 50%; height: auto;" alt="Screenshot 2026-09-20 135141" src="https://github.com/user-attachments/assets/52c7c9f5-6292-4a95-895f-de6e76951a16" />

1. Exits the Outfit Manager screen
2. Exports all saved outfits in BCOM to a file which you can save on your device
3. Imports all saved outfits you exported using #2.
4. Opens the Outfit Studio where you can create a new outfit or check the box next to a saved outfit to edit that outfit
5. Paste a BCX outfit code here and import it into BCOM
6. Enters the Sort menu. The ✎ and 🗑️ icons next to each outfit will turn into ↑ and ↓ arrows which can be used to move an outfit up or down one slot
7. Saves the outfit that is currently being worn by the preview character on screen. 
8. Enters the Export menu. You can you can export individually saved outfits as BCX codes that will be copied to your clipboard. The BCX Outfit Code field at the top (#5) will change to to a BCX outfit code that the preview character is currently wearing.
9. Enters the Manage Folders menu.  Here you can create new folders or move outfits to a folder. You can select any outfit using the checkbox, go into the destination folder and click the yellow `Move` button to move the outfits there. Please note: you can only delete folders that are empty. This is by design so you cannot accidentally delete a folder containing a bunch of saved outfits.
10. The outfit list. It lists all currently saved outfits (up to 8 at a time). Once your list exceeds 8 items, you will see an additional "Page #/#" and you can switch between pages. If you are 2 or more pages away from the last or first pages, a First/Last will appear next to the arrows to skip you to the first or last page.
11. If you have an outfit checked, the Appearance Options button can be clicked on. Here, you can exclude/include certain slots from applying to a character from a saved outfit. When you click done, you can hover over that outfit to preview the changes before applying the outfit. You can also it as a separate filtered version of that outfit as well
12. Replace all padlocks on a saved outfit. `Keep Original` will always be the default option, but you can select a different padlock from the dropdown menu based on what you are able to use. Some examples are:
* If you are not Lovers with the target character, you cannot select Lovers Padlocks
* If you are not owned, you cannot select Owner Padlocks
* If you or the target character have a certain padlock blacklisted, you cannot select that padlock
Selecting a padlock will bring up customization options for that padlock if applicable.

Each page (Sort, Manage Folders, Export) will all have their own individual help menu on the left side of the screen.