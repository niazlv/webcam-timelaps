# webcam-timelaps: time-lapse frames from an IP camera

Takes a snapshot from a network camera every few seconds and uploads it to an FTP server, one folder per day. Turn a folder into a time-lapse video with one `ffmpeg` command.

**По-русски:** программа для таймлапса с IP-камеры. Снимает кадр по таймеру и складывает снимки на FTP, по папке на день. Видео из папки собирает `ffmpeg`, команда ниже.

Written in Go. A home project, last touched in 2024 and not meant for production.

## Cameras

| `cam.type` | Camera | How the frame is taken |
|---|---|---|
| `ipcam-axis` | Axis | over HTTP, with resolution and compression settings |
| `ipcam-dlink` | D-Link | `http://<ip>/dms` |
| `ipcam-android` | an Android phone running [IP Webcam](https://play.google.com/store/apps/details?id=com.pas.webcam) | `http://<ip>/photo.jpg` |
| `usb` | USB webcam on Linux | `fswebcam`, see the limits below |

## Install

You need Go 1.21 or newer and `wget`.

```sh
git clone https://github.com/niazlv/webcam-timelaps.git
cd webcam-timelaps
go build -o timelapse ./cmd/time-lapse
```

## Configure

Copy the sample config and edit the copy:

```sh
cp config/config.yaml config/my_config.yaml
```

Set the camera type and address, `delay` (seconds between frames), `storage.type: "ftp"` and the FTP login. Then run `./timelapse`.

Frames are named `cam1_15-04-05.jpg` (the time of day) and go into a folder named after the date, `MM-DD-YYYY`.

## Make the video

Download a day's folder and run:

```sh
ffmpeg -framerate 25 -pattern_type glob -i '05-23-2024/cam1_*.jpg' -pix_fmt yuv420p timelapse.mp4
```

With a frame every 5 seconds, an hour of shooting becomes about 29 seconds of video.

## Limits

- `storage.type: "local"` works only for a USB webcam: it always calls `fswebcam` at 640x480 and writes to a path fixed in `cmd/time-lapse/main.go`. Change the path there before using it.
- The daily video and sending it to Telegram are written but switched off in the code.
- WebDAV and SMB storage are not connected yet.

## License

MIT, see [LICENSE](LICENSE). Issues and pull requests are welcome.
