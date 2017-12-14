# ad_BQ.mp4 视频处理命令行列表

## 点播基本操作

### meta

``` bash
$ ffprobe -print_format json -show_format -show_streams ad_BQ.mp4 -loglevel warning > ad_BQ_meta.json
```

### thumb

``` bash
ffmpeg  -ss 00:00:02  -i ad_BQ.mp4 -vframes 1 -y ad_BQ_thumb.jpeg -loglevel error
```

### transcode

- 转码并设置参数

``` bash
$ ffmpeg -i "ad.flv"  -s 624x352 -r 25 -vcodec h264 -acodec libvo_aacenc "ad.mp4" -y

$ ffmpeg -i "ad.flv"  -s 624x352 -r 25 -vcodec h264 -acodec libvo_aacenc "ad_600kb.mp4" -b:v 600kb -y
```

或

``` bash
$ ffmpeg -i "ad.flv"  -s 624x352 -r 25 -vcodec h264 -acodec aac -strict -2 "ad.mp4" -y
```

- 一次性转3份：标清、高清和低清

``` bash
ffmpeg -i ad.flv -s 720x480 ad_DV.mp4 -s 1280x720 ad_720p.mp4 -s 640x360 ad_low.mp4 -y -loglevel info
```

## 视频编辑：滤镜技术

### 水印

- 图片水印

``` bash
ffmpeg -i ad_BQ.mp4 -vf "movie=logo.png [watermark]; [in][watermark] overlay=main_w-overlay_w-10:main_h-overlay_h-10 [out]" ad_BQ_logo.mp4 -y
```
