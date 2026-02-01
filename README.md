# DKMS hid-elecom patch
Because I need this patch for some mouse buttons on my Elecom Huge, I created this patch. The Linux-lts kernel doesn't have the latest update with the fixes and the normal Linux kernel has some issues for me, it should contain all the files necessary to apply the driver patch.
```bash
sudo dkms add .
sudo dkms build hid-elecom/1.0
sudo dkms install hid-elecom/1.0
```
