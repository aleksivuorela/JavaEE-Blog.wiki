## Yleistä

Blogi on toteutettu **Spring MVC**:llä. Käytimme **Spring Boot** nimistä palikkaa, jonka avulla päästään aloittamaan varsinaisen sovelluksen devaus nopeasti eikä tuhlata aikaa Springin konffaamiseen. Sen käyttöönotossa  oli omat kikkansa, eikä se mennyt ihan niin suoraviivaisesti kuin mainospuheiden "just run".

Spring Boot käyttää oletuksena **Tomcattia**, jota käytimme työssä. Myös mahdollisuus kurssilla käytetylle Jettylle on, mutta emme nähneet pointtia alkaa säätämään sitä tilalle.

Spring Bootista löytyy suoraan tuki **Thymeleaf** view layerille. Käytimme sitä työssä kurssilla käytetyn JSP:n sijaan. Näiden kahden vertailusta löytyy paljon artikkeleita, mutta joitakin omia huomioita molempien lyhyen käytön jälkeen:

* Thymeleaf on paljon luettavampaa ja näyttää enemmän HTML:ltä.
* Thymeleafilla onnistui helposti _"master pagen"_ luominen (layout, jota käytetään kaikilla sivuilla ja josta löytyy perus kierrätettävät elementit kuten navigointi-valikko). JSP:llä master pagen luomisesta ei ole omaa kokemusta.
* Thymeleafilla _"expression languagen"_ kirjoittaminen oli helppoa (esim. if-else lauseke, jolla näytetään joko login tai logout sen perusteella, onko käyttäjä kirjautunut). JSP:llä tästä ei ole juurikaan omaa kokemusta, mutta artikkeleiden perusteella se on huomattavasti jäljessä Thymeleafista.
