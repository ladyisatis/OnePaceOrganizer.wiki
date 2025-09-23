For the following, you will need Python 3.13+ and the [uv package manager](https://docs.astral.sh/uv/getting-started/installation/). uv should allow you to install the necessary Python version via `uv python install` or similar if it's not in your operating system.

## Instructions

1. Create a folder containing nothing except the `.mkv` (or `.mp4`) files.
2. Open Terminal and `cd` to the One Pace Organizer folder where `main.py` resides, then run the program via one of three ways:
  - **Qt GUI:** `uv run main.py gui`
  - **Console UI:** `uv run main.py console`
  - **Headless/Non-Interactive:** `uv run main.py headless`
3. There will be a wizard to guide you through the steps on the console version, _or_ options to help guide you in the GUI version.

**IMPORTANT:** If using the headless version, use the `--help` flag before anything else to see the available options. If you prefer to use environmental variables instead of command line options, options like `--input-path` can be set as `OPO_INPUT_PATH`.

The first step in the console version will ask for the folder you made in step 1.

For output, this will assume a directory of, for example, `/mnt/storage/Anime/One Pace`, etc., however keep in mind this won't be the *exact* path needed. This is going to be the folder that `Season 01`, `Season 02`, ...and so on and all of the subsequent video files will be put into.

If you're using Jellyfin, nothing else is necessary, and the program is re-usable for newer One Pace releases, even if it's for a single video file.

If you're using Plex, there will be a two step process: one will move all of the video files to the output directory, so in case your Plex server is on a separate server/computer, this will give you time to transfer everything. Let Plex (incorrectly) index all of said files that get added to Plex. Once that's done, the second step will contact the Plex API to upload posters and edit show, arc/season, and episode metadata.