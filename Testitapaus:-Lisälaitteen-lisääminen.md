### Testitapaus ID  : TCID002A

  * Testitapauksen suunnittelija: Valtteri Seuranen
  * Testitapauksen hyväksyjä: X
  * Luontipvm : 24.3.2016

### Päivityshistoria

* versio 0.1 - 24.3.2016 - Valtteri Seuranen - testitapaus luotu

### Testin kuvaus
Tarkistetaan, että lisälaitteen liittäminen kapseliin toimii ja Pet Capsule -ohjelmisto alkaa näyttämään oikeaa dataa.

### Testin tavoite

Testin tavoitteenna on, että laatikko tunnistaa uuden lisälaitteen ja yhdistää sen kapseliin.
Lisälaite alkaa sen jälkeen näyttämään sen antamia ominaisuuksia, toimintoja ja tietoja asiakkaalle
Pet Capsule -ohjelmistossa.

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

esim: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kirjaantumiseen kuluva aika
 3. Kirjaudu ulos palvelusta

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim.
 - Jokainen kirjaantuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia
