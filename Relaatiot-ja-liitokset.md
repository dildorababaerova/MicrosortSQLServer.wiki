# Realaatiot
Termillä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relatiotermiä kuitenkin käytetään silloin kun puhutaan, miten kaksi taulua kytketään toisiinsa perus-viite-avainparin avulla. Pyrkimyksenä on estää virheellisen tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla voidaan myös rajoittaa tietojen päivittämistä ja poistamista tietokannasta.

Taulujen välisiä relaatioita on esim. seuraavat:
* Yksi-yhteen -> turha
* Yksi-moneen -> tavoite 
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi
![image](https://github.com/dildorababaerova/MicrosortSQLServer/assets/122268271/9eeba7e1-0def-401e-9188-4e14d0bc48bb)

Ylläolevassa kuvassa on yksi_moneen-relaatio `Tyäntekijä`-taulun ja `Liittymä`- taulun välillä. Pallo tarkoittaa nollaa, pystyviiva yhtä ja haarukka montaa. Relaation tyyppi luetaan "yhdellä työntekijällä on nolla, yksi tai monta liittymä".  Kuvassa standari kuva

![image](https://github.com/dildorababaerova/MicrosortSQLServer/assets/122268271/8c84fc95-5cda-496a-9a86-33871853491c)




