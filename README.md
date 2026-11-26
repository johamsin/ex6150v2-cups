### What Is Baked Inside This Image
* **Full `cups` (`cupsd`, backends, libraries) + `avahi-daemon`** pre-installed in SquashFS.
* **5 GHz Wi-Fi Client (ssi/password)** on `radio1` (`wwan`) + static `192.168.55.1` on the Ethernet port (`lan`) configured automatically via `/etc/uci-defaults/99-airprint-setup`.
* **CUPS + Avahi AirPrint (`HP P4014`, `Color=F`, `socket://192.168.55.2:9100`, RAM spooling in `/tmp/cups`)** enabled and active from the very first boot.
* Outputs both **`...-squashfs-factory.img`** and **`...-squashfs-sysupgrade.bin`** inside `ex6150v2-hp-p4014-airprint-firmware.zip`.
