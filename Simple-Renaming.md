## A method to save you time when wanting to renaming content for Plex.
**Prerequisites:**

* [Google Drive File Stream](https://support.google.com/a/answer/7491144?hl=en) 
* [Total Commander](https://www.ghisler.com/) [Windows method, use an equivalent for Mac]
* [Plex_Autoscan](https://github.com/l3uddz/plex_autoscan) + Google Drive monitoring in PAS enabled.
***

1. Install / log into GDFS.
2. Wait for initial GDFS cache build to finish.
3. Open Total Commander.
4. Navigate to your Google Drive letter and folder where items you want to rename are located.
5. Click `Show all files in current dir and all subdirs`.
6. Ctrl + A to select all. Use one file to test.
7. Click `Rename multiple files`
8. Put whatever quality you want to change in the `Search For` section and whatever you want to replace it with in the `Replace with` section. See screenshot below for example.

![](https://i.imgur.com/tgGGsLR.png)

9. Once you are positive you've got the naming right, click `Start`.
10. Wait for changes to sync to Google Drive. Click the GDFS icon to see what stage you are at. It will say `Syncing X files...` 8K files took around 10 minutes.
11. Plexdrive will update its cache on it's own automatically
12. Gdrive monitoring in PAS will start adding scans to the queue automatically.
13. Done! 