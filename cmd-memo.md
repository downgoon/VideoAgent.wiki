# 命令速查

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

- 转码同时加水印

``` bash
ffmpeg -i "ad.flv" -s 720x480 -aspect 16:9 -vcodec h264 -acodec libvo_aacenc -vf "movie=logo.png [logo]; [in][logo] overlay=main_w-overlay_w-80:main_h-overlay_h-80 [out]" -f mp4 "ad_trans_logo.mp4" -y
```

- 文字水印

``` bash
ffmpeg -i ad_BQ.mp4 -vf "drawtext=fontfile=cuheisong.ttf: text='（浙）医广（2015）（网络）第1004号':x=460:y=10:fontsize=10:fontcolor=gray@0.6"  ad_BQ_text.mp4 -y
```

- 画中画连麦

``` bash
ffmpeg -i ad_BQ.mp4 -vf "movie=ad_inner.mp4 [lianmai]; [in][lianmai] overlay=main_w-overlay_w-20:main_h-overlay_h-20 [out]" ad_BQ_lianmai.mp4 -y
```
