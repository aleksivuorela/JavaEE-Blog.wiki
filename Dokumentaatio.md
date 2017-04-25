## Yleistä

Blogi on toteutettu **Spring MVC**:llä. Käytimme **Spring Boot** nimistä palikkaa, jonka avulla päästään aloittamaan varsinaisen sovelluksen devaus nopeasti eikä tuhlata aikaa Springin konffaamiseen. Sen käyttöönotossa  oli omat kikkansa, eikä se mennyt ihan niin suoraviivaisesti kuin mainospuheiden "just run".

Spring Boot käyttää oletuksena **Tomcattia**, jota käytimme työssä. Myös mahdollisuus kurssilla käytetylle Jettylle on, mutta emme nähneet pointtia alkaa säätämään sitä tilalle.

Spring Bootista löytyy suoraan tuki **Thymeleaf** view layerille. Käytimme sitä työssä kurssilla käytetyn JSP:n sijaan. Näiden kahden vertailusta löytyy paljon artikkeleita, mutta joitakin omia huomioita molempien lyhyen käytön jälkeen:

* Thymeleaf on paljon luettavampaa ja näyttää enemmän HTML:ltä.
* Thymeleafilla onnistui helposti _"master pagen"_ luominen (layout, jota käytetään kaikilla sivuilla ja josta löytyy perus kierrätettävät elementit kuten navigointi-valikko). JSP:llä master pagen luomisesta ei ole omaa kokemusta.
* Thymeleafilla _"expression languagen"_ kirjoittaminen oli helppoa (esim. if-else lauseke, jolla näytetään joko login tai logout sen perusteella, onko käyttäjä kirjautunut). JSP:llä tästä ei ole juurikaan omaa kokemusta, mutta artikkeleiden perusteella se on huomattavasti jäljessä Thymeleafia.

## Sovelluksen ajaminen

1. Asennetaan tarvittavat riippuvuudet Mavenilla (mvn install)
2. Avataan sovelluksen **entry point**: _BlogApplication.java_ (src/main/java/blog) ja valitaan Run (CTRL+F11 Eclipsessä)

## Sovelluksen näkymät

* **Home**
  * Etusivulla näytetään kolme uusinta postia
  * Sivupalkissa näytetään viiden uusimman postin otsikot
  * Login/Register linkit näytetään yläpalkissa mikäli käyttäjä ei ole kirjautunut sisään

* Login
  * Lomake blogiin kirjautumiseen
  * Kirjautunut käyttäjä tallennetaan **sessioniin**
  * Näyttää viestin kirjautumisen onnistuessa/epäonnistuessa

* Register
  * Lomake uuden käyttäjän luomiseen MySQL-kantaan
  * Perus validoinnit eli vähintään 4 merkkiä pitkä tunnus ja salasana
  * Näyttää viestin rekisteröitymisen onnistuessa/epäonnistuessa

* Logout
  * Kirjaa ulos käyttäjän
  * Näytetään vain jos käyttäjä on kirjautuneena sisään

* View / Create / Edit / Delete Posts (CRUD operaatiot)
  * Kirjautumaton käyttäjä voi **katsella** kaikkia posteja (Posts)
  * Kirjautunut käyttäjä voi **luoda** uuden postin (Create Post), joka tallennetaan tietokantaan
  * Kirjautunut käyttäjä voi **muokata**/**poistaa** vain _omia_ postejaan
  * Luonti/muokkaus-lomakkeelta escapetaan HTML-tagit pois

## Arkkitehtuuri

Controllers – hold the presentation (UI) logic – process user request (GET / POST / other), prepare data for the view and render the view (or redirect to another URL). Example: prepare and show the home page.

Services – hold the business logic. Often just call some repository method. Example: create new post / show a post for deleting / delete post. Services may have several implementations: DB based or stub based.

Repositories – implement the database CRUD operations (create / read / edit / delete) in the database for certain entity class (model). Examples: find post by id / delete post by id. Often provided by the framework (not written by hand).

Models (entity classes) – holds the data about the application data. Examples: user, post, tag, …

## Tietokantayhteystaso

TODO...