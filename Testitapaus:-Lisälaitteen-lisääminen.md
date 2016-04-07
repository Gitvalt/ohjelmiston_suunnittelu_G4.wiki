### Testitapaus ID  : TCID002A

  * Testitapauksen suunnittelija: Valtteri Seuranen
  * Testitapauksen hyväksyjä: X
  * Luontipvm : 24.3.2016

### Päivityshistoria


* versio 1.0 - 31.3.2016 - Valtteri Seuranen - testitapaus dokumentit muokkaaminen
* versio 0.1 - 24.3.2016 - Valtteri Seuranen - testitapaus luotu

### Testin kuvaus
Tarkistetaan, että lisälaitteen liittäminen kapseliin toimii ja Pet Capsule -ohjelmisto alkaa näyttämään oikeaa dataa.

### Testin tavoite

Testin tavoitteenna on, että laatikko tunnistaa uuden lisälaitteen ja yhdistää sen kapseliin.
Lisälaite alkaa sen jälkeen näyttämään sen antamia ominaisuuksia, toimintoja ja tietoja asiakkaalle
Pet Capsule -ohjelmistossa.

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [Lisälaitteen yhdistäminen laatikkoon](Käyttötapaus Lisälaitteen yhdistäminen laitteeseen)
  * Ominaisuus: [Lisälaitteiden liittäminen ja hallinta](PCO05 Ominaisuus Lisälaitteiden liittäminen ja hallinta)

### Alkutilanne (Pre-state): 

 * Käyttäjällä on tunnukset Pet Capsule-ohjelmistoon.
 * Kapseli on käynnissä ja liitettynä käyttäjän Pet Capsule -käyttäjätiliin.
 * Käyttäjä on onnistuneesti luonut yhteyden valitsemaansa kapseliin.


### Testiaskeleet (Test Steps)

   *   1. Käyttäjä valitsee Pet Capsule-ohjelmistossa "kapselin asetukset" -välilehden ja valinnut lisää lisälaite
   *   2. Ohjelmisto etsii laatikkoon liitettyjä uusia ja näyttää listana asiakkalle kaikki sen löytämät lisälaiteet
   *   3. Käyttäjä valitsee haluamansa lisälaitteen.
   *   4. Käyttäjä määrittää lisälaitteen oletusasetukset.
   *   5. Käyttäjä varmistaa kapselin ominaisuudet sivulta, että lisälaitteen tarjoamat toiminnot ja tiedot näkyvät hänelle.


### Huomioitava testin aikana

* Varmistettava ohjelman toimivuus tilanteessa, jossa lisälaite löydettiin, mutta se ei jostain syystä toimi kunnolla. 

### Testin lopputilanne (End-State)

 - Jokainen kirjautuminen onnistui
 - Lisälaitteen yhdistäminen laatikkoon onnistui
 - Lisälaitteen ominaisuudet ja tiedot toimivat odotetulla tavalla.


### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Lisälaite yhdistettiin onnistuneesti Pet capsule -kapseliin<br>
FAIL Lisälaitteen lisääminen ja asentaminen ei onnistunut
