# Setja upp dhcp á Ubuntu server
Ég installaði isc-dhcp-server. Eftir að package var installaður fór ég í file `/etc/dhcp/dhcpd.conf` til að stilla dhcp. ég uncommentaði authoritative svo  dhcp viti að hann sé eini á servernum. Síðan fer ég neðar og stilli subnet.

![alt text](https://github.com/larusarmann/KEST3LN-Loka/blob/main/assets/dhcpd_conf.PNG)

skrifa addressurnar sem dhcp á að gefa út er fer frá 10.10.0.1 til 10.10.0.13. Síðan skrifa ég `sudo systemctl restart isc-dhcp-server.service` til þess að restarta dhcp.

![alt text](https://github.com/larusarmann/KEST3LN-Loka/blob/main/assets/DhcpLeaseList.PNG)
