
## Laatikon rekisteröinti palvelimelle

Käyttötapaus, jossa käyttäjä liittää Pet Capsule - ohjelmiston avulla uuden laatikon heidän tililleen. Käyttötapaus kuvaa miten ohjelmisto ottaa yhteyden Pet Capsulen palvelimelle, jossa varmistetaan ettei laatikko ole jo liitettynä tiliin ja että käyttäjätunnus on saatavilla.

## Kuva

![Laatikon rekisteröinti](https://www.lucidchart.com/publicSegments/view/aefbe2e4-534c-4007-b033-c08a0b2c5fc5/image.png)

###Laatija	Kirjataan laatijan nimi.

  * Valtteri Seuranen
  * 11.2.2016, ver 1.0
  * Käyttötapaus kuuluu uuden laatikon käyttöönotto prosessiin
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * Asentaja
  * Pet Capsule -palvelin

### Esitiedot/ehdot	

  * Käyttäjällä on oltava tietokone, jolla on internet yhteys.
  * Tietokoneella on oltava mahdollista luoda yhteys Pet Capsule-palvelimen kanssa.
  * Käyttäjällä on oltava käyttäjätunnus Pet Capsule-ohjelmistoon.
  * Laatikko ei saa olla jo liitettynä toiseen tiliin.

  * Kuvataan käyttötapauksen esiehdot, kuten esim. mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee, mitä pitää olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus voidaan suorittaa. 	
  * Esim. Käsittelijä on kirjautunut järjestelmään omilla tunnuksillaan. Käsittelijä on syöttänyt asiakasnumeron järjestelmään. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta ja avannut ne käsittelijälle.

### Käyttötapauksen kuvaus

  * 1	Käyttäjä asentaa Pet Capsule -ohjelmiston tietokoneelle
  * 2	Käyttäjä luo käyttäjätunnukset ohjelmiston avulla.
  * 3	Palvelin lisää uuden käyttäjän palvelimen tietojärjestelmään.
  * 4	Käyttäjä liittää laatikon luomaansa käyttäjätunnukseen käyttämällä laatikon mukana tullutta koodia.
  * 5	

### Poikkeukset
 
   * P1	

Esim. P1 Järjestelmä ilmoittaa käyttäjälle, että tiedoissa on eroja. Järjestelmä näyttää käyttäjän syöttämät ja yleisrekisterijärjestelmästä saadut tiedot rinnakkain käsittelijän ruudulla.
HUOM! Poikkeukset numeroidaan ja kukin sijoitetaan omaan ”lokeroon” ”, jotta niihin voidaan viitata tekstikuvauksesta.(Esim. P1) 
Poikkeukseen kirjoitetaan vain poikkeus, ei tilannetta/käsittelysääntöä, joka johtaa poikkeukseen, ne on kirjoitettu tekstikuvaukseen tai tarvittaessa käsittelysääntöön. 

Oletusarvoisesti käyttötapauksen suoritus keskeytyy poikkeukseen. Jos ei, siitä on mainittava.

  * P2	
	
### Lopputulos	

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.
