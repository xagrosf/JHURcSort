# Installing the lecture tags

For a coding agent helping someone tag their own AnKing deck. (Changing this repo's data?
Read [MAINTAINING.md](MAINTAINING.md) instead.)

Each `scripts/<unit>.py` adds one unit's lecture tags to notes that are already in the user's
collection. It has to run inside Anki, in the debug console.

## Rules

- Read the script first and tell the user what it will do. Get their yes before running it.
- Tags only. Never edit, delete, suspend or reschedule cards.
- Never open or edit Anki's database file (`collection.anki2`) directly.
- Don't edit the script or type note IDs by hand.

## Steps

1. **Ask** which unit they want (see the table in [README.md](README.md#units)) and whether they
   sync the deck with AnkiHub. If they do, warn them that a later AnkiHub sync can remove these
   tags, and that running the script again puts them back.
2. **Get the script** onto their computer: clone this repo, or download the one file. Note its
   full path.
3. **Back up:** in Anki, File > Create Backup.
4. **Open the debug console** from Anki's main window: `Cmd+Shift+;` on Mac, `Ctrl+Shift+;` on
   Windows and Linux.
5. **Paste this line** in the top box, with the real path:

   ```python
   exec(open(r"/full/path/to/scripts/nss_neuroanatomy.py", encoding="utf-8").read())
   ```

   Run it with `Cmd+Return` on Mac, `Ctrl+Enter` on Windows and Linux. If you can't control Anki,
   give the user the finished line and ask them to paste back the output.
6. **Read the output.** Each line is `<lecture> <found> of <listed>`, then `TOTAL`.

   | Output | Meaning |
   |---|---|
   | `TAGGED`, all or nearly all found | Done |
   | `TAGGED`, many missing | Their deck is a different version. Tell them which lectures are short |
   | `NOTHING CHANGED` | None of these notes are in this profile. Check it's the right profile and that it has the AnKing deck |
   | An error | Stop, use Edit > Undo if it is offered, and show the user the error |

7. **Check** in Browse: the tags are in the sidebar under `JHU_RC_Sort`. Tell the user the total,
   any short lectures, and the unit's accuracy note from the README.

## Update

Get the latest script (`git pull`, or download it again) and repeat the steps. The script first
clears everything under that unit's own tag, including anything the user added there, then adds
the current tags. Other units and all other tags are left alone.

## Undo

- **Right after running:** Edit > Undo in Anki's main window. The whole run is one step, so this
  also brings back the tags from before an update.
- **Any time later:** run this in the debug console. It removes only that unit's tags.

  ```python
  UNDO = True
  exec(open(r"/full/path/to/scripts/nss_neuroanatomy.py", encoding="utf-8").read())
  ```
