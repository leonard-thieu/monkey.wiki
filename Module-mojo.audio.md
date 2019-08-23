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

<h4 id="ChannelState"></h4>

#### <code>Function ChannelState : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>

Returns the state of the specified audio channel: 0 if the channel is currently stopped, 1 if the channel is currently playing, 2 if the channel is currently paused or -1 if the channel state cannot be determined.

Note: This function currently returns -1 on the android target.

<h4 id="LoadSound"></h4>

#### <code>Function LoadSound : [Sound](Class-mojo.audio.Sound) ( path:[String](Class-monkey.lang.String) )</code>

Loads a sound from the specified path and returns it.

#### See also

- [Sound](Class-mojo.audio.Sound)
- [Resource paths](Resource-paths-in-monkey)
- [File formats](Supported-file-formats)

<h4 id="MusicState"></h4>

#### <code>Function MusicState : [Int](Type-Int) ()</code>

Returns 1 if music is currently playing, 0 if music is currently not playing or -1 if music state cannot be determined.

<h4 id="PauseChannel"></h4>

#### <code>Function PauseChannel : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>

Pauses the specified audio channel. Has no effect if the audio channel is already paused or stopped.

<h4 id="PauseMusic"></h4>

#### <code>Function PauseMusic : [Int](Type-Int) ()</code>

Pauses music playback. Has no effect if music is not currently playing.

<h4 id="PlayMusic"></h4>

#### <code>Function PlayMusic : [Int](Type-Int) ( path:[String](Class-monkey.lang.String), flags:[Int](Type-Int) )</code>

Plays an audio file through the internal music channel, using audio streaming if possible.

Since there is only one music channel, any music currently play will first be stopped.

flags should be 1 to loop the music, 0 to play it just once.

#### See also

- [Resource paths](Resource-paths-in-monkey)
- [File formats](Supported-file-formats)

<h4 id="PlaySound"></h4>

#### <code>Function PlaySound : [Int](Type-Int) ( sound:[Sound](Class-mojo.audio.Sound), channel:[Int](Type-Int), flags:[Int](Type-Int) )</code>

Plays a sound through the specified channel.

**flags** should be 1 to loop the sound, 0 to play it just once.

<h4 id="ResumeChannel"></h4>

#### <code>Function ResumeChannel : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>

Resumes the specified audio channel. Has no effect if the audio channel is not currently paused.

<h4 id="ResumeMusic"></h4>

#### <code>Function ResumeMusic : [Int](Type-Int) ()</code>

Resumes music playback. Has no effect if music is not currently paused.

<h4 id="SetChannelPan"></h4>

#### <code>Function SetChannelPan : [Int](Type-Int) ( channel:[Int](Type-Int), pan:[Float](Type-Float) )</code>

Sets the pan of the specified audio channel.

**pan** should be in the range -1 (full left) to +1 (full right).

<h4 id="SetChannelRate"></h4>

#### <code>Function SetChannelRate : [Int](Type-Int) ( channel:[Int](Type-Int), rate:[Float](Type-Float) )</code>

Sets the playback rate of the specified audio channel.

This will affect the pitch of the sound being played.

**rate** should be in the 0.5 (an octave lower) to 2 (an octave higher).

<h4 id="SetChannelVolume"></h4>

#### <code>Function SetChannelVolume : [Int](Type-Int) ( channel:[Int](Type-Int), volume:[Float](Type-Float) )</code>

Sets the volume of the specified audio channel.

**volume** should be in the range 0 (silence) to 1 (full volume).

<h4 id="SetMusicVolume"></h4>

#### <code>Function SetMusicVolume : [Int](Type-Int) ( volume:[Float](Type-Float) )</code>

Sets the music volume.

If music is currently playing, this will set the music volume immediately.

Whether or not music is playing, this will set the volume to be used the next time PlayMusic is called.

**volume** should be in the range 0 (silence) to 1 (full volume).

<h4 id="StopChannel"></h4>

#### <code>Function StopChannel : [Int](Type-Int) ( channel:[Int](Type-Int) )</code>

Stops the specified audio channel.

<h4 id="StopMusic"></h4>

#### <code>Function StopMusic : [Int](Type-Int) ()</code>

Stops any music currently playing.
