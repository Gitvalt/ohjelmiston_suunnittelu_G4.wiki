### Testitapaus ID  : TCID001A

  * Testitapauksen suunnittelija: Valtteri Seuranen
  * Testitapauksen hyväksyjä: X
  * Luontipvm : 24.3.2016

### Päivityshistoria

* versio 1.0 - 31.3.2016 - Valtteri Seuranen - testitapaus dokumentin uudelleen muotoilua.
* versio 0.5 - 24.3.2016 - Valtteri Seuranen - testitapaus luotu

### Testin kuvaus

Ohjelma tarkistaa, että käyttäjän tunnus ja salasana ovat oikein ja ne ovat olemassa Pet Capsule-palvelimella.

### Testin tavoite

Varmistetaan, että yhteys Pet Capsule-palvelimelle on mahdollista muodostaa.
Varmistetaan, että käyttäjätunnus ja salasana ovat olemassa.
Varmistetaan, että käyttäjätunnus ja salasana ovat oikein


### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [Laatikon lisääminen käyttäjätiliin](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/K%C3%A4ytt%C3%B6tapaus:-Laatikon-lis%C3%A4%C3%A4minen-k%C3%A4ytt%C3%A4j%C3%A4tiliin)
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

   * Pet Capsule -ohjelmisto asennettuna.
   * Asiakkaalla on olemassa tunnukset Pet Capsule -ohjelmistoon. 
   * Käyttäjällä on verkkoyhteys.

### Testiaskeleet (Test Steps)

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
 - Kirjautuminen palvelimella olevalla tunnuksella onnistuu.
 - Kirjautuminen vääränlaisella tunnuksella epäonnistuu.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjautuminen onnistui palvelussa olevilla tunnuksilla, mutta jos tunnuksia ei ollut palvelimella, niin sisäänkirjautuminen estettiin.
<p>FAIL Kirjautuminen onnistui tunnuksilla, jotka eivät ole Pet Capsule-palvelimella, tai väärinkirjoitetulla tunnuksella. 
<p>FAIL Kirjautuminen ei onnistunut millään tunnuksilla.
<p>FAIL Kirjautuminen onnistuu millä tahansa tunnuksilla.

