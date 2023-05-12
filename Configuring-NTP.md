# Stilling á Ntp server
fór í `/etc/ntp.conf` og breytti NTP pool serverana í servera sem eru nálægt þér svo tíminn sé nákvæmt. 

![alt text](https://github.com/larusarmann/KEST3LN-Loka/blob/main/assets/NtpConf.PNG)

Eftir það á að restarta NTP með `sudo service ntp restart` skipuninni og gáðu hvort allt virki með `sudo service ntp status`.

![alt text](https://github.com/larusarmann/KEST3LN-Loka/blob/main/assets/NtpStatus.PNG)

síðan leyfa Ntp að stofna tengingar í gegnum firewall með `sudo ufw allow from any to any port 123 proto udp` skipuninni.

***

# Stillingar á Ntp client.

Til þess að samstilla client og server þarftu að bæta við einni línu í `/etc/hosts/`. Línan er _ip_adddress  NTP-server-host_. Svo að klukkan er aðeins stjórnuð af NTP servernum þá skrifaru _sudo timedatectl set-ntp off_. Þessi skipun slekkur á klukkunni í clientinum svo NTP serverinn er sá eini sem segir hvað tíminn er. Þegar þú ert búinn að gera þetta geturu prófað tenginguna með _sudo ntpdate NTP-server-host_ skipuninni.

