
Step 1: Flash the Firmware onto Your EX6150 v2

Inside the extracted folder, you will see two firmware files:
• If currently on stock Netgear firmware: Log into the Netgear web UI -> Settings > Firmware Update -> upload ...-squashfs-factory.img.
• If already running OpenWrt: Copy ...-squashfs-sysupgrade.bin to /tmp/ via scp and run sysupgrade -n /tmp/openwrt-25.12.6-ipq40xx-generic-netgear_ex6150v2-squashfs-sysupgrade.bin.
(Reminder: Because -luci was stripped to save flash space for CUPS, you will configure OpenWrt via SSH at ssh root@192.168.1.1 once it reboots.)

Step 2: Connect the EX6150 v2 to Your LAN

1. Set a root password & LAN IP (plug your Mac into the EX6150 v2's Ethernet port, set your Mac's Ethernet IP manually to 192.168.1.10, and ssh root@192.168.1.1):sh
passwd
uci set network.lan.proto='dhcp'
uci commit network
/etc/init.d/network restart
Use code with caution.
(If connecting the EX6150 v2 via Wi-Fi instead of Ethernet, configure wireless in /etc/config/wireless as a sta client on lan and remove the wifi-device disabled='1' flag.)
2. Plug the EX6150 v2 into your main router, find its new DHCP IP from your main router's client list, and SSH back into root@<ex6150-ip>.

Step 3: Configure CUPS (RAM Spooling + Remote Web Admin)

1. Redirect CUPS spool/cache directories to /tmp (RAM) so incoming iOS/macOS print jobs never wear out or fill the 16 MB flash:sh
cat << 'EOF' >> /etc/cups/cups-files.conf
TempDir /tmp/cups
RequestRoot /tmp/cups
CacheDir /tmp/cups/cache
StateDir /tmp/cups/state
EOF
Use code with caution.
2. Enable remote LAN access to the CUPS web interface (http://<ex6150-ip>:631):sh
cupsctl --remote-admin --remote-any --share-printers
sed -i 's/Listen localhost:631/Port 631/' /etc/cups/cupsd.conf
/etc/init.d/cupsd enable
/etc/init.d/cupsd restart
Use code with caution.
3. Add your printer in CUPS:
	• Open http://<ex6150-ip>:631/admin in Safari/Chrome on your Mac (log in with root and the password you set in Step 2).
	• Click Add Printer -> select your network printer (or choose AppSocket/HP JetDirect and enter socket://<printer-ip>:9100, or Internet Printing Protocol (ipp) with ipp://<printer-ip>/ipp/print).
	• Give it a short, no-space Name (for example: OfficePrinter), check Share This Printer, and select Raw -> Raw Queue (en) (or an IPP Everywhere PPD if your printer supports PDF/PWG).

Step 4: Advertise AirPrint via Avahi

Create /etc/avahi/services/airprint.service so iPhones, iPads, and Macs discover the CUPS queue natively as an AirPrint printer (replace OfficePrinter with the exact queue name you created in Step 3):
sh
cat << 'EOF' > /etc/avahi/services/airprint.service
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
