# Delivery with DPD "Pickup Paku Bode" - Documentation

## Description

DPD ["Pickup Paku Bode"](http://www.dpd.lv/lv/main/pakubode) is a comfortable and safe alternative for sending and receiving parcels in Latvia.

There are already more than 140 *Pickup Paku Bode* points all over Latvia. They are located in convenient and popular shops, salons and other service locations.

This *Opencart* shipping extension will allow customer to select the available DPD ["Pickup Paku Bode"](http://www.dpd.com/lv_en/home/pickup_paku_bode) addresses from the list during checkout.

Demo available:

* Frontend <http://oc5.partneris.lv/> (checkout to see available shipping methods).

* Backend <http://oc5.partneris.lv/admin/index.php?route=shipping/dpd_pakubode>

Username: `admin`

Password: `admin` (without update permissions)

## Pre-Requisites

vQmod is required for this extension to work. You can obtain latest vQmod from here: https://github.com/vqmod/vqmod

## Installation

1. Make backup of store files and database before you install the module.
2. Upload the files from the upload folder to your server "Opencart" folder (ussually it's `public_html`). No files are overwritten.
3. Go to admin `Extensions -> Shipping` (_`Paplašinājumi/Дополнения -> Piegādes veidi/Модули доставки`_), find "DPD Paku Bode" (_Piegāde ar DPD Paku Bode/Доставка с DPD Paku Bode_) and click "Install" (*Instalēt/Установить*).
4. Find "DPD Paku Bode" (_Piegāde ar DPD Paku Bode/Доставка с DPD Paku Bode_) and click "Edit" (*Rediģēt/Изменить*).  
	A page will open with a form you need to fill:
	- **"Longest edge"**: write longest edge;
	- **"Total length"**: write total length;
	- **"Max. Weight"**: write max allowed product weight;
	- **"Cost"**: write cost for delivery;
	- **"Tax Class"**: select tax class that will apply to cost;
	- **"Geo Zone"**: a Geo zone to which this method will be available (usually all zones in Latvia);
	- **"Status"**: select status "Enabled";
	- **"Sort Order"**: enter sort order;
	- **"URL to CSV file for import DPD Paku Bode addresses"** (_URL CSV failam DPD Paku Bode addrešu importēšanai_) - there will be URL to CSV file for import "DPD Paku Bode" addresses.
5. Save changes by clicking "Save" (_Saglabāt/Cохранить_).

**Now you can use the module!**

## DPD Paku Bode addresses update

1. Go to admin `Extensions -> Shipping` (_`Paplašinājumi/Дополнения -> Piegādes veidi/Модули доставки`_), find "DPD Paku Bode" (_Piegāde ar DPD Paku Bode/Доставка с DPD Paku Bode_) and click "Edit" (*Rediģēt/Изменить*).

2. Click the button "Update addresses & Save"  (_Atjaunot adreses un saglabāt/Обновить список и cохранить_). The list of available DPD Paku Bode addresses will be updated from the shipping company.


## Uninstallation

1. Go to admin `Extensions -> Shipping` (_`Paplašinājumi/Дополнения -> Piegādes veidi/Модули доставки`_), find "DPD Paku Bode" (_Piegāde ar DPD Paku Bode/Доставка с DPD Paku Bode_) and click "Uninstall" (*Noinstalēt/Удалить*).

2. You can delete those files from server Opencart folder (ussually it's `public_html`):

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


## Support

Support is provided at <http://www.partneris.lv/index.php?route=information/contact> or sending me mail to guntis.e at gmail dot com.
