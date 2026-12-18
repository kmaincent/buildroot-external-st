# Using camera

Applicable platforms: STM32MP257F-EV1, STM32MP135F-DK, STM32MP257F-DK,
STM32MP235F-DK, STM32MP215F-DK.

Video from the camera can be tested in the *demo* configuration, with
the *yavta* and *GStreamer* tools.

First you have to configure Video4Linux using the `media-ctl` command.
The configuration depends on your camera:

## Capture size

The camera pipeline scales the sensor image in the `dcmipp_main_postproc`
entity. Its output size is a free parameter within the hardware limits.
This document uses the display size, so the live preview needs no
rescaling. Applications can pick another size.

The display size is the mode of the connected panel. The example below
is for the STM32MP257F-DK board and its LVDS panel. List the display
connectors with:

```
# modetest -c
Connectors:
id	encoder	status		name		size (mm)	modes	encoders
37	0	connected	LVDS-1         	156x92		1	36
  #0 1024x600 60.01 1024 1174 1195 1345 600 624 645 669 54000 flags: ; type: preferred, driver
  props:
	...
```

On this example, the capture size is 1024x600, and the connector id is 37.
Export the values, they are used by the commands below:

```
export CAM_WIDTH=1024
export CAM_HEIGHT=600
export KMS_CONNECTOR_ID=37
```

## IMX335 Sensor (MB1854 camera board)

Applicable platforms: STM32MP257F-EV1, STM32MP257F-DK, STM32MP235F-DK,
STM32MP215F-DK.

The sensor outputs 2592x1944 raw Bayer frames, demosaiced by the ISP to
RGB888, then scaled down by the post-processor to the capture size.

The sensor I2C bus and the raw Bayer format depend on the board: the
entity is `imx335 1-001a` with `SRGGB10_1X10` on the STM32MP257F-EV1, or
the STM32MP257F-DK and `imx335 0-001a` with `SRGGB12_1X12` on the
STM32MP215F-DK. List the actual sensor entity and format with
`media-ctl -d platform:48030000.dcmipp -p` (look for the `imx335` entity
and its `pad0` format), then configure the pipeline with `$CAM_WIDTH` x
`$CAM_HEIGHT` and the format reported by the sensor (`$BAYER`,
`$SENSOR_WIDTH`, `$SENSOR_HEIGHT` below):

```
#
media-ctl -r
media-ctl -d platform:48030000.dcmipp -l '"48020000.csi":1->"dcmipp_input":0[1]'
media-ctl -d platform:48030000.dcmipp -l "'dcmipp_input':2->'dcmipp_main_isp':0[1]"
media-ctl -d platform:48030000.dcmipp --set-v4l2 "'imx335 X-XXXX':0[fmt:$BAYER/$SENSOR_WIDTHx$SENSOR_HEIGHT]"
media-ctl -d platform:48030000.dcmipp --set-v4l2 "'48020000.csi':1[fmt:$BAYER/$SENSOR_WIDTHx$SENSOR_HEIGHT]"
media-ctl -d platform:48030000.dcmipp --set-v4l2 "'dcmipp_input':2[fmt:$BAYER/$SENSOR_WIDTHx$SENSOR_HEIGHT field:none]"
media-ctl -d platform:48030000.dcmipp --set-v4l2 "'dcmipp_main_isp':1[fmt:RGB888_1X24/$SENSOR_WIDTHx$SENSOR_HEIGHT field:none]"
media-ctl -d platform:48030000.dcmipp --set-v4l2 "'dcmipp_main_postproc':0[compose:(0,0)/$CAM_WIDTHx$CAM_HEIGHT]"
media-ctl -d platform:48030000.dcmipp --set-v4l2 "'dcmipp_main_postproc':1[fmt:RGB888_1X24/$CAM_WIDTHx$CAM_HEIGHT]"
export main_capture_dev=$(media-ctl -d "platform:48030000.dcmipp" -e "dcmipp_main_capture")
```

## GC2145 Sensor (MB1897 camera board)

Applicable platform: STM32MP135F-DK

The GC2145 has no scaler stage: the capture size is fixed at the sensor
native 640x480.

```
#
media-ctl -d /dev/media0 --set-v4l2 "'gc2145 1-003c':0[fmt:RGB565_1X16/640x480 field:none]"
media-ctl -d /dev/media0 --set-v4l2 "'st-mipid02 1-0014':2[fmt:RGB565_1X16/640x480]"
media-ctl -d /dev/media0 --set-v4l2 "'dcmipp_input':1[fmt:RGB565_2X8_LE/640x480]"
media-ctl -d /dev/media0 --set-v4l2 "'dcmipp_dump_postproc':1[fmt:RGB565_2X8_LE/640x480]"
export main_capture_dev=$(media-ctl -d /dev/media0 -e "dcmipp_dump_capture")
```

## OV5640 Sensor (MB1723 camera board) (deprecated)

You first need to apply some changes to the Device Tree of the
STM32MP135-DK board, in order to change from the GC2145 sensor
(default) to the OV5640. The changes consist in:

1. Enabling the OV5640

2. Disabling the GC2145

3. Changing the description of the endpoints used for the camera
pipeline to connect the CSI-to-parallel bridge to the OV5640 instead
of the GC2145.

The changes are described in the patch at
https://gist.github.com/tpetazzoni/63f6c29337111d64a2cf35ed8d42104b.

```
#
media-ctl -d /dev/media0 --set-v4l2 "'ov5640 1-003c':0[fmt:RGB565_1X16/640x480@1/30 field:none]"
media-ctl -d /dev/media0 --set-v4l2 "'st-mipid02 1-0014':2[fmt:RGB565_1X16/640x480]"
media-ctl -d /dev/media0 --set-v4l2 "'dcmipp_input':1[fmt:RGB565_2X8_LE/640x480]"
media-ctl -d /dev/media0 --set-v4l2 "'dcmipp_dump_postproc':1[fmt:RGB565_2X8_LE/640x480]"
export main_capture_dev=$(media-ctl -d /dev/media0 -e "dcmipp_dump_capture")
```

## Capturing frames

Use for example the Yavta tool, which is integrated into the demo root
filesystem. Pass the capture size and format explicitly: `yavta`
exits with status 0 even when streaming fails to start, and a stale
capture format is silently rejected by the driver:

```
# yavta -F -s ${CAM_WIDTH}x${CAM_HEIGHT} -f RGB24 $main_capture_dev --capture=10
```

Use `-f RGB565` instead of `-f RGB24` with the GC2145 sensor. This
command captures 10 frames from the camera to `frame-*.bin` files.

You can list the available formats with the following command:
```
# yavta -l --enum-formats --enum-inputs $main_capture_dev
```

```
$ mv frame-000000.bin frame-000000.rgb
$ ffmpeg -s ${CAM_WIDTH}x${CAM_HEIGHT} -pix_fmt rgb24 -i frame-000000.rgb -f image2 -pix_fmt rgb24 frame0.png
```

Run these commands on your host computer to convert the rgb frame to a png
image.

## Live display preview

The frames can be displayed live on the panel with GStreamer:

```
# gst-launch-1.0 v4l2src io-mode=mmap device=$main_capture_dev ! \
    video/x-raw,format=$FORMAT,width=$CAM_WIDTH,height=$CAM_HEIGHT ! \
    kmssink connector-id=$KMS_CONNECTOR_ID
```

The `FORMAT` must match the capture format of the pipeline: `RGB`
(24-bit packed) with the IMX335 sensor, `RGB16` (RGB565) with the
GC2145 sensor. A mismatching format makes `v4l2src` fail to allocate
buffers (`Buffer pool activation failed`). `io-mode=mmap` selects the
V4L2 memory I/O method that works on this capture device.

The capture size must match the display mode: `kmssink` displays the
video at the size of the display mode and reports a negotiation error
for other sizes. Stop the preview with `Ctrl-C`.
