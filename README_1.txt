CCG WORSHIP TEAM - EDIT SONGS AS .TXT FILES

1. Open the songs folder. Each song = ONE .txt file.
2. To ADD a song: copy any .txt file, rename it, edit it.
3. To EDIT: open the .txt file in Notepad / Notes.
FORMAT - keep top lines exactly like this:
Title: Amazing Grace
Artist: John Newton, 1779
Key: G
BPM: 72
Tag: Public Domain

Then blank line, then lyrics. Chords in [brackets] - app shows them ON TOP, no brackets:
[G]Amazing grace, how [C]sweet the [G]sound
Section lines alone: [Verse 1] [Chorus] [Bridge]

4. If you add a NEW .txt file, also add it to songs/manifest.json:
{"file": "Your_New_Song.txt", "title": "Your New Song"}
Or use the app: + Add Song > Save > Export .txt

5. Use: open index.html, or upload WHOLE folder to Netlify Drop.
   - Hosted (Netlify): app loads fresh from songs/*.txt every time.
   - Opened as file: app uses built-in songs + your saved edits.
6. Add / Edit / Delete in the app STILL WORK. App edits are saved on your phone.
   To make an app edit permanent in the folder: open song > Edit > Export .txt, replace old .txt.
