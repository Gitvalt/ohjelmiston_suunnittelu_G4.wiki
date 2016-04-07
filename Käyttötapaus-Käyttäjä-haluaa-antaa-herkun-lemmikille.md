## Etäruokinta-automaatin käyttö

Käyttäjä luo yhteyden "pet capsule"-tuotteeseen. Käyttäjä antaa lemmikille herkun/ruokaa etäruokinta-automaatilla ohjelmiston kautta.

## Kuva

![Use Case 1a](https://www.lucidchart.com/publicSegments/view/d1d94f29-bf4b-439e-bc12-8504bf1ebd31/image.png)


###Laatija	Kirjataan laatijan nimi.

  * 25.2.2015
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	           Roolin oikeudet

  * Käyttäjä	                esim. käsittelijä	        
  * Pet capsule-laatikko	esim. toinen järjestelmä		        

### Esitiedot/ehdot	

  * Käyttäjällä on oltava "Pet Capsule" -ohjelmisto asennettuna tietokoneelle.
  * Laatikko täytyy olla asennettuna ja liitettynä käyttäjän "Pet Capsule" -tiliin.
  * Laatikko on oltava päällä ja yhdistettynä verkkoon.
  

### Käyttötapauksen kuvaus

  * 1	Käyttäjä käynnistää "Pet Capsule"-ohjelmiston.
  * 2	Ohjelmasta käyttäjä valitsee etäruokinta-automaatti valikon.
  * 3   Käyttäjä valitsee laatikon.
  * 4   Ohjelmisto tarkistaa säiliön tilan. P1 P2
  * 5	Käyttäjä määrittelee ruuan/herkun määrän ja suorittaa toiminnon.
  * 6   Ohjelmisto vapauttaa ruaan/herkun valituilla asetuksilla.


### Poikkeukset
 
   * P1	
       *  Ohjelmisto ei pysty saamaan yhteyttä laatikolle.
       *  Ohjelma ilmoittaa käyttäjälle ettei laatikkoon saatu yhteyttä.

   * P2
       *  Säiliössä ei ole ruokaa/herkkuja
       *  Ohjelma ilmoittaa käyttäjälle että säiliö on tyhjä.

### Lopputulos	

Lopputuloksena käyttäjä on onnistunut antamaan lemmikilleen x-määrän ruokaa/herkkuja.

### Käyttötiheys

 * Satunnainen (noin. 5-10 kerta kuukaudessa)