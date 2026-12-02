# Storage and machine logs

The W25Q64 flash exposes a FAT12 filesystem through the controller's USB Mass Storage interface. Device configuration and Energy Agent model data use reserved flash outside the mounted filesystem.

| Data | How to collect or retrieve it |
| --- | --- |
| Live timestamped events | Use `monitor.py` option **4**, or have an IoT module read USB CDC or the `Serial2` UART. |
| Messages captured during a TUI session | Use `monitor.py` option **27** while that session is open. |
| Machine-status samples | Use `monitor.py` option **5**, or run `gui.py`. Both write to `machine_status.csv` on the host. |
| Historical files already on FAT12 | Connect to a computer or IoT gateway with USB host support. Mount the USB Mass Storage volume, copy the files, then eject the volume. |

The current firmware's event logger emits to serial. Automatic log-file creation on FAT12 and historical file download over serial remain pending. An IoT gateway that only has a UART connection can collect the live stream and store it on the gateway.

To recreate the filesystem, first copy any files you need, then choose **36** in `monitor.py` and type `FORMAT`. The command reports progress over serial and erases files on the mounted volume.

Firmware references: [USB flash implementation](../src/UsbFlashDrive.cpp), [event output](../src/main.cpp), and [format command](../src/JsonCommandHandler.cpp).
