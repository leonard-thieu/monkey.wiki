The audio module contains functions for playing sounds and music.

## Classes

- <code>[Sound](Class-mojo.audio.Sound)</code>

## Functions

- <code>[ChannelState](#ChannelState) : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>
- <code>[LoadSound](#LoadSound) : [Sound](Class-mojo.audio.Sound) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[MusicState](#MusicState) : [Int](Type-Int) ()</code>
- <code>[PauseChannel](#PauseChannel) : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>
- <code>[PauseMusic](#PauseMusic) : [Int](Type-Int) ()</code>
- <code>[PlayMusic](#PlayMusic) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String), flags:[Int](Type-Int) )</code>
- <code>[PlaySound](#PlaySound) : [Int](Type-Int) ( sound:[Sound](Class-mojo.audio.Sound), channel:[Int](Type-Int), flags:[Int](Type-Int) )</code>
- <code>[ResumeChannel](#ResumeChannel) : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>
- <code>[ResumeMusic](#ResumeMusic) : [Int](Type-Int) ()</code>
- <code>[SetChannelPan](#SetChannelPan) : [Int](Type-Int) ( channel:[Int](Type-Int), pan:[Float](Type-Float) )</code>
- <code>[SetChannelRate](#SetChannelRate) : [Int](Type-Int) ( channel:[Int](Type-Int), rate:[Float](Type-Float) )</code>
- <code>[SetChannelVolume](#SetChannelVolume) : [Int](Type-Int) ( channel:[Int](Type-Int), volume:[Float](Type-Float) )</code>
- <code>[SetMusicVolume](#SetMusicVolume) : [Int](Type-Int) ( volume:[Float](Type-Float) )</code>
- <code>[StopChannel](#StopChannel) : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>
- <code>[StopMusic](#StopMusic) : [Int](Type-Int) ()</code>

## Detailed Discussion

The audio module contains functions for playing sounds and music.

It uses a simple 'fixed' 32 channel model which allows you to play sounds through any of 32 preset audio channels. Audio channels are identified by the use of integer ids in the range 0 to 31.

Commands that alter a channel's volume, pan and pitch can be used to either dynamically modify a playing sound, or used on a stopped changed to prepare playback properties.

In addition, a number of simple music commands are provided for streaming long samples from file.

The music commands use a single internal channel, so it is not currently possible to stream multiple sample files simultaneously.

Note that not all targets have equivalent audio capabilities. In particular:

HTML5 : ChannelPan and ChannelRate have no effect.

Flash : ChannelRate has no effect.

Android : ChannelState always returns -1, ie: 'unknown'. Sounds to be used with PlaySound must be less than 1MB in length. Longer sounds can be played using the music commands.

Also, not all audio formats are supported by all targets:

wav : glfw, android, ios, xna (sounds)

mp3 : flash, android, ios, xna (music)

m4a : flash, android (music), ios

wma : xna (music)

ogg : android

Finally, when designing for low performance hardware it's a good idea to try and minimize the number of channels used.

## Function Documentation

<h3 id="ChannelState">

<code>Function ChannelState : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>
</h3>

Returns the state of the specified audio channel: 0 if the channel is currently stopped, 1 if the channel is currently playing, 2 if the channel is currently paused or -1 if the channel state cannot be determined.

Note: This function currently returns -1 on the android target.

<h3 id="LoadSound">

<code>Function LoadSound : [Sound](Class-mojo.audio.Sound) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Loads a sound from the specified path and returns it.

#### See also

- [Sound](#Sound)
- [Resource paths](#Resource paths)
- [File formats](#File formats)

<h3 id="MusicState">

<code>Function MusicState : [Int](Type-Int) ()</code>
</h3>

Returns 1 if music is currently playing, 0 if music is currently not playing or -1 if music state cannot be determined.

<h3 id="PauseChannel">

<code>Function PauseChannel : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>
</h3>

Pauses the specified audio channel. Has no effect if the audio channel is already paused or stopped.

<h3 id="PauseMusic">

<code>Function PauseMusic : [Int](Type-Int) ()</code>
</h3>

Pauses music playback. Has no effect if music is not currently playing.

<h3 id="PlayMusic">

<code>Function PlayMusic : [Int](Type-Int) ( path:[String](Class-monkey.lang.String), flags:[Int](Type-Int) )</code>
</h3>

Plays an audio file through the internal music channel, using audio streaming if possible.

Since there is only one music channel, any music currently play will first be stopped.

flags should be 1 to loop the music, 0 to play it just once.

#### See also

- [Resource paths](#Resource paths)
- [File formats](#File formats)

<h3 id="PlaySound">

<code>Function PlaySound : [Int](Type-Int) ( sound:[Sound](Class-mojo.audio.Sound), channel:[Int](Type-Int), flags:[Int](Type-Int) )</code>
</h3>

Plays a sound through the specified channel.

**flags** should be 1 to loop the sound, 0 to play it just once.

<h3 id="ResumeChannel">

<code>Function ResumeChannel : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>
</h3>

Resumes the specified audio channel. Has no effect if the audio channel is not currently paused.

<h3 id="ResumeMusic">

<code>Function ResumeMusic : [Int](Type-Int) ()</code>
</h3>

Resumes music playback. Has no effect if music is not currently paused.

<h3 id="SetChannelPan">

<code>Function SetChannelPan : [Int](Type-Int) ( channel:[Int](Type-Int), pan:[Float](Type-Float) )</code>
</h3>

Sets the pan of the specified audio channel.

**pan** should be in the range -1 (full left) to +1 (full right).

<h3 id="SetChannelRate">

<code>Function SetChannelRate : [Int](Type-Int) ( channel:[Int](Type-Int), rate:[Float](Type-Float) )</code>
</h3>

Sets the playback rate of the specified audio channel.

This will affect the pitch of the sound being played.

**rate** should be in the 0.5 (an octave lower) to 2 (an octave higher).

<h3 id="SetChannelVolume">

<code>Function SetChannelVolume : [Int](Type-Int) ( channel:[Int](Type-Int), volume:[Float](Type-Float) )</code>
</h3>

Sets the volume of the specified audio channel.

**volume** should be in the range 0 (silence) to 1 (full volume).

<h3 id="SetMusicVolume">

<code>Function SetMusicVolume : [Int](Type-Int) ( volume:[Float](Type-Float) )</code>
</h3>

Sets the music volume.

If music is currently playing, this will set the music volume immediately.

Whether or not music is playing, this will set the volume to be used the next time PlayMusic is called.

**volume** should be in the range 0 (silence) to 1 (full volume).

<h3 id="StopChannel">

<code>Function StopChannel : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>
</h3>

Stops the specified audio channel.

<h3 id="StopMusic">

<code>Function StopMusic : [Int](Type-Int) ()</code>
</h3>

Stops any music currently playing.
