
![User_case_kuva](https://www.lucidchart.com/publicSegments/view/ab511df7-6a5e-4147-8884-2dba619e0a2b/image.png)

## Laatikon asentaminen

Käyttötapauksessa kuvataan miten asiakas/asentaja laittaa uuden kaupasta ostetun laitteen käyttövalmiiksi.

## Kuva

![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9d/Edit_an_article.svg/261px-Edit_an_article.svg.png)


###Laatija	Kirjataan laatijan nimi.

  * 11.2.2016, ver. 1.0 
  * Prosessi kuuluu uuden laatikon käyttöönotto prosessiin
	
### Käyttäjäroolit

  * Profiili 1 			Pet Capsule -tuotteen asentaja
  * Pet Capsule -palvelin	Pet Capsule -yrityksen palvelin

### Esitiedot/ehdot	

  * Kuvataan käyttötapauksen esiehdot, kuten esim. mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee, mitä pitää olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus voidaan suorittaa. 	

* Palvelimen on oltava tavoitettavissa
* Asentajalla/käyttäjällä on oltava tietokone, jolla on yhteys verkkoon.
* Rekisteröintiin tarvitaan käyttäjätunnus, salasana, sähköposti.
* Laatikon laitekohtainen koodi (QR tai pitkä lista).


### Käyttötapauksen kuvaus
	
  * 1   Asentaja yhdistää virran laatikkoon ja tietokoneen avulla ottaa yhteyden laatikkoon käyttäen laatikon 	oletusasetuksia.
  * 2	Asentaja lataa ja asentaa Pet Capsule -laatikonhallintaohjelmiston tietokoneelle.
  * 3   Asentaja luo käyttäjätunnuksen Pet Capsule -ohjelmalla/verkkosivulla.
  * P1
  * 4	Asentaja yhdistää laatikon käyttäjätunnukseen käyttäen laatikossa olevaa koodia.
  * 5	Laatikko liitetään käyttäjätunnukseen Pet Capsule-palvelimella.
  * 6   Laatikko ilmestyy asiakkaan Pet Capsule -ohjelmistoon.

### Poikkeukset
 
   * P1	
Käyttäjätunnus on jo olemassa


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

### Käyttötiheys    Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.
