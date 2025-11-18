**Käyttöönotto**
- Kloonaa repo
- Kopioi manuaalisesti [Marsun reposta](https://github.com/marjaananen/vrlv3) (fuel/application/config) config_skeleton ja database_skeleton tiedostot 
  ➡️ nämä kansioon fuel/application/config/
  ➡️ _skeleton pois tiedostojen nimestä
  ➡️ päivitä näiden tiedostojen sisältö readmen mukaan


- Käynnistä docker taustalle
- Aja komento: `docker compose up --build`


- PHPMyAdmin toimii hyvin, mutta applikaatio ei pyöri localhostissa vaan antaa erroria


- Aja komento: `docker compose down --volumes`
(ei taida olla välttämätön, tällä suljetaan kontit. itse suljin "varmuuden vuoksi" kun suoritin muutoksen Dockerfileen että varmasti muistan myös ajaa kontit takaisin käyntiin)


**Ongelmat**
1. Composer on asennettu konttiin, mutta Dockerfilessä ei oo komentoa (tai se ei toimi), jolla asennetaan projektin riippuvuudet (terveisin tekoäly)
2. fuel/application/composer.json tiedosto vaatii php-version 8.1 tai uudempi. Dockerfilessä php-versio on 7.4

**Ratkaisut**

- vaihdoin manuaalisesti juurikansion Dockerfilen php-version 7.4 -> 8.2 (rivi 1)
- tekoäly ehdotti ajaa composer install -komento manuaalisesti Docker-kontin sisällä (yritin lisätä komennon Dockerfileen mutta ei lähtenyt sillä toimimaan):

_"Varmista, että kontit ovat käynnissä: Avaa komentorivi ja siirry projektin juurihakemistoon. Aja komento, joka käynnistää kontit ja rakentaa tarvittaessa kuvan uudelleen:_
_`docker compose up --build`_

_Siirry php-apache-konttiin: Avaa uusi komentorivi, ja aja seuraava komento, joka siirtää sinut interaktiiviseen komentotilaan. (huom mulla nimesi automaattisesti kontin php-apache -nimellä, mutta tietysti on mahdollisuus että se on jollain muullakin nimellä):_
_`docker exec -it php-apache /bin/bash`_

_Siirry projektin hakemistoon: Nyt olet kontin sisällä. Siirry fuel/application-hakemistoon, josta composer.json-tiedosto löytyy:_
_`cd /var/www/html/fuel/application/`_

_Asenna riippuvuudet: Nyt voit suorittaa composer install -komennon. Tämä asentaa riippuvuudet ja luo vendor-kansion. (tai tässä tapauksessa vendor-kansiosta puuttuvat tiedostot):_
_`composer install` "_

**Ongelma 2.0 (ja ratkaisut)**

- Antaa database erroria, joka lähti toimimaan sillä että manuaalisesti poisti koko tietokannan PHPMyAdminissa (vrlv3 -> toiminnot -> tuhoa tietokanta), loi sen uudestaan (vasemmalta palkista new -> nimeä vrlv3 -> luo) & manuaalisesti toi sql-tiedostot (vrlv3 -> yläpalkista Tuonti -> tuo sql-tiedostot database-kansiosta järjestyksessä)

- Tietokannassa ei ole eikä sinne automaattisesti luoda taulukkoa nimeltä vrl3_groups, johon viitataan esim. models/Oikeudet_model.php. tämän takia esim liitto-välilehti ei aukea vaan antaa database erroria.
➡️ Ratkaisuna luodaan tietokantaan manuaalisesti groups-taulukko seuraavasti:

_Kirjaudu PHPMyAdmin. Klikkaa vasemmalta vrlv3. Klikkaa ylhäältä SQL-välilehti, copypastee alla oleva lomakkeeseen ja klikkaa siirry._

 
     CREATE TABLE `vrlv3_groups` (
     `id` INT NOT NULL AUTO_INCREMENT,
     `name` VARCHAR(255) NOT NULL,
     `description` TEXT,
     `created_at` DATETIME NOT NULL,
     `updated_at` DATETIME NOT NULL,
     PRIMARY KEY (`id`)
     ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
 