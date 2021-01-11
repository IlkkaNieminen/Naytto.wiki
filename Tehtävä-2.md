# Nginx-palvelimen asennus.

Nginx:a varten asennettu Centos8 käyttöjärjestelmä. Käyttöjärjestelmään lisätty Open VM Tools komennolla ```sudo yum install open-vm-tools```.

Lisäksi asennettu FTP-palvelin komennolla ```sudo dnf install vsftpd```.

Itse Nginx asentuu komennolla ```sudo yum install nginx```, jonka lisäksi palvelimen voi kytkeä käyttöön komennoilla:

```sudo systemctl enable nginx```

```sudo systemctl start nginx```

Näiden lisäksi asennettu FirewallD komennolla ```sudo yum install firewall-config```, ja tämän avulla avattu portti 80 Nginx-palvelimelle.

Palvelin testataan selaimella osoitteella ```localhost```

![](https://github.com/IlkkaNieminen/Naytto/blob/main/vmware_S51W4At5zT.png) 

# Palvelinkoneen päivitysohjeet ylläpitäjälle.

Käyttöjärjestelmän pitämiseksi ajantasalla, tarkista päivitysten saatavuus komennolla ```sudo yum check-update```

Jos tarpeellisia päivityksiä löytyy, päivitä komennolla ```sudo yum update```

Voit myös päivittää Open VM työkalut komennolla ```sudo yum update open-vm-tools```.

