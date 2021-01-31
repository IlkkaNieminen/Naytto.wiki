# Nginx-palvelimen asennus.

Nginx:a varten asennettu Centos8-64bit käyttöjärjestelmä. 

Käyttöjärjestelmän VMWare-asetukset seuraavat:

| Laite | Asetus |
| --- | --- |
| RAM | 4 GB |
| Prosessorit | 2 ydintä |
| Kovalevy | 20 GB |
| Verkkokortti | Custom (DMZ) | 
| Asennusmedia | CentOS-8.2.2004-x86_64-dvd1 |




### Käyttöjärjestelmän Käyttäjätunnukset:

| Käyttäjätunnus | Salasana | 
| --- | --- |
| root | Q2werty |
| User | Q2werty |

### Käyttöjärjestelmän IP-osoite muutettu:

![](https://github.com/IlkkaNieminen/Naytto/blob/main/Nginx-verkkoasetukset.png)

IP-osoitteen muutoksen jälkeen tehty palomuurisääntö OpnSenseen, jolla sallitaan palvelimeen sisään tuleva liikenne. Tällä saadaan toimiva internet yhteys asennusta varten.

### Nginx-asennus ja tarvittavat muut asennukset/määritykset:

Käyttöjärjestelmään lisätty Open VM Tools komennolla:

```sudo yum install open-vm-tools```.

Lisäksi asennettu FTP-palvelin komennolla:

 ```sudo dnf install vsftpd```.

Itse Nginx asentuu komennolla:

 ```sudo yum install nginx```

Lisäksi palvelimen voi kytkeä käyttöön komennoilla:

```sudo systemctl enable nginx```

```sudo systemctl start nginx```

Tarvittaessa palvelun tilan voi tarkastaa komennolla:

 ```sudo systemctl status nginx```

Näiden lisäksi avattu portit 80 ja 443 komennoilla.

```sudo firewall-cmd --zone=public --permanent --add-service=http```

```sudo firewall-cmd --zone=public --permanent --add-service=https```

```sudo firewall-cmd --reload```

Palvelin testataan selaimella osoitteella ```http://localhost```

![](https://github.com/IlkkaNieminen/Naytto/blob/main/vmware_S51W4At5zT.png) 

# Palvelinkoneen päivitysohjeet ylläpitäjälle.

Käyttöjärjestelmän pitämiseksi ajantasalla, tarkista päivitysten saatavuus komennolla ```sudo yum check-update```

Jos tarpeellisia päivityksiä löytyy, päivitä komennolla ```sudo yum update```

Voit myös päivittää Open VM työkalut komennolla ```sudo yum update open-vm-tools```.

