# Video

The client's movies are CRI USM files in `Resource/Movie/{Common,Item,Emotion}.m2d` (371 files; `PackSet` reads their
XOR-stored entries). `UsmFile` demuxes the chunks: the `CRID` directory, then per stream a `@UTF` header table
(`VIDEO_HDRINFO`: size, `framerate_n / framerate_d`, `total_frames`, `mpeg_dcprec`) and the data payloads. Every
`@SFV` stream is MPEG-1 video from TMPGEnc with 11-bit intra DC precision. The stream says so in its user data
(`IDCPREC`), which plain MPEG-1 decoders ignore. `Mpeg1Decoder` is pl_mpeg's video decoder in C#, extended with the DC
precision and with the last reference frame after trailing B frames, so it returns the header's frame count. 44 of the
371 files (the 1080p story movies and some item movies) also carry `@SFA` ADX audio, which is not decoded.

In the game, `VideoPlayerNode` (game/video) plays a movie by file name, as `VideoPlayer.play` does. A worker thread
decodes ahead (`VideoPlayback`). Each new frame's Y, Cb and Cr planes go up as three L8 textures, and
`shaders/yuv_video.gdshader` converts them (BT.601). The clock is the header's frame rate.

```
var player = new VideoPlayerNode { Size = new Vector2(320, 240) };
parent.AddChild(player);
player.Play(packs, "jobPreview_80.usm", loop: true);    // false if the movie is missing
player.Finished += ...;                                  // end of a non-looping movie
```
