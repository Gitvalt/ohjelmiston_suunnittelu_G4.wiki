### Testitapaus ID  : TCID001A

  * Testitapauksen suunnittelija: Valtteri Seuranen
  * Testitapauksen hyväksyjä: X
  * Luontipvm : 24.3.2016

### Päivityshistoria

* versio 0.1 - 24.3.2016 - Valtteri Seuranen - testitapaus luotu

### Testin kuvaus

Ohjelma tarkistaa, että käyttäjän tunnus ja salasana ovat oikein ja ne ovat olemassa Pet Capsule-palvelimella.

### Testin tavoite

Varmistetaan, että yhteys Pet Capsule-palvelimelle on mahdollista muodostaa.
Varmistetaan, että käyttäjätunnus ja salasana ovat olemassa.
Varmistetaan, että käyttäjätunnus ja salasana ovat oikein


### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

   * Pet Capsule -ohjelmisto asennettuna.
   * Asiakkaalla on olemassa tunnukset Pet Capsule -ohjelmistoon. 
   * Käyttäjällä on verkkoyhteys.

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kirjaantumiseen kuluva aika
 3. Kirjaudu ulos palvelusta

Testataan kirjautumisen toimivuutta kokeilemalla erilaisilla tunnuksilla.
Testataan ohjelman toimivuutta kokeilmalla palvelua palvelimella olevilla tunnuksilla ja tunnuksilla, jotka eivät ole olemassa palvelimella.

1. Kirjaudutaan palvelussa olevilla tunnuksilla Pet Capsule-ohjelmistoon
2. Kirjaudutaan ulos käyttäjästä
3. Kirjaudutaan sisälle tunnuksilla, jotka eivät ole Pet Capsule-palvelimella.


### Huomioitava testin aikana

esim
 * *Huomioi:* 

### Testin lopputilanne (End-State)

esim.
 - Ensimmäinen kirjautuminen onnistui.
 - Seuraavan kirjautuminen epäonnistuu.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjautuminen onnistui palvelussa olevilla tunnuksilla, mutta jos tunnuksia ei ollut palvelimella, niin sisäänkirjautuminen estettiin.
<p>FAIL Kirjautuminen onnistui tunnuksilla, jotka eivät ole Pet Capsule-palvelimella, tai väärinkirjoitetulla tunnuksella. 
