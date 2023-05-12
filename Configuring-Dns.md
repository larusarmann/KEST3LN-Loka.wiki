# bind9
ég notaði Dns serverinn bind9. Það fyrsta sem ég gerði var að stilla skránna `/etc/default/bind9`.

![alt text](https://github.com/larusarmann/KEST3LN-Loka/blob/main/assets/ResolvConf.PNG)

Eftir þessar stillinar endurræsti ég bind9 með `sudo systemctl restart bind9`.

Næst fer ég í options skjalið til þess að skilgreina alla "trusted" ip tölurnar. Þessar ip tölur eru að sjálfsögðu að clientunum og servernum. Síðar fór ég aðeins neðar í skránna í stillingarnar þar sem ég sett recursion á og segi hvar Dns á að hlusta eftir virkni.

![alt text](https://github.com/larusarmann/KEST3LN-Loka/blob/main/assets/NamedOptions.PNG)

Næst er haldið í `/etc/bind/named.conf.local` þar sem dns svæðin verða skilgreind. Þarna verður bæði skilgreint forward zone og reverse zone. 

![alt text](https://github.com/larusarmann/KEST3LN-Loka/blob/main/assets/NamedLocal.PNG)

Síðar er farið í það að búa til "forward zone" skránna. Hún mun heita `/etc/bind/zones/db.ddp.is`. Í þeirri skrá eru ýmsar stillingar sem segja tölvuni hvað á að gera með domain sem hefur .ddp.is.

![alt text](https://github.com/larusarmann/KEST3LN-Loka/blob/main/assets/NamedForward.PNG)

Eftir það er farið í "reverse zone" skránna. Hún mun heita `/etc/bind/zones/db.10.10`. Í þeirri skrá eru ýmsar stillingar sem segja tölvunni hvað á að gera með ip addressur sem byrja 10.10.

![alt text](https://github.com/larusarmann/KEST3LN-Loka/blob/main/assets/NamedReverse.PNG)

Eftir þetta er bind9 uppsetningu lokið. bind9 er endurræst og fær sérstakt leyfi fyrir firewall.

`sudo systemctl restart bind9`, `sudo ufw allow Bind9`

***

# Stillingar á netplan
Núna byrja stillingarnar á netplaninu svo hinar tölvurnar geta fundið dns serverinn og notað hann. Það sem fyrst er gert er að stilla skjalinu `/etc/netplan/00-private-nameserver.yaml`. Þar koma aðeins einfaldar stillingar s.s. hvaða ip tala hefur dns serverinn og hvað domain nafnið er.

![alt text](https://github.com/larusarmann/KEST3LN-Loka/blob/main/assets/Netplan.PNG)

Síðan er gert `sudo netplan try` til þess að gá hvort að það virki. Eftir það er það komið. Ekkert þarf að eiga við clientin þar sem dhcp sagði hvaða dns server þeir eiga að nota.

![alt text](https://github.com/larusarmann/KEST3LN-Loka/blob/main/assets/PingTestDns.PNG)

