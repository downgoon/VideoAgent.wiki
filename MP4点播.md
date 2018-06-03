# MP4点播

## 需求分析

- [ ] Meta提取： ``ffmpeg -i ad_BQ.mp4 -loglevel info`` 或 ``ffprobe -print_format json -show_format -show_streams ad_BQ.mp4 -loglevel error``
- [ ] 缩略图截取：``ffmpeg  -ss 00:00:02  -i ad_BQ.mp4 -vframes 1 -y thumb.jpeg -loglevel error``
- [ ] 视频转码：``ffmpeg -i "ad.flv"  -s 624x352 -r 25 -vcodec h264 -acodec copy "ad.mp4" -y``
- [ ] Meta植入：``ffmpeg -i ad_DV.mp4 -metadata title='婚纱贴片' ad_DV_meta.mp4``


## 实验物料

- [ad.flv](http://opbs7gfa4.bkt.clouddn.com/video/ad.flv): 15秒贴片广告原始物料 FLV格式  24MB

- [ad_low.mp4](http://opbs7gfa4.bkt.clouddn.com/video/ad_low.mp4): 低清 640x360
- [ad_DV.mp4](http://opbs7gfa4.bkt.clouddn.com/video/ad_DV.mp4): 标清DV 720x480
- [ad_720p.mp4](http://opbs7gfa4.bkt.clouddn.com/video/ad_720p.mp4): 高清 1280x720

- [ad_BQ.mp4](http://opbs7gfa4.bkt.clouddn.com/video/ad_BQ.mp4): 15秒贴片广告 **标清版** 640KB
- [ad_GQ.mp4](http://opbs7gfa4.bkt.clouddn.com/video/ad_GQ.mp4): 15秒贴片广告 **高清版** 1MB

- [sample.m4a](http://opbs7gfa4.bkt.clouddn.com/video/sample.m4a): 一首m4a格式的音乐

## meta提取

### 用``ffprobe``提取

- 指令

``` bash
$ ffprobe -print_format json -show_format -show_streams ad_BQ.mp4 -loglevel warning
```

- 输出

``` json
"streams": [
        {
            "index": 0,
            "codec_name": "h264",
            "codec_long_name": "H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10",
            "profile": "High",
            "codec_type": "video", // 视频数据
            "codec_time_base": "1/50",
            "codec_tag_string": "avc1",
            "codec_tag": "0x31637661",
            "width": 624,
            "height": 352,
            "coded_width": 624,
            "coded_height": 352,
            "has_b_frames": 2,
            "sample_aspect_ratio": "352:351",
            "display_aspect_ratio": "16:9",
            "pix_fmt": "yuv420p",
            "level": 30,
            "chroma_location": "left",
            "refs": 1,
            "is_avc": "true",
            "nal_length_size": "4",
            "r_frame_rate": "25/1",
            "avg_frame_rate": "25/1",
            "time_base": "1/12800",
            "start_pts": 0,
            "start_time": "0.000000",
            "duration_ts": 192000,
            "duration": "15.000000",
            "bit_rate": "283022",
            "bits_per_raw_sample": "8",
            "nb_frames": "375",
            "disposition": {
                "default": 1,
                "dub": 0,
                "original": 0,
                "comment": 0,
                "lyrics": 0,
                "karaoke": 0,
                "forced": 0,
                "hearing_impaired": 0,
                "visual_impaired": 0,
                "clean_effects": 0,
                "attached_pic": 0,
                "timed_thumbnails": 0
            },
            "tags": {
                "language": "und",
                "handler_name": "VideoHandler"
            }
        },
        {
            "index": 1,
            "codec_name": "aac",
            "codec_long_name": "AAC (Advanced Audio Coding)",
            "profile": "LC",
            "codec_type": "audio",   // 音频数据
            "codec_time_base": "1/44100",
            "codec_tag_string": "mp4a",
            "codec_tag": "0x6134706d",
            "sample_fmt": "fltp",
            "sample_rate": "44100",
            "channels": 2,
            "channel_layout": "stereo",
            "bits_per_sample": 0,
            "r_frame_rate": "0/0",
            "avg_frame_rate": "0/0",
            "time_base": "1/44100",
            "start_pts": -10,
            "start_time": "-0.000227",
            "duration_ts": 658413,
            "duration": "14.930000",
            "bit_rate": "64756",
            "max_bit_rate": "64756",
            "nb_frames": "644",
            "disposition": {
                "default": 1,
                "dub": 0,
                "original": 0,
                "comment": 0,
                "lyrics": 0,
                "karaoke": 0,
                "forced": 0,
                "hearing_impaired": 0,
                "visual_impaired": 0,
                "clean_effects": 0,
                "attached_pic": 0,
                "timed_thumbnails": 0
            },
            "tags": {
                "language": "und",
                "handler_name": "SoundHandler"
            }
        }
    ],
    "format": {
        "filename": "ad_BQ.mp4",
        "nb_streams": 2, // 轨道数量：视频和音频
        "nb_programs": 0,
        "format_name": "mov,mp4,m4a,3gp,3g2,mj2",
        "format_long_name": "QuickTime / MOV",
        "start_time": "-0.000227",
        "duration": "15.000000",
        "size": "665233",
        "bit_rate": "354790",
        "probe_score": 100,
        "tags": {
            "major_brand": "isom",
            "minor_version": "512",
            "compatible_brands": "isomiso2avc1mp41",
            "encoder": "Lavf55.41.100"
        }
    }
```

从``format.nb_streams``看出有2个轨道：一个视频轨，另一个是音频轨。``streams[i].codec_type``取值是``audio``和``video``，表示音频和视频轨道。

### 用ffmpeg提取

- 指令

``` bash
$ ffmpeg -i ad_BQ.mp4
```

- 输出信息: stdout

``` yaml
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'ad_BQ.mp4':
  Metadata:
    major_brand     : isom
    minor_version   : 512
    compatible_brands: isomiso2avc1mp41
    encoder         : Lavf55.41.100
  Duration: 00:00:15.00, start: 0.000227, bitrate: 354 kb/s
    Stream #0:0(und): Video: h264 (High) (avc1 / 0x31637661), yuv420p, 624x352 [SAR 352:351 DAR 16:9], 283 kb/s, 25 fps, 25 tbr, 12800 tbn, 50 tbc (default)
    Metadata:
      handler_name    : VideoHandler
    Stream #0:1(und): Audio: aac (LC) (mp4a / 0x6134706D), 44100 Hz, stereo, fltp, 64 kb/s (default)
    Metadata:
      handler_name    : SoundHandler
```

**提示**: stdout的信息，并不是无结构的文本，实际上它遵循``yaml``语法。

- 异常信息: stderr

``` text
At least one output file must be specified
```

**提示**: 为什么会出现一个异常呢？说的是至少需要一个输出文件。实际上``ffmpeg``可以不转码，只输出metadata信息：

``` bash
$ ffmpeg -i ad_BQ.mp4 -f ffmetadata ad_BQ_meta.txt
$ cat ad_BQ_meta.txt

;FFMETADATA1
major_brand=isom
minor_version=512
compatible_brands=isomiso2avc1mp41
encoder=Lavf57.2.10
```

但是这个信息没有视频时长等信息，它是纯粹MP4封装格式中的metadata信息，没有视频轨道信息。

## 缩略图

``` bash
$ ffmpeg  -ss 00:00:02 -i ad_BQ.mp4 -vframes 1 -y ad_BQ_thumb.jpeg -loglevel error
```

表示在输入文件 ad_BQ.mp4的 第2秒（00:00:02）开始进行“转码”，但我们只转1帧（-vframes 1），并输出到ad_BQ_thumb.jpeg。
**提醒**: ffmpeg的参数顺序是严格的，比如这里的``-ss 00:00:02``必须放到``-i``的前面，才能表示作用于输入文件，否则就作用于输出文件了。

## 转码

### 不转码音频

- 转码：指定分辨率、帧率和编解码算法

``` bash
$ ffmpeg -i "ad.flv"  -s 624x352 -r 25 -vcodec h264 -acodec copy "ad.mp4" -y
```

- 转码：暗示码率

``` bash
$ ffmpeg -i "ad.flv"  -s 624x352 -r 25 -vcodec h264 -acodec copy "ad_600kb.mp4" -b:v 600kb -y
```

### 音频也转码

如果不转码音频，直接``-acodec copy``；如果转码音频，由于ffmpeg的``aac``还是实验室产品，尚未正式发布，需要要么``-acodec aac -strict -2``，要么改用其他``aac``实验``-acodec libvo_aacenc``。

``` bash
ffmpeg -i "ad.flv" -s 720x480 -aspect 16:9 -vcodec h264 -acodec aac -strict -2 -f mp4 -y "ad_aac.mp4"
ffmpeg -i "ad.flv" -s 720x480 -aspect 16:9 -vcodec h264 -acodec libvo_aacenc -f mp4 -y "ad_libvo_aacenc.mp4"
```

**重要提醒**
指定分辨率，帧率和编解码算法这3个要素后，实际上码率就大致是确定的，不是你想多少就多少。我们事后检验下ad_600kb.mp4文件，实际上码率依然是第一次转码的900kb/s。因为分辨率决定了每张图片有多大（多少个像素点），帧率决定了每秒钟要播放多少帧，这样每秒钟多少流量就已经确定了。但是视频的前后两个图片之间可以压缩，图片内不同部分也可以压缩，这个压缩算法就是codec。所以如果codec再确定，那码率就是确定的。

## meta提前

```
-movflags faststart
Run a second pass moving the index (moov atom) to the beginning of the file. This operation can take a while, and will not work in various situations such as fragmented output, thus it is not enabled by default.
```

默认情况下，MP4头，也就是``moov``节点，是在MP4文件后的。为了在线播放的时候，能够最先加载``moov``，以便边下边播，需要把``moov``放前面。



## meta植入

平时用音乐播放器播放一首歌的时候，mp3的文件名上并没有任何歌手和唱片公司的信息，但是播放器播的时候却会显示歌手信息。这是因为发行方把这些信息刻录到meta里面去了。但是这的meta并不是一个单独的轨道。

比如ad_DV.mp4是一段婚纱摄影广告公司的15秒贴片，现在我需要植入一些信息，新视频输出到 ad_DV_meta.mp4:

``` bash
$ ffmpeg -i ad_DV.mp4 -metadata title='婚纱贴片' -metadata author='downgoon' -metadata copyright='区影传媒' -metadata comment='KA广告主的视频' ad_DV_meta.mp4 -y
```

完成后对比前后两个视频的meta信息：

- 植入前

``` yaml
$ ffmpeg -i ad_DV.mp4

Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'ad_DV.mp4':
  Metadata:
    major_brand     : isom
    minor_version   : 512
    compatible_brands: isomiso2avc1mp41
    encoder         : Lavf57.2.100
  Duration: 00:00:15.00, start: 0.013288, bitrate: 1239 kb/s
    Stream #0:0(und): Video: h264 (High) (avc1 / 0x31637661), yuv420p, 720x480 [SAR 32:27 DAR 16:9], 1103 kb/s, 25 fps, 25 tbr, 12800 tbn, 50 tbc (default)
    Metadata:
      handler_name    : VideoHandler
    Stream #0:1(und): Audio: aac (LC) (mp4a / 0x6134706D), 44100 Hz, stereo, fltp, 128 kb/s (default)
    Metadata:
      handler_name    : SoundHandler
```

- 植入后

``` yaml
$ ffmpeg -i ad_DV_meta.mp4

Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'ad_DV_meta.mp4':
  Metadata:
    major_brand     : isom
    minor_version   : 512
    compatible_brands: isomiso2avc1mp41
    title           : 婚纱贴片        // 信息加在这里，并没有新开一个Stream
    encoder         : Lavf57.2.100
    comment         : KA广告主的视频
    copyright       : 区影传媒
  Duration: 00:00:15.00, start: 0.036281, bitrate: 1164 kb/s
    Stream #0:0(und): Video: h264 (High) (avc1 / 0x31637661), yuv420p, 720x480 [SAR 32:27 DAR 16:9], 1028 kb/s, 25 fps, 25 tbr, 12800 tbn, 50 tbc (default)
    Metadata:
      handler_name    : VideoHandler
    Stream #0:1(und): Audio: aac (LC) (mp4a / 0x6134706D), 44100 Hz, stereo, fltp, 128 kb/s (default)
    Metadata:
      handler_name    : SoundHandler
```

## 一次性处理

对于一个点播站点，我们可以一次性处理：提取meta，抓取缩略图和转码：




## 附录-1：转码时音频不支持AAC

### 一个由license导致的转码异常

>``ffmpeg -i "ad.flv" -s 720x480 -aspect 16:9 -vcodec h264 -acodec aac -f mp4 -y "ad_aac.mp4"``
> 当输入音频转码参数：``-acodec aac``是，提示错误：
> The encoder 'aac' is experimental but experimental codecs are not enabled, add '-strict -2' if you want to use it
> Alternatively use the non experimental encoder 'libvo_aacenc'.
> 原因是：``aac``编码没有正式发布，只是一个实验室性的。

官方关于这个问题的解释：[I get an error about experimental codecs](http://trac.ffmpeg.org/wiki/Encode/AAC#Igetanerroraboutexperimentalcodecs.Whatdoesthismean)

为什么ffmpeg的``aac``音频编码还只是一个实验室产品呢？社区反馈情况是：低码率压缩时，音频根本没法听。

>``Advanced Audio Coding`` (AAC) is **the successor format to MP3**, and is defined in MPEG-4 part 3 (ISO/IEC 14496-3). It is often used within an MP4 container format; for music the .m4a extension is customarily used. The second-most common use is within MKV (Matroska) files because it has better support for embedded text-based soft subtitles than MP4. The examples in this guide will use the extensions MP4 and M4A.

>高级音频编码（AAC）是 **MP3的后继格式**，在MPEG-4第3部分（ISO / IEC 14496-3）中进行了定义。它经常以MP4容器格式使用;对于音乐，通常使用.m4a扩展名。第二个最常见的用途是MKV（Matroska）文件，因为它比MP4更好地支持嵌入的基于文本的软字幕。本指南中的示例将使用扩展名MP4和M4A。

- [sample.m4a](http://opbs7gfa4.bkt.clouddn.com/video/sample.m4a): 一首m4a格式的音乐

>FFmpeg supports two AAC-LC encoders (aac and libfdk_aac) and one HE-AAC (v1/2) encoder (libfdk_aac). **The license of libfdk_aac is not compatible with GPL, so the GPL does not permit distribution of binaries containing incompatible code when GPL-licensed code is also included**. Therefore this encoder have been designated as "non-free", and you cannot download a pre-built ffmpeg that supports it. This can be resolved by compiling ffmpeg yourself.

### 办法1：add '-strict -2'

增加``-strict -2``参数，强制使用``aac``:

``` bash
ffmpeg -i "ad.flv" -s 720x480 -aspect 16:9 -vcodec h264 -acodec aac -strict -2 -f mp4 -y "ad_aac.mp4"
```

如果不想加``-strict -2``，也可以重新编译：``configurate --enable-libfaac --enable-nonfree && make && make install``。


### 办法2：改用``libvo_aacenc``

``` bash
ffmpeg -i "ad.flv" -s 720x480 -aspect 16:9 -vcodec h264 -acodec libvo_aacenc -f mp4 -y "ad_libvo_aacenc.mp4"
```

转码后，显示的meta: ``Stream #0:1(und): Audio: aac (LC) (mp4a / 0x6134706D), 44100 Hz, stereo, fltp, 128 kb/s (default)``

### 办法3：开源的``libfdk-aac``

开源的``libfdk-aac``是一个第三方的工具，需要对``ffmpeg``重新编译。

### 办法4：copy

提取meta的时候，看一下音频是否已经是``aac``的。这样可以只转码视频，不转码音频，音频直接拷贝就可以。

``` bash
$ ffmpeg -i "ad.flv"  -s 624x352 -r 25 -vcodec h264 -acodec copy "ad_600kb.mp4" -b:v 600kb -y
```
