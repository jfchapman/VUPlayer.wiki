## Control Menu
### Play/Pause
Starts playing the currently selected track, or pauses playback if currently playing.
### Stop
Stops playback.
### Previous
Selects the previous track in the playlist, or restarts playback at the beginning of the current track, depending on the current playback position.
### Next
Selects the next track in the playlist.
### Skip Backwards
Skips the current playback position backwards by 5 seconds.
### Skip Forwards
Skips the current playback position forwards by 5 seconds.
### Volume Control
Allows the volume to be muted, decreased or increased.
### Pitch Control
Allows the pitch to be reset, decreased or increased, and allows the pitch range to be adjusted.
### Balance Control
Allows the left/right balance to be adjusted or reset.
### Follow Track Selection
By default, when reaching the end of the currently playing track, playback will continue with the next track in the playlist, regardless of the currently displayed playlist or selected track.

When the 'Follow Track Selection' setting is enabled, playback flow will mimic legacy application behaviour from the olden days, so that when reaching the end of the currently playing track:
* If the currently playing track is selected, playback will continue with the next track in the playlist, and the next track will be selected.
* If the currently playing track is not selected, playback will continue with the next selected track in the currently displayed playlist.
* If no tracks are selected, playback will continue with the next track in the currently playing playlist, unless the current track is the last track, in which case playback will stop.

Be aware that the current state of the 'Stop at Track End', 'Fade Out', 'Fade to Next Track', 'Crossfade Tracks', 'Random Play' & 'Repeat Track' settings below will override the flow of playback, regardless of the 'Follow Track Selection' setting.
### Stop at Track End
Selects whether to stop playback at the end of the current track.
### Fade Out
Fades out the current track and stops playback.
### Fade to Next Track
Fades out the current track into the next track in the playlist.
### Crossfade Tracks
Toggles the crossfading of tracks on or off. When enabled, the volume level of the current track is monitored, and when it drops to a certain level, it is faded out into the next track in the playlist.
### Loudness Normalisation
Toggles loudness normalisation on or off. When enabled, the volume is adjusted to maintain a consistent output level across different tracks. See the [Loudness Normalisation](https://github.com/jfchapman/VUPlayer/wiki/Options) mixing options for more details.
### Random Play
Toggles random playback on or off.
### Repeat Track
Toggles track repeat on or off.
### Repeat Playlist
Toggles playlist repeat on or off.