



## Pet Capsule-palvelun/ohjelmiston vaatimusmäärittely

Dokumentin versionumero 1.0

### Materiaalin luokittelu

Julkinen

### Oikeudet

Tämän dokumentin omistaa Pet Capsule Oy



## Sisältö

* Sisältö
* [Johdatus](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#johdatus)
    * Lyhyt tuote/palvelukuvaus/asiakastarina
    * Tilaaja
    * Toimittaja
    * Aikataulu
* [Palvelun/ohjelmiston tunnistetut sidosryhmät ja asiakkaat (Stakeholders and customers)](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelunohjelmiston-tunnistetut-sidosryhm%C3%A4t-ja-asiakkaat-stakeholders-and-customers)
    * Asiakasprofiilit (Customer Profiles)
    * Sidosryhmäkartta (Stakeholder map)
* [Yleinen palvelun asiakaspolku (General Customer Journey)](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleinen-palvelun-asiakaspolku-general-customer-journey)
* [Palvelun osa-aluejako (Service Domain areas)](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelun-osa-aluejako-service-domain-areas)
* [Tärkeimmät asiakaspolut (Customer Journey Maps) valituiden asiakasprofiilien näkökulmasta](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-asiakaspolut-customer-journey-maps-valituiden-asiakasprofiilien-n%C3%A4k%C3%B6kulmasta)
    * Asiakaspolku käytöönotto Asiakasprofiili 4 näkökulmasta
    * Asiakaspolku videopuhelun käyttäminen Asiakasprofiili 4 näkökulmasta
    * Asiakaspolku tuotteen lisäosan käyttöönotto Asiakasprofiili 4 näkökulmasta
    * Asiakaspolku valvonta Asiakasprofiili 2 näkökulmasta
* [Tärkeimmät piirteet/ominaisuudet (Features)](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-piirteetominaisuudet-features)
    *  Laatikon tilan tutkiminen
    *  Laatikon videopuhelu
    *  Lemmikin etäruokinta automaatti
    *  Lemmikin profiilin luominen
    *  Lisälaitteen liittäminen ja hallinta
    *  Pet Capsule hoitopisteen lisäpalveluiden käyttäminen
    *  Uuden kapselin yhdistäminen käyttäjätiliin
    *  Valvonta
* [Käyttötapaukset](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#k%C3%A4ytt%C3%B6tapaukset)
    * Tärkeimmät käyttötapaukset kuvana
    * Herkun antaminen lemmikille
    * Laatikon asetuksien muokkaaminen
    * Laatikon lisääminen käyttäjätiliin
    * Lisälaitteen asentaminen Pet Capsule -laatikkoon
    * Videopuhelun muodostaminen
* [Riskit (Risks)](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#riskit--risks)
* [Yleiset vaatimukset (Functional Requirements)](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-vaatimukset-functional-requirements)
* [Tunnistetut toiminnaliset vaatimukset](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#tunnistetut-toiminnalliset-vaatimukset-functional-requirements)
* [Tunnistetut laadulliset /ei-toiminnalliset vaatimukset (Non-Functional Requirements)](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#tunnistetut-laadulliset-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Lähteet](https://github.com/Gitvalt/ohjelmiston_suunnittelu_G4/wiki/Vaatimusm%C3%A4%C3%A4rittely#l%C3%A4hteet)






## Johdatus

Tämä dokumentti on määrittelee Pet Capsule -laatikko tuotteen.
Pet Capsule Oy on startup yritys, jolla on "Pet Capsule Concept" niminen tuote.


### Lyhyt tuote/palvelukuvaus/asiakastarina

"Pet Capsule Concept" on tuote, joka olisi käytännössä laatikko asiakkaan lemmikille. Asiakas voisi tuotteen avulla seurata ja pitää yhteyttä lemmikkiinsä asiakkaan ollessa muualla. Lemmikin ja laatikon voisi myös viedä erilliseen "hoitokotiin".


### Tilaaja

Pet Capsule
- "NarsuMan" Pet Capsule -yhteyshenkilö


### Toimittaja

Ryhmä G4
 * K1967
 * MyKoira
 * AntzaL
 * FSamei

### Aikataulu

| Etappi | Alkaa | Loppuu | | | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
| Profiiliasiakastapaamiset | 1.2.2017 | 12.2.2017 |  | P3 |
| Sidosryhmä tapaaminen | 13.2.2017 | |  | P4 |
| Esi-katselmointi | 25.2.2017 | |  | P1 |
| Vaatimusmäärittely luovutetaan | 28.2.2017 | 12.2.2017 |  | P1 |

## Palvelun/ohjelmiston tunnistetut sidosryhmät ja asiakkaat (Stakeholders and customers) 





### Asiakasprofiilit (Customer Profiles)

  * [Profiili 1](Profiili 1), Tero Terävä, 25, Hifistelijä
  * [Profiili 2](Profiili 2), Pekka Routa, 50, työtön
  * [Profiili 3](Profiili 3), Santtu Tanttu, 30, mahdollinen Pet Capsule -hoitokodinyrittäjä
  * [Profiili 4](Profiili 4), Marjatta Kaneli, 73, Eläkeläinen


### Sidosryhmäkartta (Stakeholder map)
<img src="https://www.lucidchart.com/publicSegments/view/8aaaa033-f1ce-4848-9685-2ad3cb7c2122/image.png" width="700"
height="500"/>

## Yleinen palvelun asiakaspolku (General Customer Journey)

![Yleinen käyttäjäpolku](https://www.lucidchart.com/publicSegments/view/5f880e68-b385-44a0-b9ae-a51108529b80/image.png)

## Palvelun osa-aluejako (Service Domain areas)
Tuotteen käyttöliittymä ympäristöt
 * Työpöytä
 * Tablet ja mobiili
<p>
Ohjelmiston osa-alueet:
 * Pet Capsule-tunnusten luominen ja autentikointi
 * Kapseliin yhdistäminen ja hallinta
 * Lemmikin profiilin luominen
 * Lisälaitteiden asennus ja hallinta
 * Lisäpalveluiden käyttäminen


## Tärkeimmät asiakaspolut (Customer Journey Maps) valituiden asiakasprofiilien näkökulmasta

### Asiakaspolku käytöönotto [Asiakasprofiili 4](Profiili 4) näkökulmasta
<img src="https://www.lucidchart.com/publicSegments/view/e8f54520-0f5a-4878-8604-31f101ff1017/image.jpeg"
width="1000" height="700" />

### Asiakaspolku videopuhelun käyttämisestä [Asiakasprofiili 4](Profiili 4) näkökulmasta

<img src="https://www.lucidchart.com/publicSegments/view/b5913402-88ee-47f4-af2d-4bc3ff697309/image.png"
width="1000" height="700" />

### Asiakaspolku Tuotteen lisäosan käyttöönotto [Asiakasprofiili 4](Profiili 4) näkökulmasta
<img src="https://www.lucidchart.com/publicSegments/view/388d10aa-e920-4d42-9d5c-cdd6f1558351/image.jpeg"
width="1000" height="700" />

### Asiakaspolku Valvonta [Asiakasprofiili 4](Profiili 4) näkökulmasta
<img src="https://www.lucidchart.com/publicSegments/view/a910364a-2e86-4d5a-92fa-d87867b9f638/image.png"
width="1200" height="700" />
## Tärkeimmät piirteet/ominaisuudet (Features)



   * [Ominaisuus: Laatikon tilan tutkiminen](PCO01 Ominaisuus Laatikon tilan tutkiminen)

   * [Ominaisuus: Laatikon videopuhelu](PCO02 Ominaisuus Laatikon videopuhelu)

   * [Ominaisuus: Lemmikin etäruokinta automaatti](PCO03 Ominaisuus Lemmikin etäruokinta automaatti)

   * [Ominaisuus: Lemmikin profiilin luominen](PCO04 Ominaisuus Lemmikin profiilin luominen)

   * [Ominaisuus: Lisälaitteen liittäminen ja hallinta](PCO05 Ominaisuus Lisälaitteen liittäminen ja hallinta)

   * [Ominaisuus: Pet Capsule hoitopisteen lisäpalveluiden käyttäminen](PCO06 Ominaisuus Pet Capsule hoitopisteen lisäpalveluiden käyttäminen)

   * [Ominaisuus Uuden kapselin yhdistäminen käyttäjätiliin](PCO07 Ominaisuus Uuden kapselin yhdistäminen käyttäjätiliin)

   * [Ominaisuus Valvonta](PCO08 Ominaisuus Valvonta)


## Käyttötapaukset
    
### Herkun antaminen lemmikille


   * [Herkun antaminen](Käyttötapaus Käyttäjä haluaa antaa herkun lemmikille)

### Laatikon asetuksien muokkaaminen

   * [Laatikon asetuksien muokkaaminen](Käyttötapaus Laatikon asetuksien muokkaaminen)

### Laatikon lisääminen käyttäjätiliin
   
   * [Pet Capsule-laatikon lisääminen](Käyttötapaus Laatikon lisääminen käyttäjätiliin)

### Lisälaitteen asentaminen Pet Capsule -laatikkoon

   * [Lisälaitteen asentaminen](Käyttötapaus Lisälaitteen yhdistäminen laitteeseen)

### Videopuhelun muodostaminen

   * [Videopuhelun muodostaminen](Käyttötapaus Videopuhelun muodostaminen)


## Riskit  (Risks)
(Prioriteetit 1 - 3, tärkein 1, ei tärkein 3)<br>

| VaatimusID | Kuvaus | Tyyppi |Osa-alue | Vastuullinen | Prioriteetti |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| RISK001 | Pet Capsule-palvelimen ruuhkautuminen | Toiminnallisuus |  | - | 1 |
| RISK002 | Verkkoyhteyden vaikutus palvelun laatuun | Toiminnallisuus |  | - | 2 |


## Yleiset vaatimukset (Functional Requirements)
(Prioriteetit 1 - 3, tärkein 1, ei tärkein 3)<br>

| VaatimusID | Kuvaus | Tyyppi |Osa-alue | Vastuullinen | Prioriteetti |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| YVA0001 | Ohjelmiston täytyy toimia mobiililaitteella (Android) | Ohjelmiston käytettävyys | Käytettävyys | - | 2 |
| YVA0002 | Pet Capsule ohjelmiston on toimittava Windows (7, 8 ja 10)-käyttöjärjestelmissä | Toiminnallinen | Kapselin hallinta | - | 1 |
| YVA0003 | Ohjelmiston on toimittava Suomen kielellä | Käytettävyys | Ohjelmiston käytettävyys | - | 1 
| YVA0004 | Ohjelmiston on toimittava Ruotsin kielellä | Käytettävyys | Ohjelmiston käytettävyys | - | 1 
| YVA0005 | Ohjelmiston on toimittava Englannin kielellä | Käytettävyys | Ohjelmiston käytettävyys | - | 1 
| YVA0006 | Yhteys laatikkoon tulee olla suojattu | Toiminnallinen |  | - | 1 |

## Tunnistetut toiminnalliset vaatimukset (Functional Requirements)
(Prioriteetit 1 - 3, tärkein 1, ei tärkein 3)<br>

| VaatimusID | Kuvaus | Tyyppi |Osa-alue | Vastuullinen | Prioriteetti |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| VAT0001 | Käyttäjän täytyy kirjautua palveluun kapselin hallitsemiseksi | Toiminnallisuus | Kirjautuminen | - | 1 |
| VAT0002 | Ohjelmiston on pystyttävä tunnistamaan uudet kapseliin kiinnitetyt lisälaitteen.| Yhdistäminen | Laitteen lisääminen | - | 2 |
| VAT0003 | Käyttäjällä pitää olla mahdollisuus palauttaa Pet Capsule-käyttäjätunnuksensa, jos se unohdetaan | Toiminnallisuus | Kirjautuminen | - | 1 |
| VAT0004 |Palvelun on oltava aina käytettävissä|Toiminnallinen|Kirjautuminen||1|
| VAT0005 |Käyttäjä voi antaa lemmikille herkun ohjelmiston avulla|Toiminnallinen|Kirjautuminen||3|
| VAT0006 | Videopuhelun äänenvoimakkuutta voidaan säätää | Toiminnallinen |  | - | 2 |
| VAT0007 | Ruoka-säiliön tulee olla irroitettava puhdistusta varten | Toiminnallisuus |  | - | 2 |

## Tunnistetut laadulliset /ei-toiminnalliset vaatimukset (Non-Functional Requirements)
(Prioriteetit 1 - 3, tärkein 1, ei tärkein 3)<br>

| VaatimusID | Kuvaus | Tyyppi |Osa-alue | Vastuullinen | Prioriteetti |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| VAL0001 | Kapselin tila pitää päivittää automaattisesti kun verkkoyhteys on muodostettu | Käytettävyys | Kapselin tilan tutkiminen | - | 3 |
| VAL0002 | Ohjelmiston on ilmoitettava, kun yhteys kapseliin tai Pet Capsule -palvelimeen katkeaa | Käytettävyys | Kapselin tilan tutkiminen | - | 1 |
| VAL0003 | Ruokinta-automaatin säiliöden tulee olla tehty materiaalista, josta ei imeydy haitallisia/myrkyllisiä aineita ruokaan | Materiaali | - | - | 1 |


# Lähteet
* [Kurssiwiki](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/wiki)