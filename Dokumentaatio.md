## Yleistä

Blogi on toteutettu **Spring MVC**:llä. Käytimme **Spring Boot** nimistä palikkaa, jonka avulla päästään aloittamaan varsinaisen sovelluksen devaus nopeasti eikä tuhlata aikaa Springin konffaamiseen. Sen käyttöönotossa  oli omat kikkansa, eikä se mennyt ihan niin suoraviivaisesti kuin mainospuheiden "just run".

Spring Boot käyttää oletuksena **Tomcattia**, jota käytimme työssä. Myös mahdollisuus kurssilla käytetylle Jettylle on, mutta emme nähneet pointtia alkaa säätämään sitä tilalle.

Spring Bootista löytyy suoraan tuki **Thymeleaf** view layerille. Käytimme sitä työssä kurssilla käytetyn JSP:n sijaan. Näiden kahden vertailusta löytyy paljon artikkeleita, mutta joitakin omia huomioita molempien lyhyen käytön jälkeen:

* Thymeleaf on paljon luettavampaa ja näyttää enemmän HTML:ltä.
* Thymeleafilla onnistui helposti _"master pagen"_ luominen (layout, jota käytetään kaikilla sivuilla ja josta löytyy perus kierrätettävät elementit kuten navigointi-valikko). JSP:llä master pagen luomisesta ei ole omaa kokemusta.
* Thymeleafilla _"expression languagen"_ kirjoittaminen oli helppoa (esim. if-else lauseke, jolla näytetään joko login tai logout sen perusteella, onko käyttäjä kirjautunut). JSP:llä tästä ei ole juurikaan omaa kokemusta, mutta artikkeleiden perusteella se on huomattavasti jäljessä Thymeleafia.

Sovelluksen ulkoasu on hyvin simppeli ja tehty käyttäen perus CSS-määrittelyjä sekä Bootstrappia.

## Sovelluksen ajaminen

1. Asennetaan tarvittavat riippuvuudet Mavenilla (_mvn install_)
2. Avataan sovelluksen **entry point**: _BlogApplication.java_ (src/main/java/blog) ja valitaan Run (CTRL+F11 Eclipsessä)

## Sovelluksen näkymät

* **Home**
  * Etusivulla näytetään kolme uusinta postia
  * Sivupalkissa näytetään viiden uusimman postin otsikot
  * Login/Register linkit näytetään yläpalkissa mikäli käyttäjä ei ole kirjautunut sisään

* **Login**
  * Lomake blogiin kirjautumiseen
  * Kirjautunut käyttäjä tallennetaan **sessioniin**
  * Näyttää viestin kirjautumisen onnistuessa/epäonnistuessa

* **Register**
  * Lomake uuden käyttäjän luomiseen MySQL-kantaan
  * Perus validoinnit eli vähintään 4 merkkiä pitkä tunnus ja salasana
  * Salasanat **hashataan** tietokantaan
  * Näyttää viestin rekisteröitymisen onnistuessa/epäonnistuessa

* **Logout**
  * Kirjaa ulos käyttäjän
  * Näytetään vain jos käyttäjä on kirjautuneena sisään

* **View / Create / Edit / Delete Posts** (**CRUD** operaatiot)
  * Kirjautumaton käyttäjä voi **katsella** kaikkia posteja (Posts-sivu)
  * Kirjautunut käyttäjä voi **luoda** uuden postin (Create Post-sivu), joka tallennetaan tietokantaan
  * Kirjautunut käyttäjä voi **muokata**/**poistaa** vain _omia_ postejaan (Posts-sivu)
  * Luonti/muokkaus-lomakkeelta escapetaan HTML-tagit pois

## Sovelluksen arkkitehtuuri

**Controllers**

  * Sisältää logiikan UI:n esittämiseen
  * Käsittelee käyttäjän lähettämät pyynnöt (GET / POST / jne.)
  * Valmistelee esitettävän datan viewiä varten ja renderöi viewin (tai uudelleenohjaa toiseen URLiin)
  * Esim: Valmistelee ja esittää Home-sivun

**Services**

  * Sisältää ns. "Business-logiikan"
  * Kutsuu yleensä vain jonkin repositorion metodia
  * Toteutimme servicet hyvän käytännön mukaan **rajapintoina** (_interface_), jolloin ne voidaan _"mockata"_ testauksessa eikä varsinaista tietokantaa tarvitse käsitellä
  * Esim: Luo uusi posti / editoi postia / poista posti

**Repositories**

  * Toteuttaa tietokannan CRUD operaatiot (_create / read / edit / delete_) tiettyä Entiteettiä kohden
  * Näitä ei yleensä tehdä käsin, vaan ne tulevat frameworkiltä
  * Esim: Hae kaikki postit kannasta uusimmasta vanhimpaan

**Models**
  * Luokkia, jotka pitävät sisällään tietoa sovelluksesta
  * Esim: User, Post

## Tietokantayhteystaso

Tietokantayhteystaso hyödyntää Spring Data JPA:ta, jonka kyselynrakennusmekanismi parsii repositoriorajapinnan metodien nimien, parametrien ja palautusarvojen perusteella kyselyn jonka se ohjaa tietokantamoottorille. Kehykselle siis kerrotaan vain mitä pyyntöjä rajapinnan täytyy osata käsitellä ja se hoitaa loput. Osa kyselyistä on rakennettu itse ja annettu annotaatiolla repositorion hyödynnettäväksi.

## Tietokanta

Tietokantana toimii itse hostattu MySQL-tietokanta, jota on käytetty aikaisemmissakin kouluprojekteissa. Siellä on kaksi taulua, Users ja Posts, jotka on generoitu käyttämällä Hibernatea.

Tallennetut salasanat on hashatty käyttämällä bcryptiä.

## Itsearviointi

Käytimme harjoitustyössä laajasti kurssilla käsiteltyjä asioita. Sovellus noudattaa 3-tasoarkkitehtuuria ja hyviä käytäntöjä rakenteen suhteen. Sovellus sisältää:

  * Tietokantayhteystason (JPA + MySQL)
  * Sovelluslogiikan, joka on jaettu **controllereihin** (UI logiikka) ja **serviceihin** (Business logiikka)
  * Käyttöliittymä on toteutettu käyttäen **Spring MVC:tä**

Kurssilla käsiteltyjen asioiden lisäksi tutkimme ja käytimme harjoitustyössä myös paria uutta juttua: Spring Boottia sekä Thymeleafia. Näiden seikkojen perusteella antaisimme itsellemme työstä pisteitä akselilta **35-40p**.
