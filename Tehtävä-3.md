# MSSQL-tietokannan varmistus.
Käytetään SQL Server Agentia tietokannan varmistukseen. 

Varmistuksia varten lisätään MSSM-hallintapaneelista uusi Maintenance plan. 

Voidaan käyttää vaihtoehtona Maintenance Plan Wizardia, tai vain luoda uusi suunnitelma (New Maintenance Plan), ja siirtää toolboxista tarvittavat tehtävät, sekä tarvittaessa ketjuttaa niitä yhteen suunnitelmaan. SQL Server Agentin tulee olla käynnissä.

![](https://github.com/IlkkaNieminen/Naytto/blob/main/vmware_PLDVRf4ytY.png)

Koska päivittäisiä tietoja syntyy paljon, tekisin inkrementaalivarmistuksen joka yö. 
Tehtävien ajastuksen voi ottaa käyttöön Schedule-kohdasta.

![](https://github.com/IlkkaNieminen/Naytto/blob/main/vmware_ELRiK8yVTO.png)

Tämän lisäksi Full Backup viikonloppuisin esimerkiksi lauantain ja sunnuntain välisenä yönä. Tähän tehtävään lisäisin tietokannan eheyden tarkistuksen ennen täyttä varmistusta.

![](https://github.com/IlkkaNieminen/Naytto/blob/main/vmware_K75mKra6mF.png)

### Muista myös testata varmistusten toimivuus!

Lisäksi olisi hyvä suorittaa uudelleen indeksointi esim. joka toinen kuukausi, sekä indeksien uudelleenorganisointi esim. joka toinen viikonloppu.
Muutoinkin varmistusten ottaminen riippuu datan luonteesta, ja käyttötarpeesta. Differentiaalivarmistus voitaisiin ottaa harvemmin ja pitää huoli siitä, että häntä- ja transaktioloki pidetään ajantasalla päivittäin. Myös se, käytetäänkö tietokantaa öisin tai viikonloppuisin, vaikuttaa varmistusajankohtien suunnitteluun.

Lisäksi nauhojen vaihto nykyaikaisempiin tallennusratkaisuihin olisi suotavaa, jos uudistus vain voidaan saada mahtumaan budjettiin...


