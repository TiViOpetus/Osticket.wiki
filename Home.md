# OSTicket-sovellus

_OSTicket on palvelupyyntöjen hallintaa tarkoitettu avoimen lähdekoodin sovellus. Se asennetaan Linux-virtuaalikoneeseen._

# Hyper-V virtuaalikone
Palvelupyyntöjen hallintajärjestelmä asennetaan **Debian 12**-virtuaalikoneeseen. Hyper-V-koneen asetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
RAM | 4 GB
CPU / ydin | 3 kpl
Levytila | 20 GB
Verkkoliitäntä | NatSwitch
Secure Boot | Microsoft UEFI Certificate Authority
Kiintolevy | Helpdesk.vhdx
DVD-asema | `M:\lnx\Debian\debian-12.7.0-amd64-netinst.iso`

![image](https://github.com/user-attachments/assets/28a67e4d-53b5-4e2b-b97d-4ec38cadaa3a)

Nimetään virtuaalikone (1) valitaan tallennus hakemisto (2) ja painetaan Next-painiketta (3).

![image](https://github.com/user-attachments/assets/1c4e3614-8aaa-4d5c-9efd-361fb6811b59)

Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneiksi (Generation 2).

![image](https://github.com/user-attachments/assets/6dad1014-29fb-4017-885d-5e5e558f69e9)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan dynaaminen muistin kasvatus. Tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset.

![image](https://github.com/user-attachments/assets/5296ac82-5f19-4985-ae30-52f5c909f41e)

Valitaan tarkoitukseen soveltuva virtuualikytkin. `Bridged`-verkko mahdollistaa virtuaalikoneen kytkemisen suoraan todelliseen lähiverkkoon. Virtuaalikoneelle on silloin annettava oikassa verkossa toimivat IP-asetukset. `NatSwitch` mahdollistaa sen, että virtuaalikoneella on jokin muu kuin oikean verkon IP-osoite. Kun kone liikennöi Internettiin, sen IP-osoitteen tilalle annetaan oikean koneen IP-osoite. `Default Switch`-asetusta voi kokeilla, mikäli `NatSwitch`-asetuksella ei saa yhteyttä Internettiin.

![image](https://github.com/user-attachments/assets/e30fe802-35eb-4835-92ac-03299e522e13)

Virtuaalikoneelle määritellään kiintolevy, joka voidaan luodan samalla kuin virtuaalikone (1) tai virtuaalikone voi käyttää aiemmin luotua levyä (2) tai se voidaan luoda myöhemmin (3). 

> :warning: Oletuksena kiintolevyn koko on 127 GB, levyn koko OSTickettille voi olla esim 20 GB.

![image](https://github.com/user-attachments/assets/9694efcb-bb04-4f5a-9fb1-ef853bf5627a)

Lopuksi määritellään, mistä virtuaalikoneen käyttöjärjestelmän asennusmedia löytyy. Usein on järkevää valita myöhemmin tapahtumva asennus (1). Asennuksen voi tehdä myös oikealta DVD-asemalta tai ISO-tiedostosta (2), levykkeeltä (3) tai verkon asennuspalvelimelta (4).

```
Name: HelpDeskMV
Generation: Generation 2
Memory: 4096 MB
Network: NatSwitch
Hard Disk: D:\Hyper-V\HelpDeskMV.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed at a later time
```
## Asetusten korjaaminen

![image](https://github.com/user-attachments/assets/e275dc2b-08c6-45a3-9ea0-fb526e7a0356)

![image](https://github.com/user-attachments/assets/74547988-9d26-4419-afc5-84b0439d57aa)

> :warning: DVD-asema ei toimi, jos asennusmedia lisätään jälkikäteen. Valitse siis asennusmedian sijainti luontivaiheessa. DVD-aseman toimimattomuus johtuu siitä, että käynnistysjärjestys asettaa verkkokäynnistyksen (PreBoot Execution Environment, PXE) ensimmäiseksi laitteeksi, josta käyttöjärjestelmää etsitään. Sille ei ole määritelty aikakatkaisua (timeout), joten virtuaalikoneen käynnistyminen jumittuu tähän vaiheeseen. `Firmware`-kuvakkeen avulla voi avata ikkunan, jossa DVD-asema saadaan siirrettyä ennen verkkokorttia, jolloin käynnistys onnistuu.

![image](https://github.com/user-attachments/assets/224c8dcb-6a43-4bb5-bcb5-70d66d639796)

Valitse `Firmware` (1), DVD-asema (2) ja siirrä se verkkokortin yläpuolelle (3).



