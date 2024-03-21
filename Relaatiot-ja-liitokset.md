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

![image](https://github.com/dildorababaerova/MicrosortSQLServer/assets/122268271/1ba4b8fa-5c14-4b9d-9f2e-257db3484bc1)
Kuvassa on määritelty monta-moneen liitos. Todellisuudessa puhelinnumeroa ei voi kirjotaa `Liittymä`- taulun toistamiseen, koska on oltava taulun perusavaintietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä siten, että perusavain muodostuisi puhelinnumerosta ja työntekijäID:sta. Yleisin ratkaisu on kuitenkin tehdä uusi taulu `Puhelimen käyttävä`, joka käyttää viiteavain










