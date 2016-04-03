



## Pet Capsule-palvelun/ohjelmiston vaatimusmäärittely

Dokumentin versionumero 0.9

### Materiaalin luokittelu

Julkinen

### Oikeudet

Kuka omistaa dokumentin?



## Sisältö
* [Materiaalin luokittelu](#Materiaalin luokittelu)
* [Oikeudet](#Oikeudet)
* [Sisältö](#Sisältö)
* [Johdatus](#Johdatus)
* [Lyhyt tuote/palvelukuvaus/asiakastarina](#Lyhyt tuote/palvelukuvaus/asiakastarina)
* [Tilaaja](#Tilaaja)
* [Toimittaja](#Toimittaja)
* [Aikataulu](#Aikataulu)
* [Palvelun/ohjelmiston tunnistetut sidosryhmät ja asiakkaat (Stakeholders and customers)](#Palvelun/ohjelmiston tunnistetut sidosryhmät ja asiakkaat (Stakeholders and customers))
    * [Sidosryhmät (Stakeholders)](#Sidosryhmät (Stakeholders))
* [Asiakasprofiilit (Customer Profiles)](#Asiakasprofiilit (Customer Profiles))
* [Sidosryhmäkartta (Stakeholder map)](#Sidosryhmäkartta (Stakeholder map))
* [Yleinen palvelun asiakaspolku (General Customer Journey)](#Yleinen palvelun asiakaspolku (General Customer Journey))
* [Palvelun osa-aluejako (Service Domain areas)](#Palvelun osa-aluejako (Service Domain areas))
* [Tärkeimmät asiakaspolut (Customer Journey Maps) valituiden asiakasprofiilien näkökulmasta](#Tärkeimmät asiakaspolut (Customer Journey Maps) valituiden asiakasprofiilien näkökulmasta)
    * [Asiakaspolku käytöönotto [asiakasprofiili_1] näkökulmasta](#Asiakaspolku käytöönotto [asiakasprofiili_1] näkökulmasta)
    * [Asiakaspolku tuotteen takuukorjaus [asiakasprofiili_2] näkökulmasta](#Asiakaspolku tuotteen takuukorjaus [asiakasprofiili_2] näkökulmasta)
    * [Asiakaspolku tuotten uudelleenasennus [asiakasprofiili_3] näkökulmasta](#Asiakaspolku tuotten uudelleenasennus [asiakasprofiili_3] näkökulmasta)
* [Tärkeimmät piirteet/ominaisuudet (Features)](#Tärkeimmät piirteet/ominaisuudet (Features))
    * [Ominaisuus 1](#Ominaisuus 1)
    * [Ominaisuus 2](#Ominaisuus 2)
    * [Ominaisuus 3](#Ominaisuus 3)
    * [Ominaisuus 4](#Ominaisuus 4)
* [Käyttötapaukset](#Käyttötapaukset)
* [Tärkeimmät käyttötapaukset kuvana](#Tärkeimmät käyttötapaukset kuvana)
    * [Käyttötapaus 1](#Käyttötapaus 1)
    * [Käyttötapaus 2](#Käyttötapaus 2)
    * [Käyttötapaus 3](#Käyttötapaus 3)
    * [Käyttötapaus 4](#Käyttötapaus 4)
* [Riskit (Risks)](#Riskit (Risks))
* [Yleiset vaatimukset (Functional Requirements)](#Yleiset vaatimukset (Functional Requirements))
* [Tunnistetut laadulliset /ei-toiminnalliset vaatimukset (Non-Functional Requirements)](#Tunnistetut laadulliset /ei-toiminnalliset vaatimukset (Non-Functional Requirements))
* [Käytettävyys](#Käytettävyys)
* [Käyttöliittymä prototyyppi](#Käyttöliittymä prototyyppi)
    * [Prototyypin esittely](#Prototyypin esittely)
    * [Palvelun/ohjelmiston arkkitehtuuri](#Palvelun/ohjelmiston arkkitehtuuri)
    * [Luokkaehdokkaat (Class proposal)](#Luokkaehdokkaat (Class proposal))
    * [Luokkamalli (Class Diagram)](#Luokkamalli (Class Diagram))
    * [Toiminta kuvaus (Sequence Diagram)](#Toiminta kuvaus (Sequence Diagram))
    * [Sijoittelunäkymä (Deployment diagram](#Sijoittelunäkymä (Deployment diagram)
* [Riskiperustainen esi-testaussuunnitelma](#Riskiperustainen esi-testaussuunnitelma)
    * [Tunnistetut riskit ja testikohtee](#Tunnistetut riskit ja testikohtee)
* [Julkaisusuunnitelma ja priorisointi](#Julkaisusuunnitelma ja priorisointi)
    * [Priorisointi](#Priorisointi)
<hr>

* Materiaalin luokittelu
* Oikeudet
* Sisältö
* Johdatus
* Lyhyt tuote/palvelukuvaus/asiakastarina
* Tilaaja
* Toimittaja
* Aikataulu
* Palvelun/ohjelmiston tunnistetut sidosryhmät ja asiakkaat (Stakeholders and customers)
    * Sidosryhmät (Stakeholders)
* Asiakasprofiilit (Customer Profiles)
* Sidosryhmäkartta (Stakeholder map)
* Yleinen palvelun asiakaspolku (General Customer Journey)
* Palvelun osa-aluejako (Service Domain areas)
* Tärkeimmät asiakaspolut (Customer Journey Maps) valituiden asiakasprofiilien näkökulmasta
    * Asiakaspolku käytöönotto Asiakasprofiili 4 näkökulmasta
    * Asiakaspolku videopuhelun käyttäminen Asiakasprofiili 4 näkökulmasta
    * Asiakaspolku tuotteen lisäosan käyttöönotto Asiakasprofiili 4 näkökulmasta
    * Asiakaspolku valvonta Asiakasprofiili 2 näkökulmasta
* Tärkeimmät piirteet/ominaisuudet (Features)
    *  Laatikon tilan tutkiminen
    *  Laatikon videopuhelu
    *  Lemmikin etäruokinta automaatti
    *  Lemmikin profiilin luominen
    *  Lisälaitteen liittäminen ja hallinta
    *  Pet Capsule hoitopisteen lisäpalveluiden käyttäminen
    *  Uuden kapselin yhdistäminen käyttäjätiliin
    *  Valvonta

* Käyttötapaukset
* Tärkeimmät käyttötapaukset kuvana
    * Käyttötapaus 1
    * Käyttötapaus 2
    * Käyttötapaus 3
    * Käyttötapaus 4
* Riskit (Risks)
* Yleiset vaatimukset (Functional Requirements)
* Tunnistetut laadulliset /ei-toiminnalliset vaatimukset (Non-Functional Requirements)
* Lähteet






## Johdatus

Tämä dokumentti on määrittelee Pet Capsule -laattikko tuotteen.
Pet Capsule Oy on startup yritys, jolla on "Pet Capsule Concept" niminen tuote.


### Lyhyt tuote/palvelukuvaus/asiakastarina

"Pet Capsule Concept" on tuote, joka olisi käytännössä laatikko asiakkaan lemmikille. Asiakas voisi tuotteen avulla seurata ja pitää yhteyttä lemmikkiinsä asiakkaan ollessa muualla. Lemmikin ja laatikon voisi myös viedä erilliseen "hoitokotiin".


### Tilaaja

Pet Capsule
- "NarsuMan" Pet Capsule -yhteyshenkilö


### Toimittaja

Ryhmä G4


### Aikataulu

| Etappi | Alkaa | Loppuu | | | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
| Profiiliasiakastapaamiset | 1.2.2017 | 12.2.2017 |  | P3 |
| Sidosryhmä tapaaminen | 13.2.2017 | |  | P4 |
| Esi-katselmointi | 25.2.2017 | |  | P1 |
| Vaatimusmäärittely luovutetaan | 28.2.2017 | 12.2.2017 |  | P1 |

## Palvelun/ohjelmiston tunnistetut sidosryhmät ja asiakkaat (Stakeholders and customers) 


### Sidosryhmät (Stakeholders)



## Asiakasprofiilit (Customer Profiles)

  * [Profiili 1](Profiili 1), Tero Terävä, 25, Hifistelijä
  * [Profiili 2](Profiili 2), Pekka Routa, 50, työtön
  * [Profiili 3](Profiili 3), Santtu Tanttu, 30, mahdollinen Pet Capsule -hoitokodinyrittäjä
  * [Profiili 4](Profiili 4), Marjatta Kaneli, 73, Eläkeläinen


## Sidosryhmäkartta (Stakeholder map)
<img src="https://www.lucidchart.com/publicSegments/view/1bd0326b-215b-4290-922f-f51c6535cdc9/image.jpeg" width="700"
height="500"/>

## Yleinen palvelun asiakaspolku (General Customer Journey)


## Palvelun osa-aluejako (Service Domain areas)




## Tärkeimmät asiakaspolut (Customer Journey Maps) valituiden asiakasprofiilien näkökulmasta

### Asiakaspolku käytöönotto [Asiakasprofiili 4](Profiili 4) näkökulmasta
<img src="https://www.lucidchart.com/publicSegments/view/e8f54520-0f5a-4878-8604-31f101ff1017/image.jpeg"
width="800" height="700" />

### Asiakaspolku videopuhelun käyttämisestä [Asiakasprofiili 4](Profiili 4) näkökulmasta

<img src="https://www.lucidchart.com/publicSegments/view/b5913402-88ee-47f4-af2d-4bc3ff697309/image.png"
width="800" height="700" />

### Asiakaspolku Tuotteen lisäosan käyttöönotto [Asiakasprofiili 4](Profiili 4) näkökulmasta


<img src="https://www.lucidchart.com/publicSegments/view/388d10aa-e920-4d42-9d5c-cdd6f1558351/image.jpeg"
width="800" height="700" />

### Asiakaspolku Valvonta [Asiakasprofiili 4](Profiili 4) näkökulmasta
<img src="https://www.lucidchart.com/publicSegments/view/a910364a-2e86-4d5a-92fa-d87867b9f638/image.png"
width="1000" height="700" />
## Tärkeimmät piirteet/ominaisuudet (Features)



   * [Ominaisuus: Laatikon tilan tutkiminen](Ominaisuus Laatikon tilan tutkiminen)

   * [Ominaisuus: Laatikon videopuhelu](Ominaisuus Laatikon videopuhelu)

   * [Ominaisuus: Lemmikin etäruokinta automaatti](Ominaisuus Lemmikin etäruokinta automaatti)

   * [Ominaisuus: Lemmikin profiilin luominen](Ominaisuus Lemmikin profiilin luominen)

   * [Ominaisuus: Lisälaitteen liittäminen ja hallinta](Ominaisuus Lisälaitteen liittäminen ja hallinta)

   * [Ominaisuus: Pet Capsule hoitopisteen lisäpalveluiden käyttäminen](Ominaisuus Pet Capsule hoitopisteen lisäpalveluiden käyttäminen)

   * [Ominaisuus Uuden kapselin yhdistäminen käyttäjätiliin](Ominaisuus Uuden kapselin yhdistäminen käyttäjätiliin)

   * [Ominaisuus Valvonta](Ominaisuus Valvonta)


## Käyttötapaukset

### Tärkeimmät käyttötapaukset kuvana

   

   
    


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
| VaatimusID | Kuvaus | Tyyppi |Osa-alue | Vastuullinen | Prioriteetti |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| RISK001 | - | - | - | - | - |
| RISK002 | - | - | - | - | - |
| RISK003 | - | - | - | - | - |

## Yleiset vaatimukset (Functional Requirements)
| VaatimusID | Kuvaus | Tyyppi |Osa-alue | Vastuullinen | Prioriteetti |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| YVA0001 | Laatikon eri koot täytyy standardisoida | Toteutus | - | - | - |
| YVA0002 | - | - | - | - | - |
| YVA0003 | - | - | - | - | - |

## Tunnistetut toiminnnalliset vaatimukset (Functional Requirements)
| VaatimusID | Kuvaus | Tyyppi |Osa-alue | Vastuullinen | Prioriteetti |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| VAT0001 | - | - | - | - | - |
| VAT0002 | - | - | - | - | - |
| VAT0003 | - | - | - | - | - |

## Tunnistetut laadulliset /ei-toiminnalliset vaatimukset (Non-Functional Requirements)
| VaatimusID | Kuvaus | Tyyppi |Osa-alue | Vastuullinen | Prioriteetti |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| VAL0001 | - | - | - | - | - |
| VAL0002 | - | - | - | - | - |
| VA0L003 | - | - | - | - | - |


# Lähteet