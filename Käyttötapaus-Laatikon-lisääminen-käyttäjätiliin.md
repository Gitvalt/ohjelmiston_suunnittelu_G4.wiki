## Laatikon lisääminen käyttäjätiliin

Käyttäjä yhdistää uuden kapselinsa verkkoon ja määrittää laatikon oletusasetukset. Käyttäjä liittää kapselin
tiliinsä Pet Capsule -ohjelmiston avulla käyttäen kapselin mukana tulluta koodia.

## Kuva

![User_case_kuva](https://www.lucidchart.com/publicSegments/view/863c3f20-eb31-4a36-8c10-2d49ad1750f9/image.png)

##Sekvenssikaavio
![Sekvenssikaavio](https://www.lucidchart.com/publicSegments/view/202e9aa0-9de1-4756-9663-8b1793dfd445/image.png)

###Laatija   Valtteri Seuranen

  * 24.3.2016, ver. 1.0v 
  * Käyttötapaus kuuluu uuden laatikon käyttöönotto prosessiin
	
### Käyttäjäroolit

| Käyttäjä      | oikeudet           |
| ------------- |:-------------:|
| Asiakas      | luku- ja muokkausoikeus  |
| Asentaja      | luku- ja muokkausoikeus |

### Esitiedot/ehdot	

* Käyttäjällä on oltava Pet Capsule ohjelmisto asennettuna.
* Käyttäjällä on oltava tunnukset Pet Capsule-ohjelmistoon.
* Käyttäjällä on oltava kapselin mukana tullut rekisteröinti tunnus, joka ei ole liitettynä mihinkään muuhun tiliin.
* Laatikon on oltava käynnissä.

### Käyttötapauksen kuvaus
	
  * 1. Asiakas käynnistää Pet Capsule-ohjelmiston tietokoneellaan tai mobiiliilaittella.
  * 2. Asiakas kirjautuu sisälle Pet Capsule -ohjelmistoon. P1
  * 3. Asiakas valitsee "kapeli"-välilehdessä uuden kapselin lisäämisen. 
  * 4. Ohjelmisto etsii uuden laitteen ja antaa asiakkaan valita uusi laite. P2
  * 5. Asiakas määrittää laatikon IP-osoitteen ja nimen.
  * 6. Asiakas määrittää kapseliin sen mukana tulleen rekisteröinti tunnuksen.
  * 7. Asiakas nyt pystyy yhdistämään laitteeseen.


### Poikkeukset
 
   * P1	
       * Kirjautuminen ei onnistu.
       * Ohjelma ilmoittaa ettei Pet Capsule-ohjelmisto saanut yhteyttä Pet Capsule -palvelimeen.
   * P2
       * Uutta kapselia ei löydetty
       * Ohjelmisto ilmoittaa asiakkaalle ettei uusia laitteita löydy.

### Lopputulos	

Lopputuloksena kapseli ilmestyy asiakkaan käyttäjätunnuksen "Kapselit"-välilehdelle.
Käyttäjä pystyy nyt luomaan yhteyden Pet Capsule-ohjelmistolla uuteen kapseliin ja käyttämään sitä.

### Käyttötiheys

Suoritetaan uuden kapselin käyttöönoton yhteydessä sekä uuden kapselin hankinnan yhteydessä.
	