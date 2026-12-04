## What is this?

The `grannytext.json` file in this repository supplies the custom text for the Granny Trap in [Pizza Tower Archipelago](https://github.com/unsafetyskizzers/Archipelago/tree/pizza_ap). The Granny Trap shows a text box that covers the whole screen for a few seconds. If the name of the game that sent the Granny Trap to a Pizza Tower slot matches a game specified in this file, it will show one of the custom text lines in the text box instead of the default.

## Format

To add some new text to the json, add a new struct inside the `responses` array that looks like this:
```json
{
    "games": [],
    "response": ""
},
```
Where:
- `"games"` is a list of strings, where each string is the name of a game that might send this line.
- `"response"` is a string that actually contains the text.

Please choose text that is long enough to cover most of the screen, but not so long that the text box runs off the bottom edge. The first entry in the `responses` list is the default text; you can use this entry as a benchmark for roughly how long a response should be. For convenience's sake, the default text is:

> I'm going to go ahead and talk about something that I've been telling others who know about this place of worship that you did this. Well, we're down from your pizzeria, and we're down from this tower. There are customers, and they want to see one of these things. So I got a friend, he went down one of the floors and this guy came up next to me, and the idea was, why is it that when you're in the upper part of the tower there is this Pizzaface character, then there's a man from your previous life leading the way? There's a pizza in your tower with all this information.

The characters in the tutorial font (the font that Granny Traps use) contains the characters `ABCDEFGHIJKLMNÑOPQRSTUVWXYZabcdefghijklmnñopqrstuvwxyz!¡,.:0123456789'"?¿-áäãàâæéèêëíìîïóöõôòúùûüÿŸÁÄÃÀÂÉÈÊËÍÌÎÏÓÖÕÔÒÚÙÛÜÇçœß;«»+()#$&*`. Any characters not present here will not render in a Granny Trap. Please consider modifying your custom text to ensure all characters will render.

Other things to consider:
- Make sure you're escaping your double quotes. All that means is putting a backslash `\` before every double quote that you want to show up in your text.
- Some common characters not included in the font: `/`, `@`, `<`, `>`, `%`, `^`
- The newline character `\n` doesn't work, so don't even try.
- Square brackets won't show up as square brackets and are instead reserved for rendering input icons. You can use the icons if you feel like you need them for your text, but you probably don't.
- Curly brackets will freeze the whole game. Don't use them.

## Submitting

To make a submission, create a fork of this repository, write your additions there, and then make a pull request on the main repository to merge your fork. We'll look it over and approve or reject it based on whether we think it's a good fit. We're looking for text that fits whatever game you're submitting, such as dialog excerpts or in-jokes.

When submitting, please include the name of the game(s) you're submitting for (just to make it easier for us to tell at a glance) and the source of the text (a brief description for someone who hasn't played your game is fine). Please also include a screenshot of how your custom text looks in Pizza Tower. You can do this by heading to your Pizza Tower language file directory (most likely `C:\Program Files (x86)\Steam\steamapps\common\Pizza Tower\lang`), opening `english.txt`, finding the `garbage6` entry, and replacing the vanilla text there with your custom text. This will replace both the text of the Pizza Granny NPC that usually says whatever is there and the Granny Trap default text. Don't forget to change it back when you're finished (verifying game file integrity usually does the trick).