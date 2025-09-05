
- kloonaa repo
- kopioi manuaalisesti Marsun reposta config_skeleton ja database_skeleton tiedostot 
-> kansioon fuel/application/config/ ja _skeleton pois tiedostojen nimestä
-> päivitä näiden sisältö readmen mukaan

- käynnistä docker taustalle
- aja komento: 
[code]docker compose up --build[/code]

- PHPMyAdmin toimii hyvin, mutta applikaatio ei pyöri localhostissa vaan antaa erroria

- aja komento: 
[code]docker compose down --volumes[/code]
(ei taida olla välttämätön, tällä suljetaan kontit. itse suljin "varmuuden vuoksi" kun suoritin muutoksen Dockerfileen että varmasti muistan myös ajaa kontit takaisin käyntiin)

ongelmat:
1. Composer on asennettu konttiin, mutta Dockerfilessä ei oo komentoa (tai se ei toimi), jolla asennetaan projektin riippuvuudet (terveisin tekoäly)
2. fuel/application/composer.json tiedosto vaatii php-version 8.1 tai uudempi. Dockerfilessä php-versio on 7.4

-> vaihdoin manuaalisesti juurikansion Dockerfilen php-version 7.4 -> 8.2 (rivi 1)
-> tekoäly ehdotti ratkaisuna ajaa composer install -komento manuaalisesti Docker-kontin sisällä (yritin lisätä komennon Dockerfileen mutta ei lähtenyt sillä toimimaan):

"Varmista, että kontit ovat käynnissä: Avaa komentorivi ja siirry projektin juurihakemistoon. Aja komento, joka käynnistää kontit ja rakentaa tarvittaessa kuvan uudelleen:
[code]docker compose up --build[/code]

Siirry php-apache-konttiin: Avaa uusi komentorivi, ja aja seuraava komento, joka siirtää sinut interaktiiviseen komentotilaan. (huom mulla nimesi automaattisesti kontin php-apache -nimellä, mutta tietysti on mahdollisuus että se on jollain muullakin nimellä)
[code]docker exec -it php-apache /bin/bash[/code]

Siirry projektin hakemistoon: Nyt olet kontin sisällä. Siirry fuel/application-hakemistoon, josta composer.json-tiedosto löytyy:
[code]cd /var/www/html/fuel/application/[/code]

Asenna riippuvuudet: Nyt voit suorittaa composer install -komennon. Tämä asentaa riippuvuudet ja luo vendor-kansion. (tai tässä tapauksessa vendor-kansiosta puuttuvat tiedostot)
[code]composer install[/code] "

- tän jälkeen antaa database erroria, joka lähti toimimaan sillä että manuaalisesti poisti koko tietokannan PHPMyAdminissa (vrlv3 -> toiminnot -> tuhoa tietokanta), loi sen uudestaan (vasemmalta palkista new -> nimeä vrlv3 -> luo) & manuaalisesti toi sql-tiedostot (vrlv3 -> yläpalkista Tuonti -> tuo sql-tiedostot database-kansiosta järjestyksessä)

- tietokannassa ei ole eikä sinne automaattisesti luoda taulukkoa nimeltä vrl3_groups, johon viitataan esim. models/Oikeudet_model.php. tämän takia esim liitto-välilehti ei aukea vaan antaa database erroria.
-> luodaan tietokantaan manuaalisesti groups-taulukko:

Kirjaudu PHPMyAdmin. Klikkaa vasemmalta vrlv3. Klikkaa ylhäältä SQL-välilehti, copypastee alla oleva lomakkeeseen ja klikkaa siirry.

[code]
CREATE TABLE `vrlv3_groups` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(255) NOT NULL,
  `description` TEXT,
  `created_at` DATETIME NOT NULL,
  `updated_at` DATETIME NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
[/code]