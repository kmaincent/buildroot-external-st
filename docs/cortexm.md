# Use the Firmware examples for the Cortex M4 or Cortex M33

Applicable platforms: STM32MP157D-DK1, STM32MP157F-DK2, STM32MP257F-EV1,
STM32MP257F-DK, STM32MP235F-DK, STM32MP215F-DK.

The different platforms have different Cortex M family coprocessor:
* STM32MP15* : Cortex M4
* STM32MP2* : Cortex M33

The Firmware examples for the CM4 from [STM32CubeMP1](https://github.com/STMicroelectronics/STM32CubeMP1.git)
or the CM33 from [STM32CubeMP2](https://github.com/STMicroelectronics/STM32CubeMP2.git)
are enabled in the *demo* configuration.
All examples built are installed in the path `/usr/lib/Cube-M4-examples/`
or `/usr/lib/Cube-M33-examples/`

## Cortex M4
We will use the *GPIO_EXTI* application for the example as it is easy to
test.

```
# cd /usr/lib/Cube-M4-examples/GPIO_EXTI/
# ./fw_cortex_m4.sh start
fw_cortex_m4.sh: fmw_name=GPIO_EXTI.elf
[  284.342266] remoteproc remoteproc0: powering up m4
[  284.346258] remoteproc remoteproc0: Booting fw image GPIO_EXTI.elf, size
197496
[  284.353331] remoteproc remoteproc0: header-less resource table
[  284.358929] remoteproc remoteproc0: no resource table found for this
firmware
[  284.366048] remoteproc remoteproc0: header-less resource table
[  284.371881] remoteproc remoteproc0: remote processor m4 is now up
```

This run the *GPIO_EXTI* example on the Cortex M4 processor.
Test the behavior of the CM4 application by Pushing the *USER1* button to
toggle the state of the *LED7*.

```
# ./fw_cortex_m4.sh stop
fw_cortex_m4.sh: fmw_name=GPIO_EXTI.elf
[  293.167161] remoteproc remoteproc0: warning: remote FW shutdown without
ack
[  293.172769] remoteproc remoteproc0: stopped remote processor m4
```

To stop the example running on the M4 processor.

## Cortex M33
We will use the *OpenAMP_TTY_echo* application for the example as it is easy
to test.

```
# /usr/lib/Cube-M33-examples/OpenAMP_TTY_echo/fw_cortex_m33.sh start
fw_cortex_m33.sh: fmw_name=OpenAMP_TTY_echo_CM33_NonSecure_sign.bin
[   18.436576] remoteproc remoteproc0: powering up m33
[   18.554765] remoteproc remoteproc0: Booting fw image OpenAMP_TTY_echo_CM33_NonSecure_sign.bin, size 153148
[   18.559710] rproc-virtio rproc-virtio.1.auto: assigned reserved memory node vdev0buffer@812fa000
[   18.568169] virtio_rpmsg_bus virtio0: rpmsg host is online
[   18.573088] rproc-virtio rproc-virtio.1.auto: registered virtio0 (type 7)
[   18.579978] remoteproc remoteproc0: remote processor m33 is now up
[   19.267503] virtio_rpmsg_bus virtio0: creating channel rpmsg-tty addr 0x400
[   19.277735] virtio_rpmsg_bus virtio0: creating channel rpmsg-tty addr 0x401
[   19.279321] rpmsg-tty virtio0.rpmsg-tty.-1.1025: new channel: 0x400 -> 0x400!
[   19.279321] rpmsg-tty virtio0.rpmsg-tty.-1.1026: new channel: 0x401 -> 0x401!

```

This run the *OpenAMP_TTY_echo* example on the Cortex M33 processor which
creates two virtual UARTs, `/dev/ttyRPMSG0` and `/dev/ttyRPMSG1`, backed by
rpmsg channels. Everything written to a channel is echoed back by the
firmware.

Test the behavior of the CM33 application by sending a message on each
virtual UART and checking it is echoed back:

```
# stty -onlcr -echo -F /dev/ttyRPMSG0
# cat /dev/ttyRPMSG0 &
# stty -onlcr -echo -F /dev/ttyRPMSG1
# cat /dev/ttyRPMSG1 &
# echo "Hello Virtual UART0" > /dev/ttyRPMSG0
# echo "Hello Virtual UART1" > /dev/ttyRPMSG1
Hello Virtual UART0
Hello Virtual UART1
```

```
# /usr/lib/Cube-M33-examples/OpenAMP_TTY_echo/fw_cortex_m33.sh stop
[  687.728373] remoteproc remoteproc0: stopped remote processor m33
```

To stop the example running on the M33 processor.
