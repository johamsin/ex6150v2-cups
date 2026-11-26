### What Is Baked Inside This Image
* **Full `cups` (`cupsd`, backends, libraries) + `avahi-daemon`** pre-installed in SquashFS.
* **5 GHz Wi-Fi Client (ssi/password)** on `radio1` (`wwan`) + static `192.168.55.1` on the Ethernet port (`lan`) configured automatically via `/etc/uci-defaults/99-airprint-setup`.
* **CUPS + Avahi AirPrint (`HP P4014`, `Color=F`, `socket://192.168.55.2:9100`, RAM spooling in `/tmp/cups`)** enabled and active from the very first boot.
* Outputs both **`...-squashfs-factory.img`** and **`...-squashfs-sysupgrade.bin`** inside `ex6150v2-hp-p4014-airprint-firmware.zip`.

<?xml version="1.0" standalone='no'?>
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
  <name replace-wildcards="yes">AirPrint OfficePrinter @ %h</name>
  <service>
    <type>_ipp._tcp</type>
    <subtype>_universal._sub._ipp._tcp</subtype>
    <port>631</port>
    <txt-record>txtvers=1</txt-record>
    <txt-record>qtotal=1</txt-record>
    <txt-record>Transparent=T</txt-record>
    <txt-record>URF=none</txt-record>
    <txt-record>rp=printers/OfficePrinter</txt-record>
    <txt-record>note=EX6150v2 AirPrint Bridge</txt-record>
    <txt-record>product=(GPL Ghostscript)</txt-record>
    <txt-record>printer-state=3</txt-record>
    <txt-record>printer-type=0x801046</txt-record>
    <txt-record>pdl=application/octet-stream,application/pdf,application/postscript,image/jpeg,image/png,image/urf</txt-record>
  </service>
</service-group>
EOF

/etc/init.d/avahi-daemon enable
/etc/init.d/avahi-daemon restart
