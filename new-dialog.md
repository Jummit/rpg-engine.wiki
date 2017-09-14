# Create a new Dialog
`newDialog(texts, endText, endFunc, speakedToFunc)`

## Arguments:
* ### texts
a table with strings, which are messaged when the dialog is played
* ### endFunc
the function which is executed when the last text is messaged
* ### endText
the text which is always messaged when you have done the dialog before
* ### speakedToFunc
the function which is always executed when you have done the dialog before

## Returns:
A new dialog

# Add the dialog to a npc
You can use the dialog to create a npc with the [newNPC()](https://github.com/Jummit/rpg-game/wiki/new-npc) function.