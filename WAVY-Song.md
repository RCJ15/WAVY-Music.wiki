**Summary:** *"A [Scriptable Object](https://docs.unity3d.com/Manual/class-ScriptableObject.html) that contains data about a single song stored in the [WAVY Song List](https://github.com/RCJ15/WAVY-Music/wiki/WAVY-Song-List)"*

To create a WAVY Song, right click in your project window and go to "Create/WAVY Song".

# Scripting
## Fields
public string DisplayName { get; }<br>
<br>
public [AudioClip](https://docs.unity3d.com/ScriptReference/AudioClip.html) SongClip { get; }<br>
<br>
public bool HaveTracks { get; }<br>
public [AudioClip](https://docs.unity3d.com/ScriptReference/AudioClip.html)[] SongTracks { get; }<br>
<br>
public WavMetadata Metadata { get; }<br>
public bool HaveLoop { get; }<br>
public double LoopPoint { get; }<br>
<br>
public bool HaveLoopStartPoint { get; }<br>
public double LoopStartPoint { get; }<br>
<br>
public bool InSongList { get; }<br>
<br>
public bool HaveSongEvents { get; }<br>
public List<[WAVYSong.Event](https://github.com/RCJ15/WAVY-Music/wiki/WAVYSong.Event)> SongEvents { get; }<br>
public Action<string> OnEventTrigger { get; }<br>

## Properties
public int TrackCount { get; }<br>
<br>
public float Time { get; set; }<br>

## Methods
public void Play(params int[] enabledTracks)<br>
public void PlayScheduled(double scheduledTime, params int[] enabledTracks)<br>
public void Stop(float fadeDuration = 0)<br>
public void InterruptStopping()<br>
public void SetTracks(float fadeDuration, params int[] enabledTracks)<br>
public void SetTrackVolume(float volume, params int[] tracks)<br>
public void FadeTrack(int track, float duration, float targetVolume, Action onFinish = null)<br>