# Käyttöjärjestelmä 
käyttöjärjestelmäksi on otettu kaksi vaihtoehtoa:  

Käyttöjärjestelmä A on 64 bittinen Windows 10 Enterprise 22H2 (`I?ms?KJ?EN?SW_DVD9_Win_Pro_10_22H2_64BIT_English_Pro_Ent_EDU_N_MLF_X23-20019.iso`).
I-asema on verkkojako `//10.66.0.162/image`

Käyttöjärjestemä B on 64 bittinen Windows 11 Enterprise 23H2 (`"i:\ms\KJ\EN\SW_DVD9_Win_pro_11_23H2_64BIT_English_Pro_Ent_EDU_N_MLF_X23-59562.ISO"`)

# USB-asennusmedia valmistaminen

Käyttöjärjestelmä asennetaan USB-laittelta ja se saadaan käynnistäväksi laitteeksi erillisellä ohjelmalla. Vaihtoehtoina ovat esimerkiksi:

* Windows Media Creation tool, https://www.microsoft.com/en-us/software-download/windows10
* Rufus https://rufus.ie/en/
* Balena Etcher https://etcher.balena.io/
* Ventoy https://ventoy.net/en/index.html

Oppilaitoksen koneissa käynnistäminen USB-laitteilla on estetty BIOS-asetuksissa. Asennuksen mahdollistamiseksi on muutettava käynnistysasetuksia.

Lenovo ThinkCentre M270 - koneessa BIOS-astuksiin päästään seuraavasti:
* Kun kone kännistyy paina `F1`-näppäintä

Hp Elite Desk 800 G4 TWR -koneessa BIOS-asetuksia vodaan muuttaa seuraavalla tavalla: 
* Kun kone käynnistyy paina `F10`-näppäintä

Käynnistysjärjestyksen avulla määritellään, miltä laitteelta tietokone käynnistyy. Oletuksena on yleensä käynnistys kiintolevyltä ja sen jälkeen verkosta saatavalla käynnistystiedoilla. USB-laitteelta ja DVD-asemalta käynnistyy yleensä tietoturvasyistä estetty. Jos kiintolevy on tyhjä, voidaan käyttää järjestystä kiintolevy - USB-laite - verkkokortti. Jos kiintolevyllä on ennestään käyttöjärjestelmä, USB-laite pitää määritellä ensimmäiseksi käynnistyslaitteeksi:
![draw io_HX8QiaUfla](https://github.com/50904/A251Workstation/assets/156064167/1725b870-6bbe-40ad-b912-51db6677c461)
