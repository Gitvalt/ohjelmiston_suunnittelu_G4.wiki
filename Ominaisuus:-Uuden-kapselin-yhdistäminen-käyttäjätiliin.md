# Ominaisuus Kapselin liittäminen Pet Capsule-tiliin.

* Ominaisuuden vastuuhenkilö: Valtteri Seuranen
* Status (Ehdotus/Hyväksytty/Hylätty)

### Kuvaus

Ominaisuuden avulla asiakas pystyy ostaessaan uuden Pet Capsule-kapselin liittämään sen hänen omaan käyttäjätiliinsä. Liittämisen jälkeen käyttäjä pystyy luomaan yhteyden laatikkoon ja käyttämään laatikon ominaisuuksia.

### Käyttötapaukset (Use Cases)

* [Kapselin liittäminen käyttäjätiliin](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Käyttötapaus:-Laatikon-lisääminen-käyttäjätiliin)

### Alustavat käyttäjätarinat (User Storys)

* Käyttäjä on uusi asiakas ja hän haluaa liittää ensimmäisen laitteensa hänen uuteen tiliinsä.
* Käyttäjä haluaa liittää uuden laitteensa omaan Pet Capsule tiliinsä.


### Käyttöliittymänäkymä/mock

<p>
Mockup hahmoitelma tilankatselu sivusta (Paina kuvaa mockup:in testaamiseksi)

 <a href="https://www.fluidui.com/editor/live/preview/p_N61GsNFz8mQEe9koB4OW6k7TPRVL7Enk.1457623997450">
  <img src="https://cloud.githubusercontent.com/assets/16689353/14018915/d71ad216-f1d8-11e5-8bf2-be8162456076.PNG" width="400" height="500" />
</a>

***

 <a href="https://www.fluidui.com/editor/live/preview/p_N61GsNFz8mQEe9koB4OW6k7TPRVL7Enk.1457623997450">
  <img src="https://cloud.githubusercontent.com/assets/16689353/14018880/ac9cbe3c-f1d8-11e5-8d6e-064561ffbcdd.PNG" width="400" height="500" />
</a> 

***

 <a href="https://www.fluidui.com/editor/live/preview/p_N61GsNFz8mQEe9koB4OW6k7TPRVL7Enk.1457623997450">
  <img src="https://cloud.githubusercontent.com/assets/16689353/14018881/ac9ce7a4-f1d8-11e5-919c-90c80d75d5bb.PNG" width="400" height="500" />
</a> 

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Laatikon on oltava päällä.
* Kapselilla on oltava toimiva verkkoyhteys.
* Jos laatikkon rekisteröinnin aikana aikaa kuluu X minuuttia, niin rekisteröinti keskeytetään ja pyydetään yrittämään uudelleen toisena ajankohtana.
* Jos yhteys palvelimelle katkeaa rekisteröinnin aikana, niin rekisteröinti keskeytetään.
* Jos rekisteröinti tunnus on jo käytössä tai ei ole olemassa, niin estetään kapselin lisääminen käyttäjätiliin.

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Laatikoiden etsimiseen saa käyttää maksimissaan 3 minuuttia. Tämän jälkeen jos laatikkoa ei löydy ilmoitetaan ettei laatikkoa löydetty.

### Ominaisuuteen liittyvät rajaukset


### Testauksessa huomioitavaa:

* On varmistettava ettei rekisteritunnusta merkitä käytetyksi, jos rekisteröinti prosessi keskeytyy.

### Status/Aikataulu/Roadmap

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |


