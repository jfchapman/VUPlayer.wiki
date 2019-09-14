## Options
The Options dialog allows various aspects of the VUPlayer application to be customised.
### General
![General Options](https://github.com/jfchapman/VUPlayer/blob/master/wiki/options_general.png)

Allows the output device to be changed, and the Windows notification area icon (aka system tray) to be enabled or disabled.

When duplicate tracks are hidden for Artists/Albums/Genres/Years, only a single playlist entry will be shown if there are multiple identical copies of a file in different locations. 

When [Gracenote](http://www.gracenote.com) support is enabled, Audio CD information will be retrieved via the internet.

When Audioscrobbler support is enabled, information about the tracks that have been played ('scrobbles') will be sent to [Last.fm](https://www.last.fm). Note that this service requires a [Last.fm](https://www.last.fm) account, and requires the VUPlayer application to be authorised to access the user's account (by clicking on the 'Authorise' link).

When enabled, the Windows notification area icon supports basic control of the application via a context menu, and by single or double-clicking on the icon.
### Hot Keys
![Hot Keys](https://github.com/jfchapman/VUPlayer/blob/master/wiki/options_hotkeys.png)

Allows hot keys to be defined for various control functions. When enabled, these hot keys are system-wide, and do not require the VUPlayer application to have the current input focus. The function keys (F1 - F24, excluding F12) are available to be assigned without modifiers. All other keys require a modifier (any combination of Ctrl, Alt & Shift).
### Mixing
![Mixing](https://github.com/jfchapman/VUPlayer/blob/master/wiki/options_mod.png)

MOD music files originate on the Amiga computer, and contain a mix of sequencer and sample data. These files contain multiple channels, and the mixing method for the various formats can be controlled via the available options.

MIDI files require sample data in the form of a SoundFont file, the location of which can be specified by clicking on the Browse button.
### Loudness
![Loudness](https://github.com/jfchapman/VUPlayer/blob/master/wiki/options_loudness.png)

Loudness normalisation is essentially a method of achieving consistent volume levels across different tracks, i.e. the volume level of loud tracks is reduced whereas the volume level of quiet tracks is boosted. Due to the way audio files are usually mastered, enabling normalisation will tend to reduce overall volume levels. To counteract this, the pre-amp option can be used to provide an additional boost (or further reduction) in volume levels, although at high levels this can negatively affect sound quality by clipping out loud peaks in the music. The Reset to defaults button will reset the options to reasonable values. When enabled, volume levels can be normalised per album or per track. If there is no loudness album data available for a particular track, the volume level will be normalised per track.

Loudness data is stored in the application database and can also be embedded in certain audio file formats (e.g. FLAC). If normalisation is enabled, and there is no loudness data available for a track, a rough estimate will be calculated when the track is played. Loudness data can be calculated for any selected tracks via the main application menu or the playlist context menu.

Please be aware that enabling volume level adjustment only manipulates volume levels on playback, and does not permanently affect stored audio data in any way. Some example pre-amp values along with their loudness equivalents are as follows:
* +4 dB - target loudness used by some music streaming services (-14 LUFS)
* +0 dB - reference loudness (-18 LUFS)
* -5 dB - EBU R 128 (-23 LUFS)