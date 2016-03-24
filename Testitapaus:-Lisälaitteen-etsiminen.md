### Kesken

### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Antti Lohtaja
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Antti Lohtaja - testitapaus luotu

### Testin kuvaus

Tarkista että lisälaitteen etsiminen ei kestä yli x s

### Testin tavoite

Tarkistetaan, että lisälaitteiden haku ei jää jumittamaan liian pitkäksi aikaa.

### Linkit

  * Vaatimus:  
  * Käyttötapaus: 
  * Ominaisuus: 

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, lisälaitteen lisäys mahdollista.

### Testiaskeleet (Test Steps)

1. Kirjaudu palveluun
2. Mene lisälaitteiden hallintaan
3. Mittaa lisälaitteiden etsimiseen kuluva aika
Toista 3. askele muutaman kerran.

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

Lisälaitteiden haku onnistui.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Lisälaitteiden etsimiseen kului aikaa <= x sekuntia
FAIL Lisälaitteiden etsimiseen kului aikaa > x sekuntia
