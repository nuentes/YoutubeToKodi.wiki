This python script will create strm files, create metadata, and download images for Youtube channels so you can import them into Kodi as TV Shows.

# How to use it:
1. Place the python script anywhere on your server or PC (it is NOT a Kodi add-on... yet)
2. add Youtube UserID's and/or channel ID's into the text file (new line for each channel)
3. Edit the user config section of the script to input.
*    Google API Key (required)
*    refresh interval (required)
*    Destination for the files (required)
*    your personal youtube ChannelID (optional)
4. run the script
5. While that's running, add the Destination Directory as a source to Kodi, and set it to scan as a TV show using local data

# Known Issues:
1. The developer doesn't know python
2. episodes not automatically marked as watched after completion. I thought this would be resolved by adding the runtime field to the episode nfo file, but I was wrong
3. There is no duration for short videos - at least on my skin, if the duration is under 1 minute, the duration appears as blank
4. requires your own Google API Key
5. Initial config isn't exactly a breeze