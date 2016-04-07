### Kesken

### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Antti Lohtaja
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.3 - 7.4.2016 - Valtteri Seuranen - Dokumentin linkitys
* versio 0.2 - 24.03.2016 - Antti Lohtaja - lisätty aika
* versio 0.1 - 24.03.2016 - Antti Lohtaja - testitapaus luotu

### Testin kuvaus

Tarkista että lisälaitteen etsiminen ei kestä yli 20 sekumtia.

### Testin tavoite

Tarkistetaan, että lisälaitteiden haku ei jää jumittamaan liian pitkäksi aikaa.

### Linkit

  * Vaatimus:  
  * Käyttötapaus: [Laatikon lisääminen käyttäjätiliin](Käyttötapaus laatikon lisääminen käyttäjätiliin)
  * Ominaisuus: [PCO05 Lisälaitteen liittäminen ja hallinta](PCO05 Ominaisuus Lisälaitteiden liittäminen ja hallinta) 

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, lisälaitteen lisäys mahdollista.

### Testiaskeleet (Test Steps)

1. Kirjaudu palveluun
2. Mene lisälaitteiden hallintaan
3. Mittaa lisälaitteiden etsimiseen kuluva aika. Toista muutaman kerran.

### Huomioitava testin aikana

-

### Testin lopputilanne (End-State)

Lisälaitteiden haku onnistui.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Lisälaitteiden etsimiseen kului aikaa <= 20 sekuntia<br>
FAIL Lisälaitteiden etsimiseen kului aikaa > 20 sekuntia
