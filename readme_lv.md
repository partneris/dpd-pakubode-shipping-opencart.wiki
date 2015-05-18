# Piegāde ar "DPD Paku Bode"

## Apraksts

["PAKU BODE"](http://www.dpd.lv/lv/main/pakubode) nodrošina augstu kvalitāti un lielisku servisu par pieņemamām cenām. Tā ir ērta un droša alternatīva, lai nosūtītu un saņemtu pakas. Šobrīd jau ir izveidoti vairāk kā 120 PAKU BODE punkti visā Latvijā. Tie ir izvietoti ērti pieejamos un apmeklētos veikalos, salonos un citās pakalpojumu sniegšanas vietās.

Ar šo paplašinājumu pasūtījuma noformēšanas laikā klientam tiek dota iespēja izvēlēties DPD Paku Bode adresi, kurā viņš vēlas saņemt pirkumu.

## Piegādes paplašinājums nodrošina:

* **iespēju** ierobežot garāko malu, maksimālo kopgarumu un svaru** (piegādes veids "DPD Paku Bode" nebūs pieejams, ja kaut vienas preces svars vai izmēri būs lielāki par pieļaujamo);
* **saderību** ar "Opencart" 1.5.x versijām (testēts ar versijām 1.5.3.1, 1.5.4, 1.5.5.1, 1.5.6.x, nesaderības gadījumā kļūdu labojumi bez maksas);
* **automātisku DPD Paku Bode adrešu ielādi** no www.dpd.lv;
* iespēju noteikt fiksētu **pakalpojuma maksu**;
* iespēju piemērot vai nepiemērot **nodokļus** DPD Paku Bode sūtījumam;
* **darbības reģiona** noteikšanu;
* lietotāja interfeisu **angļu, latviešu un krievu** valodā (papildu valodas izveidosim **bez maksas** pēc pieprasījuma).


## Demonstrējums

* Klienta interfeiss <http://dpdpakubode.partneris.lv/oc15/>
* Vadības panelis <http://dpdpakubode.partneris.lv/oc15/admin/index.php?route=shipping/dpd_pakubode>  
    - lietotājvārds: `demo`,
    - parole: `demo` (bez rediģēšanas tiesībām).



Vairāk par "DPD Paku Bode" pakalpojumiem lasiet <http://www.dpd.lv/>


## Dokumentācija

### Priekšnosacījumi

Šī paplašinājuma darbībai ir nepieciešams [vQmod](https://github.com/vqmod/vqmod).

### Instalēšana

1. Pirms izmaiņu veikšanas izveidojiet sava internetveikala failu un datubāzes rezerves kopiju.
2. Nokopējiet "Upload" mapes saturu jūsu "Opencart" instalācijas pamata direktorijā (parasti tā ir `public_html`). Neviens fails netiks pārrakstīts.
3. Jūsu interneta veikala vadības paneļa galvenajā izvēlnē izvēlieties `Paplašinājumi -> Piegādes veidi` (_`Extensions -> Shipping`_), nospiediet "Uzstādīt" (*Install*) pretī "Piegāde ar DPD Paku Bode" (_DPD Paku Bode_).
4. Jūsu interneta veikala vadības paneļa galvenajā izvēlnē izvēlieties `Paplašinājumi -> Piegādes veidi` (_`Extensions -> Shipping`_) un nospiediet "Rediģēt" (*Edit*) pretī "Piegāde ar DPD Paku Bode" (_DPD Paku Bode_).  
   Atvērsies lapa ar ailēm, kuras jāaizpilda:
	* **"Garākā mala"** - norādiet preces garāko malu izmēru, kuru iespējams nosūtīt ar "DPD Paku Bode";
	* **"Maksimālais kopgarums"** - 	norādiet maksimālo kopgarumu, kuru iespējams nosūtīt ar "DPD Paku Bode";
	* **"Maksimālais svars"** - norādiet lielāko pieļaujamo svaru veikala svara mērvienībās;
    * **"Maksa par piegādi"** - norādiet maksu par piegādes pakalpojumu;
    * **"Nodokļi"** - norādiet nodokli, kas piemērojams maksai par pakalpojumu;
    * **"Darbības reģions"** - norādiet darbības reģionu, kurā piegāde būs pieejama (parasti - visa Latvija);
    * **"Stāvoklis"** - norādiet stāvokli "Ieslēgts" (_Enabled_);
    * **"Kārtošanas secība"** - norādiet kārtošanas secību, kurā šis piegādes veids būs redzams starp pārējiem piegādes veidiem;
    * **"URL CSV failam DPD Paku Bode addrešu importēšanai"** (_URL to CSV file for import DPD Paku Bode addresses_) - šeit būs redzams CSV faila URL ar "DPD Paku Bode" adresēm.
5. Saglabājiet izmaiņas, nospiežot "Saglabāt" (_Save_).

**Modulis ir gatavs lietošanai!**


### DPD Paku Bode adrešu atjaunošana

1. Interneta veikala vadības paneļa galvenajā izvēlnē izvēlieties `Paplašinājumi -> Piegādes veidi` (_`Extensions -> Shipping`_) un nospiediet "Rediģēt" (*Edit*) pretī "Piegāde ar DPD Paku Bode" (_DPD Paku Bode_).

2. Nospiediet "Atjaunot adreses & Saglabāt" (_Update addresses & Save_). Pieejamo DPD Paku Bode adrešu saraksts tiks atjaunots automātiski no inteneta vietnes [www.dpd.lv](http://www.dpd.lv/lv/main/pakubode).


### Atinstalēšana

1. Interneta veikala vadības paneļa galvenajā izvēlnē izvēlieties `Paplašinājumi` -> `Piegādes veidi` (_`Extensions -> Shipping`_), nospiediet "Noinstalēt" (*Uninstall*) pretī "Piegāde ar DPD Paku Bode" (_DPD Paku Bode_).

2. Var izdzēst šādus failus no jūsu "Opencart" instalācijas pamata direktorijas (parasti tā ir `public_html`):


```

    admin/controller/shipping/dpd_pakubode.php
    admin/language/english/shipping/dpd_pakubode.php
    admin/language/latvian/shipping/dpd_pakubode.php
    admin/language/russian/shipping/dpd_pakubode.php
    admin/view/template/shipping/dpd_pakubode.tpl
    catalog/language/english/shipping/dpd_pakubode.php
    catalog/language/latvian/shipping/dpd_pakubode.php
    catalog/language/russian/shipping/dpd_pakubode.php
    catalog/model/shipping/dpd_pakubode.php
    vqmod/xml/shipping_dpd_pakubode.xml

```


## Tehniskais atbalsts

Īsi aprakstiet savu jautājumu mūsu mājas lapas [kontaktu sadaļā](http://www.partneris.lv/kontakti) vai arī nosūtiet problēmas pieteikumu [GitHub vietnē](https://github.com/partneris/dpd-pakubode-shipping-opencart/issues)

## Laidienu vēsture

* 1.0.1: mai 18 2015: DPD ir mainījuši piegādes punktu saraksta faila formātu un atrašanās vietu. Attiecīgi ir atjaunots arī paplašinājums.
* 1.0.0: apr 10 2015: Sākotnējā versija.
