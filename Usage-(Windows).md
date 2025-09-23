## Step 1 (From Release)

Get the latest release from the [Releases](https://github.com/ladyisatis/OnePaceOrganizer/releases) page, and use either the `OnePaceOrganizer-gui` ones if you prefer a user interface, or `OnePaceOrganizer-cli` ones if you prefer in the Terminal/Command Line.

## Step 1 (From Source)

The other is through the [uv package manager](https://docs.astral.sh/uv/getting-started/installation/) and Python 3.13+. If you do not have Python installed, you can install Python via `uv python install` which will lead into the next steps.

1. Create a folder containing nothing except the `.mkv` (or `.mp4`) files.
2. Open PowerShell and `cd` to the One Pace Organizer folder where `main.py` resides, then run the program via one of three ways:
  - **Qt GUI:** `uv run main.py gui`
  - **Console UI:** `uv run main.py console`
  - **Headless/Non-Interactive:** `uv run main.py headless`
3. There will be a wizard to guide you through the steps on the console version, _or_ options to help guide you in the GUI version.

## Step 2

The first step in the console version will ask for the folder you made in step 1.

For output, this will assume a directory of, for example, `C:\Plex_Jellyfin\Anime\One Pace` etc., however keep in mind this won't be the *exact* path needed. This is going to be the folder that `Season 01`, `Season 02`, ...and so on and all of the subsequent video files will be put into.

If you're using Jellyfin, nothing else is necessary, and the program is re-usable for newer One Pace releases, even if it's for a single video file.

If you're using Plex, there will be a two step process: one will move all of the video files to the output directory, so in case your Plex server is on a separate server/computer, this will give you time to transfer everything. Let Plex (incorrectly) index all of said files that get added to Plex. Once that's done, the second step will contact the Plex API to upload posters and edit show, arc/season, and episode metadata.