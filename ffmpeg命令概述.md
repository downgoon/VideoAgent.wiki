# ``ffmpeg`` 命令概述

## ``-loglevel``

``ffmpeg``可以指定日志级别。支持的日志级别有：

``` bash
$ ffmpeg -v -loglevel
"quiet","panic","fatal","error","warning","info","verbose","debug","trace"
```

----

## 命令行语法

>ffmpeg [options] [[infile options] -i infile]... {[outfile options] outfile}...

- 支持多个输入文件：一次命令，可以处理多个输入文件，相当于批处理。
- 内容输出格式：遵循``yaml``语法，并非无结构的文本。它既适合机器处理，又适合人类阅读。
- 参数的作用范围：有些参数是全局的，多个输入文件都适用；用些参数是只针对其中一个输入文件的。比如``-loglevel warning``就是一个全局参数。
- 参数顺序是严格的：参数要作用于哪个文件（包括哪个输入文件或哪个输出文件），都必须放它前面。

### 一次输入多个文件

比如一次性查看``ad_BQ.mp4``视频和``ad_BQ_thumb.jpeg``图片的meta信息：

``` bash
$ fmpeg -i ad_BQ.mp4 -i ad_BQ_thumb.jpeg -loglevel info
```

输出信息会有两个``Input``，分别编号为0和1：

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

Input #1, image2, from 'ad_BQ_thumb.jpeg':
  Duration: 00:00:00.04, start: 0.000000, bitrate: 3244 kb/s
    Stream #1:0: Video: mjpeg, yuvj420p(pc, bt470bg/unknown/unknown), 624x352, 25 tbr, 25 tbn, 25 tbc
```

顺便说一句，``ffmpeg``的输出格式，不是简单的文本，其实它是结构化的，它遵循 [``yaml``语法](http://www.ruanyifeng.com/blog/2016/07/yaml.html?f=tt)，``yaml``的好处是既适合机器阅读，又适合人类阅读。

### 一次输出多个文件

在视频转码时，通常只需要``ffmpeg -i ad.flv ad.mp4``。但是不同用户家里的带宽不一样，为了保证每个用户都能流畅播放，往往一个视频源需要生成3份不同码率的视频，分别是低清、标清和高清。以便播放器能自适应选择。我们按 16:9 的宽高比（现在主流显示器，包括智能电视都是16:9的宽屏，很少4:3的了）生成3种分辨率：

``` bash
ffmpeg -i ad.flv -s 720x480 ad_DV.mp4 -s 1280x720 ad_720p.mp4 -s 640x360 ad_low.mp4 -y -loglevel info
```

### 参数的作用范围

``ffmpeg``的参数依据作用范围的不同，分为``全局参数``，``文件参数``，``视频文件参数``和``音频文件参数``。

以上面转码为例：

``` bash
ffmpeg -i ad.flv -s 720x480 ad_DV.mp4 -s 1280x720 ad_720p.mp4 -s 640x360 ad_low.mp4 -y -loglevel info
```

- 全局参数：``-y``表示输出文件直接覆盖。``-loglevel info``表示转码过程中日志级别。
- 文件参数：``-s 720x480``，``-s 1280x720``和``-s 640x360``都是只作用于紧随其后的输出文件的。


#### 视频专有参数

``` text
Video options:
-vframes number     set the number of video frames to output   【关键帧数量】
-r rate             set frame rate (Hz value, fraction or abbreviation) 【帧率】
-s size             set frame size (WxH or abbreviation)  【分辨率】
-aspect aspect      set aspect ratio (4:3, 16:9 or 1.3333, 1.7777)  【宽高比】
-bits_per_raw_sample number  set the number of bits per raw sample
-vn                 disable video  【去掉视频轨：比如把视频网站的内容转到FM音频网站】
-vcodec codec       force video codec ('copy' to copy stream) 【转换新的视频编码算法】
-timecode hh:mm:ss[:;.]ff  set initial TimeCode value.
-pass n             select the pass number (1 to 3)
-vf filter_graph    set video filters  【设置视频滤镜图（不是链结构，是图结构）】
-ab bitrate         audio bitrate (please use -b:a)  【暗示音频码率：-b:a】
-b bitrate          video bitrate (please use -b:v)  【暗示视频码率：-b:v】
-dn                 disable data  【去掉数据轨】
```

- 分辨率：-s 640x360
- 帧率：-r 25
- 编码算法：-vcodec codec
- 码率：-b:v 1024  或者可以携带单位 -b:v 1024K 或 -b:v 1M

#### 音频专有参数

``` text
Audio options:
-aframes number     set the number of audio frames to output
-aq quality         set audio quality (codec-specific)
-ar rate            set audio sampling rate (in Hz)
-ac channels        set number of audio channels
-an                 disable audio   【视频去掉声音】
-acodec codec       force audio codec ('copy' to copy stream)  【转换视频编码算法】
-vol volume         change audio volume (256=normal)
-af filter_graph    set audio filters 【滤镜】
```

#### 视/音均有参数

常见的视频和音频都有的参数：

``` text
-ss time_off        set the start time offset 【起始时间】
-t duration         record or transcode "duration" seconds of audio/video 【时长】
-metadata string=string  add metadata  【比如播放音乐的时候，有歌手信息等】
```

全部列表：

``` text
Per-file main options:
-f fmt              force format
-c codec            codec name
-codec codec        codec name
-pre preset         preset name
-map_metadata outfile[,metadata]:infile[,metadata]  set metadata information of outfile from infile
-t duration         record or transcode "duration" seconds of audio/video
-to time_stop       record or transcode stop time
-fs limit_size      set the limit file size in bytes
-ss time_off        set the start time offset
-sseof time_off     set the start time offset relative to EOF
-seek_timestamp     enable/disable seeking by timestamp with -ss
-timestamp time     set the recording timestamp ('now' to set the current time)
-metadata string=string  add metadata
-target type        specify target file type ("vcd", "svcd", "dvd", "dv" or "dv50" with optional prefixes "pal-", "ntsc-" or "film-")
-apad               audio pad
-frames number      set the number of frames to output
-filter filter_graph  set stream filtergraph
-filter_script filename  read stream filtergraph description from a file
-reinit_filter      reinit filtergraph on input parameter changes
-discard            discard
-disposition        disposition
```

### 参数的严格顺序

ffmpeg的参数顺序是严格的，比如下面的指令``-ss 00:00:02``必须放到``-i``的前面，才能表示作用于输入文件，否则就作用于输出文件了。

``` bash
$ ffmpeg  -ss 00:00:02 -i ad_BQ.mp4 -vframes 1 -y ad_BQ_thumb.jpeg -loglevel error
```

表示在输入文件 ad_BQ.mp4的 第2秒（00:00:02）开始进行“转码”，但我们只转1帧（-vframes 1），并输出到ad_BQ_thumb.jpeg。

----

## ffmpeg自身信息

- 版本: ``ffmpeg -version``

- 编译选项：大型项目都是模块化的，需要什么功能，编译的时候就加入什么模块，不需要的，就不要编译进去，否则太大了。如何显示自己当前安装的都有哪些模块呢？用``ffmpeg -buildconf``显示编译选项即可。

``` bash
$ ffmpeg -buildconf
configuration:
    --cc=/usr/bin/clang
    --prefix=/opt/ffmpeg
    --enable-libx264  // 支持H264
    --enable-libx265  // 支持H265
    --disable-ffplay  // 没有编译ffplay播放器
```

- 显示4大层次：一次性显示支持的封装格式、压缩算法、滤镜和传输协议。

``` bash
$ ffmpeg -formats -codecs -filters -protocols -loglevel warning
mp4 常见的封装格式
h264 常见的压缩算法
drawtext 常见的滤镜
http 常见的传输协议
```

## 参考资料

- [YAML语言教程](http://www.ruanyifeng.com/blog/2016/07/yaml.html?f=tt)：阮一峰对比``yaml``和``json``
- [ffmpeg output to multiple files simultaneously](https://stackoverflow.com/questions/12041077/ffmpeg-output-to-multiple-files-simultaneously)

## 视频转码、剪辑与拼接


``` bash

ffmpeg -i mine-raw.mov -s 960x544 -b:v 2M  mine-fit2.mp4 -y -loglevel info




ffmpeg -t 45 -i clip01-benpao-s45-raw.mp4 -s 960x544 -b:v 2M clip01-benpao-s45.mp4 -y -loglevel info


ffmpeg -t 47 -i fuge4-good.mov -s 960x544 -b:v 2M clip02-fuge1-s47.mp4 -y -loglevel info

ffmpeg -t 31 -i clip03-fendou-s31.mov -s 960x544 -b:v 2M   clip03-fendou-s31.mp4 -y -loglevel info



ffmpeg -i "concat:input1.mp4|input2.mp4|input3.mp4|input4.mp4" -c copy output10.mp4


Bad Cmd: ffmpeg -i "concat:clip01-benpao-s45.mp4|clip02-fuge1-s47.mp4|clip03-fendou-s31.mp4" -c copy clip-total3.mp4


Good Cmd: ffmpeg -f concat -safe 0 -i "concat:clip01-benpao-s45.mp4|clip02-fuge1-s47.mp4|clip03-fendou-s31.mp4" -c copy clip-total3.mp4

ffmpeg -f concat -safe 0 -i mylist.txt -c copy clip-total3.mp4



file './clip01-benpao-s45.mp4'
file './clip02-fuge1-s47.mp4'
file './clip03-fendou-s31.mp4'


ffmpeg -ss 00:00:47 -i fuge4-good.mov -s 960x544 -b:v 2M clip04-fuge2.mp4 -y -loglevel info


ffmpeg -f concat -safe 0 -i mylist.txt -c copy total4.mp4


ffmpeg -ss 00:00:05 -t 31 -i fuge2.mov -s 960x544 -b:v 2M clip05-fuge3.mp4 -y -loglevel info

ffmpeg -f concat -safe 0 -i mylist.txt -c copy total5.mp4

```