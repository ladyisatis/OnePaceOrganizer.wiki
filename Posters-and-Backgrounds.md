When looking for posters and backgrounds to add to either Plex or Jellyfin, the Organizer will look in the following locations. It's recommended these be .png for the best compatibility with both, and filenames in the example will end with `.png` as an example, but this also supports the following: .png, .apng, .avif, .gif, .jpg, .jpeg, .webp"

## Series

### Posters

* **(current directory)**/posters/poster.png
* **(current directory)**/posters/folder.png
* **(input directory)**/poster.png

### Backgrounds

* **(current directory)**/posters/background.png
* **(current directory)**/posters/backdrop.png
* **(input directory)**/background.png

## Season/Arc

### Posters

* **(current directory)**/posters/**(arc number)**/poster.png
* **(current directory)**/posters/**(arc number)**/folder.png
* **(input directory)**/poster-s**(two digit arc number)**.png e.g. `poster-s01.png`

### Backgrounds

* **(current directory)**/posters/**(arc number)**/background.png
* **(current directory)**/posters/**(arc number)**/backdrop.png
* **(input directory)**/background-s**(two digit arc number)**.png e.g. `poster-s01.png`

## Episodes

### Posters

* **(current directory)**/posters/**(arc number)**/**(episode number)**/poster.png
* **(input directory)**/poster-s**(two digit arc number)**e**(two digit episode number)**.png e.g. `poster-s01e02.png`
* **(input directory)**/**(original filename)**-poster.png
  * e.g. a filename of `One Pace - S01E01 - Romance Dawn.mkv` will look for `One Pace - S01E01 - Romance Dawn-poster.png`
* **(input directory)**/**(original filename)**-thumb.png
  * e.g. a filename of `One Pace - S01E01 - Romance Dawn.mkv` will look for `One Pace - S01E01 - Romance Dawn-thumb.png`

### Backgrounds

* **(current directory)**/posters/**(arc number)**/**(episode number)**/background.png
* **(input directory)**/background-s**(two digit arc number)**e**(two digit episode number)**.png e.g. `background-s01e02.png`
* **(input directory)**/**(original filename)**-background.png
  * e.g. a filename of `One Pace - S01E01 - Romance Dawn.mkv` will look for `One Pace - S01E01 - Romance Dawn-background.png`
* **(input directory)**/**(original filename)**-backdrop.png
  * e.g. a filename of `One Pace - S01E01 - Romance Dawn.mkv` will look for `One Pace - S01E01 - Romance Dawn-backdrop.png`
