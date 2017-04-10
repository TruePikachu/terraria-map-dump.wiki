An integral part of the map file validation is confirming that the map goes with the currently-loaded world. This is done using a small number of fields in the header of the map, corresponding to parameters about worlds which can't be changed from within Terraria. But what happens if you rename a world file using a tool such as TEdit? The world's name stored in the `.map` file no longer matches the actual world's name, so the file won't load.

Fixing a `.map` file so that it will load again requires a hex editor which can insert or delete bytes. The general gist of the procedure is:

* Note the current name length byte at `+18h`, and change it to the new name length
* Insert or delete bytes just past the length byte such that the new name length is accounted for (you add `new-old` bytes, or delete `old-new` bytes)
* Change the name, starting at the byte just past the length byte. There is no terminating null character.

### Walkthrough

I generally would suggest using [wxHexEditor](http://www.wxhexeditor.org/); it is somewhat simple to use, and supports some useful functionality for this task. As always, **make a backup of the file before editing it**.

Load the `.map` file in the editor; this is left as an exercise to the reader, but isn't very difficult.

In a default configuration, there will be five main areas of the workspace:
```
.------..---.-----------------------.----------.
| Data || O | Hex Bytes             | "ASCII"  |
| Pane || f |                       |   Bytes  |
|      || f |                       |          |
:------:| s |                       |          |
| Info || e |                       |          |
| Pane || t |                       |          |
|      || s |                       |          |
|      ||   |                       |          |
'------''---'-----------------------'----------'
```

To change the length prefix, first go to the byte by clicking `Edit -> Go to Offset` from the menu bar, and in the dialog box, set the following before clicking `[Go!]`:
```
[Offset ▼] [18      ▼] ( )Decimal (●)Hex
```

Count the number of characters (letters, numbers, spaces, and symbols) in the _new_ world name, and subtract from this the number in the `8 bit` box in the "Data Pane" (the old name length); `new-old` should be greater than zero if the new name is longer, less than zero if the new name is shorter, or equal to zero if the names are the same length. This number will be important, so write it down if you need to.

Next, change the actual length byte: mark the `☑Edit` checkbox, then change the number in the `8 bit` box to the _new name length_. Finally, remove the checkmark in the `☐Edit` checkbox.

We are done with the length byte now, so we go to the next position in the file; `Edit -> Go to Offset` to `19` instead of `18`, and click `[Go!]`.

Now we need to resize the actual data field. There are three different procedures, only one of which will apply:

* `new-old`>0: Bytes need to be added. `Edit -> Insert`, enter the value of `new-old` into the box, and click `OK`.
* `new-old`<0: Bytes need to be deleted. Locate the current position in the file in the "Hex Bytes" area (it will have a box around it), and click+drag from there forwards in the file until there are `old-new` bytes selected (the current selection size is shown as the `Block Size` in the status bar). Ensure that the status bar indicates that the selection start is still `25` (`Selected Block: 25 -> ##`), then `Edit -> Delete`.
* `new-old`=0: Since the length didn't change, you don't need to change the field's actual size.

Now that there is proper space for the new name, it needs to be entered. Find the file location in the "ASCII Bytes" area (there should be a box around it), and click on the first character of the old world name (it should either be the current location, or somewhere before it). Now, type the new world name; the final character in the new name should replace the final character in the old name.

Finally, save the file on top of the map file for the world. If everything was done correctly, the map should load the next time you play the world.