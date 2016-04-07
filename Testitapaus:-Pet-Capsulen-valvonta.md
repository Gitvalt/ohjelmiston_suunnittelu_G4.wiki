### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Leevi Päivärinta
  * Testitapauksen hyväksyjä: X
  * Luontipvm : 24.04.2015

### Päivityshistoria

* versio 1.0 - 24.04.2016 - Leevi Päivärinta- testitapaus luotu

### Testin kuvaus

Ohjelma tarkistaa että Sovelluksen tiedot ovat yhdenmukaisia laatikon tilaan 

### Testin tavoite

Tarkistetaan, että Laatikko lähettää oikeita tietoja sovellukseen

### Linkit

  * Vaatimus: [REQID10202]() Laatikon antamat tiedot ovat oikein   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [Valvonta](PCO08 Ominaisuus Valvonta)


### Testiaskeleet (Test Steps)

 1. Aseta lämpömittari ja ilmankosteuden mittari laatikkoon
 2. Tarkista sovelluksen antamat mittatiedot
 3. Tarkista mittareiden antamat mittatiedot

### Huomioitava testin aikana

 * *Huomioi:* Onko tiedot identtiset 

### Testin lopputulos (End-State)

* Mittareiden antamat tiedot olivat hyväksyttävän yhtäläiset Sovelluksen antamiin tietoihin
* Mittarit toimivat 

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Laite lähetti tiedot Sovellukseen ja tiedot olivat hyväksytyn virhemarginaalin sisällä
<br>
FAIL Laite ei lähettänyt tietoja sovellukseen tai tiedot olivat väärin yli hyväksytyn virhemarginaalin
