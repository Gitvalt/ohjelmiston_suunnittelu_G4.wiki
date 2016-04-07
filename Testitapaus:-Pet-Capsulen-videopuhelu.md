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
  * Käyttötapaus: [Videopuhelun muodostaminen](Käyttötapaus Videopuhelun muodostaminen)
  * Ominaisuus: [PCO02 Videopuhelu](PCO02 Ominaisuus Laatikon videopuhelu)

### Alkutilanne (Pre-state): 

   * Pet Capsule -ohjelmisto asennettuna.
   * Käyttäjällä on olemassa Pet Capsule laatikko
   * Käyttäjällä on verkkoyhteys.
   * Käyttäjällä on toimiva etukamera

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kuva-yhteyden muodostamiseen kuluva aika
 3. Katkaise yhteys

Testataan kuva-yhteyden oikein muodostumisen toimivuutta kokeilemalla yhtäaikaa avaamalla useita yhteyksia samanaikaisesti.


### Huomioitava testin aikana

* Huomioi videopuhelun kuvan laatu ja verkkoyhteyden nopeuden vaikutus kuvan laatuun.

### Testin lopputilanne (End-State)

 - Ensimmäinen videopuhelu onnistui.
 - Seuraavan videopuhelu epäonnistuu.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Videopuhely yhdistyi onnistuneestu joka kerralla<br>
FAIL Video puhelu yhdistyi virheellisesti ja yhdisti väärän laatikon väärään sovellukseen. 
