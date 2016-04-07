### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Antti Lohtaja
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Antti Lohtaja - testitapaus luotu

### Testin kuvaus

Tarkista, että etäruokinta-automaatin säiliöt antavat oikeita arvoja ruaan määrästä.

### Testin tavoite

Tarkistetaan, että anturit antavat aina oikeita arvoja säiliön tilasta. Testataan eri tyyppisillä ruuilla ja määrillä.

### Linkit

  * Vaatimus: [VAT0005 Herkun antaminen lemmikille](Vaatimusmäärittely-VAT0005)
  * Käyttötapaus: [ Käyttäjä haluaa antaa herkun lemmikille](Käyttötapaus Käyttäjä haluaa antaa herkun lemmikille)
  * Ominaisuus: [PCO03 Lemmikin etäruokinta automaatti](PCO03 Ominaisuus Lemmikin etäruokinta automaatti)

### Alkutilanne (Pre-state): 

Palvelu saavutttavissa ja etäruokinta-automaatti asennettu.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet kunnes toimivuus on todennettu.

1. Aseta säiliöön ruokaa.
2. Katso applikaatiosta säiliön tila.
3. Testaa eri määrällä tai ruualla.
4. Varmista, ettei ruuan määrä voi muuttua negatiiviseksi

### Huomioitava testin aikana

 * *Huomioi:* Säilion tila ei heittelehdi.

### Testin lopputilanne (End-State)

Applikaatio antaa tarpeeksi tarkan arvion säiliössä olevan ruuan määrästä.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Säiliö antaa oikeita arvoja
FAIL Säiliö ei anna oikeita arvoja