CCG WORSHIP TEAM - HOW TO ADD / EDIT SONGS MANUALLY

1. Open the 'songs' folder.
2. Each song = ONE .txt file. To add a song, copy any .txt file and rename it, then edit it.
3. To edit a song, open its .txt file in Notepad / Notes / any text editor.

FORMAT - keep the top lines exactly like this:
Title: Amazing Grace
Artist: John Newton, 1779
Key: G
BPM: 72
Tag: Public Domain

Then a blank line, then lyrics.
Put chords in [brackets] where they change - app shows them ON TOP, no brackets:
[G]Amazing grace, how [C]sweet the [G]sound

Section lines on their own line:
[Verse 1]
[Chorus]
[Bridge]

4. After you add a new .txt file, open 'manifest.json' in the songs folder and add one line for it:
{"file": "Your_New_Song.txt", "title": "Your New Song"}

Or easier: in the app, tap + Add Song, type it, Save - then tap Export .txt to download it.

5. To use the app: open index.html in your browser (or upload the whole folder to Netlify Drop).
   - If you open index.html directly from files, the app uses the built-in songs + your saved edits.
   - If you host the folder (Netlify / GitHub Pages), the app will load fresh from your songs/*.txt files every time.

6. Add / Edit / Delete buttons in the app STILL WORK.
   - Edits in the app are saved on your phone (localStorage) and override the .txt file.
   - To make an app edit permanent in the folder, tap the song > Edit > Export .txt, then replace the old .txt file with the downloaded one.
