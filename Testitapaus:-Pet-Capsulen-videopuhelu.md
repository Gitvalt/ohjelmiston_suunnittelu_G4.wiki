### Testitapaus ID  : TCID013C

  * Testitapauksen suunnittelija: Leevi Päivärinta
  * Testitapauksen hyväksyjä: X
  * Luontipvm : 24.3.2016

### Päivityshistoria

* versio 0.1 - 24.3.2016 - Leevi Päivärinta - testitapaus luotu

### Testin kuvaus

Ohjelma tarkistaa, että Sovellus ottaa yhteyden oikeaan laatikkoon ja laatikko osaa lähettää kuvaa oikeaan sovellukseen.

### Testin tavoite

Varmistetaan, että Laatikko ja sovellus pystyy lähettämään toisilleen videokuvaa.
Kuva-yheteys muodostuu nopeasti


### Linkit

  * Vaatimus: [REQID10430A]() Kuva-yhteyden muodostamiseen kuluu enintään 5 sekunttia
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

   * Pet Capsule -ohjelmisto asennettuna.
   * Käyttäjällä on olemassa Pet Capsule laatikko
   * Käyttäjällä on verkkoyhteys.
   * Käyttäjällä on toimiva etukamera

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kuva-yhteyden muodostamiseen kuluva aika
 3. Katkaise yhteys

Testataan kuva-yhteyden oikein muodostumisen toimivuutta kokeilemalla yhtäaikaa avaamalla useita yhteyksia samanaikaisesti.



### Huomioitava testin aikana

esim
 * *Huomioi:* 

### Testin lopputilanne (End-State)

esim.
 - Ensimmäinen kirjautuminen onnistui.
 - Seuraavan kirjautuminen epäonnistuu.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjautuminen onnistui palvelussa olevilla tunnuksilla, mutta jos tunnuksia ei ollut palvelimella, niin sisäänkirjautuminen estettiin.
FAIL Kirjautuminen onnistui tunnuksilla, jotka eivät ole Pet Capsule-palvelimella, tai väärinkirjoitetulla tunnuksella. 
