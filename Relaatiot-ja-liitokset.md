# Realaatiot
Termillä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relatiotermiä kuitenkin käytetään silloin kun puhutaan, miten kaksi taulua kytketään toisiinsa perus-viite-avainparin avulla. Pyrkimyksenä on estää virheellisen tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla voidaan myös rajoittaa tietojen päivittämistä ja poistamista tietokannasta.

Taulujen välisiä relaatioita on esim. seuraavat:
* Yksi-yhteen -> turha
* Yksi-moneen -> tavoite 
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi
![image](https://github.com/dildorababaerova/MicrosortSQLServer/assets/122268271/9eeba7e1-0def-401e-9188-4e14d0bc48bb)

Ylläolevassa kuvassa on yksi_moneen-relaatio `Tyäntekijä`-taulun ja `Liittymä`- taulun välillä. Pallo tarkoittaa nollaa, pystyviiva yhtä ja haarukka montaa. Relaation tyyppi luetaan "yhdellä työntekijällä on nolla, yksi tai monta liittymä".  Kuvassa standardoitu esitystapa. Useammat tietokannan hallintajärjestelmät esittävät tämän eri tavalla, esim. SQL Server näyttää relaation muodossa:

![image](https://github.com/dildorababaerova/MicrosortSQLServer/assets/122268271/8c84fc95-5cda-496a-9a86-33871853491c)

Avain kuva yhtä ja aarittömän merkki monta.

## Yksi-yhteen relaatio
Seuraavassa esimerkissä yhdellä työntekijällä on yksi työnnimike. Relaatio on sallittu, mutta turha, sillä taulut voidaan yhdistää.
Yhdistämiseen jälkeen tilanne on näin:

![image](https://github.com/dildorababaerova/MicrosortSQLServer/assets/122268271/befddd3d-5170-4cf8-86eb-d4c65b1cf452)

## Monta-moneen-relaatio
Monta-moneen-relaatiot ovat mahdollista ja jopa sallittua minissa SQL-toteutuksissa. Hyvä tapa on kuitenkin hankiutua niistä eron purkaamalla relaatio kahdeksi yksi-moneen relaatioksi.Esimerkissä työntekijällä voi olla monta puhelinta, mutta yhtä puhelinta ei voi käyttää useampi henkilö:


Kuvassa on määritelty monta-moneen liitos. Todellisuudessa puhelinnumeroa ei voi kirjottaa `Liittymä`- taulun toistamiseen, koska on oltava taulun perusavaintietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä siten, että perusavain muodostuisi puhelinnumerosta ja työntekijäID:sta. Yleisin ratkaisu on kuitenkin tehdä uusi taulu `Puhelimen käyttävä`, joka käyttää viiteavaimena sekä `Puhelinnumero` että `TyöntekijäID`:tä. 

![image](https://github.com/dildorababaerova/MicrosortSQLServer/assets/122268271/1ba4b8fa-5c14-4b9d-9f2e-257db3484bc1)

Taulussa tiedot ovat viiteavaimina, jolloin alkuperäisten taulujen perusavainrakennetta ei tarvinnut muuttaa. Jos tuluissa on jo syötettyjä tietoja, perusavainmuutokset eivät yleensä enää onnistuu.

## Viite-eheys
Relaatioiden avulla on tarkoitus ylläpitää tietojen oikeellisuutta eli viite-eheyttä(reverential- integrity) tietokannassa. Perus-viite-avain-pari estää sellaisen tiedon käyttämisen viiteavaimena, jota ei löyty perusavaimen taulusta. Tämä on tärkeää tietoja syötettäessä (INSERT).Päivitystä (UPDATE) ja poistoja varten voidaan tehdä  lisäasetuksia, joiden avulla perusavaimen muutos tai poisto päivitty automaattisesti viiteavaimeen.

![image](https://github.com/dildorababaerova/MicrosortSQLServer/assets/122268271/fe195c17-2825-414c-85dd-e4afc04450eb)

* `Cascade` (vyörytys): perusavaimen mutokset vaikuttavat viiteavaimeen
* `No Action` : viiteavain jää evvalleen
* `Restrict`: Jos tietoa on käytetty viiteavaimena, silläei voi muuttaa tai poistaa
* `Set Null`: Poistetaan viiteavaimen arvo asettamalla se tyhjäksi
* `Set Default`: Asennetaan viiteavaimen arvoksi sille määritelty oletusarvo
Taulun tietojen pakollisuus vaikuttaa oleellisesti siihen, mitä vaihtoehtoja voi valita.

# Liitosehdot

Relaatiot vaikuttavat tietojen syöttöön, päivittämiseen ja poistamiseen. Vastaavasti tietojen hakemiseen(SELECT) halutaan  vaikuttaa määrittelemällä liitosehtoja(JOIN).SQL Server luo liitosehtoja automaattisesti relaatioiden perusteella helpottaen ohjelmojan työtä. Muissa tietokannan hallintajärjestelmässä  näin ei tehdä, vaan ohjelmiója joutuu määrittelemään liitosehdot käsin.

* Sisäliitos (INNER JOIN)
* Ristiliitos (CROSS JOIN)
* Vasen ulkoliitos (LEFT OUTER JOIN)
* Oikea ulkoliitos (RIGHT OUTER JOIN)
* Täydellinen ulkoliitos (FULL OUTER JOIN)
* Luonnollinen liitos (FULL OUTER JOIN)

Liitokset voidaan korvata oikean tulosjoukon (Result set) saamiseksi korvat myös sopivilla WHERE-ehdoilla, mutta liitoksia käyttämällä saadaan parempi suorituskyky.

## Riistiliitos
Jos liitosehtoa tai WHERE -ahtoja ei määritellä saadaan ristiliitos, jossa on taulujen rivimäärien tulon verran tietoja.

```
--Haetaan puhelinnumerot niille työntekijöille, joilla on puhelin 

USE Henkilosto
GO

--Liitosehto puuttuu -> CROSS JOIN
SELECT Sukunumi, Etunimi, Puhelinnumero
FROM [dbo].[Tyontekija], [dbo].[Liittyma]
```
## Sisäliitos
Yleisin tyyppi, haluamme tiedot kaikista työntekijöistä, joille on merkitty puhelinnumero `Liittymä` - taulun


```
USE Henkilosto
GO

--Sisäliitos taulujen välillä
SELECT Sukunumi, Etunimi, Puhelinnumero
FROM Tyontekija INNER JOIN Liittyma ON Tyontekija.TyontekijaID = Liittyma.TyonteikijaID
```


Sisäliitos kolmen tauluulun välillä
```
--Sisäliitos taulujen välillä
SELECT Sukunumi, Etunimi, Puhelinnumero
FROM Tyontekija INNER JOIN Liittyma ON Tyontekija.TyontekijaID = Liittyma.TyonteikijaID
INNER JOIN Liittymatyyppi ON Liittyma.LiittymätyyppiID = Liittymatyyppi.LiittymatyyppiID
```

## Vasen ja oikea ulkoliitos

Sisäliitos näyttää vain ne rivit joka taulun rivit  

```
USE Henkilosto
GO


--Vasen liitos taulujen välillä
SELECT Sukunumi, Etunimi, Puhelinnumero
FROM Tyontekija LEFT JOIN Liittyma ON 
Tyontekija.TyontekijaID = Liittyma.TyonteikijaID


```
![image](https://github.com/dildorababaerova/MicrosortSQLServer/assets/122268271/6ac92db1-d829-480c-b4a3-c0b8ff468834)

```
USE Henkilosto
GO


--Vasen liitos taulujen välillä
SELECT Sukunumi, Etunimi, Puhelinnumero
FROM Tyontekija RIGHT JOIN Liittyma ON 
Tyontekija.TyontekijaID = Liittyma.TyonteikijaID


```

FULL OUTER JOIN 
![image](https://github.com/dildorababaerova/MicrosortSQLServer/assets/122268271/2c7fd0a8-c2fc-44f8-acfb-3cdd09a5063b)
SQL Server tukee muotoa ``LEFT JOIN`, jolloin  `OUTER`-sanan voi jättää pois. Koska koodissa `Työntekija `- taulu on `Liittymä`- Taulun vasemalla puolella, käytetään `LEFT JOIN` -liitosta.

## Luonnollinen liitos

SQL Server ei tue luonnollista liitosta. Joissakin muissa SQL -murteissa, esim. PostgreSQL:SSA se on tuettu. Jos taulussa on saman nimisiä 













