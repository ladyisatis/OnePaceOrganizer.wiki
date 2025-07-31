For the following, you will need Python 3.13+. Newer Macs should have this already, but you may need Homebrew to install Python. On Linux, refer to your OS's package manager system to install it.

## Instructions

Run the following from the `OnePaceOrganizer` directory in Terminal:

**Qt GUI:** `chmod +x ./scripts/run.sh && ./scripts/run.sh gui`

**Terminal UI:** `chmod +x ./scripts/run.sh && ./scripts/run.sh console`

1. Create a folder containing nothing except the `.mkv` (or `.mp4`) files. By default, it'll assume you've made a folder named `in` in the same directory as the `.exe` (if using Windows release) or one folder up from `src`.
2. Extract the `.zip` and run the `.exe` on Windows, or via Python via the instructions above.
3. There will be a wizard to guide you through the steps on the console version, _or_ options to help guide you in the GUI version.

The first step in the console version will ask for the folder you made in step 1.

For output, this will assume a directory of, for example, `/mnt/storage/Anime/One Pace`, etc., however keep in mind this won't be the *exact* path needed. This is going to be the folder that `Season 01`, `Season 02`, ...and so on and all of the subsequent video files will be put into.

If you're using Jellyfin, nothing else is necessary, and the program is re-usable for newer One Pace releases, even if it's for a single video file.

If you're using Plex, there will be a two step process: one will move all of the video files to the output directory, so in case your Plex server is on a separate server/computer, this will give you time to transfer everything. Let Plex (incorrectly) index all of said files that get added to Plex. Once that's done, the second step will contact the Plex API to upload posters and edit show, arc/season, and episode metadata.

## Headless Mode (No Interaction Mode)

To be written