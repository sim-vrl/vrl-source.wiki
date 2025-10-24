# Peruskäytännöt

Pull Request (PR) tarkoittaa ehdotuksen tekemistä projektin pääkoodiin, joka sijaitsee projektin oman tilin repositoriossa (repo) GitHubissa. Kuka tahansa GitHub-käyttäjä voi haarukoida (fork) projektin luodakseen siitä oman kopion, jota kautta hän voi luoda ehdotuksia alkuperäiseen repositorioon.

Tällä ohjeistuksella voit tehdä tekstimuutoksia VRL:n sivuilla näkyviin teksteihin. Näiden muutosten pull request-prosessi etenee seuraavasti: haarukointi, muutosten tekeminen, "sitoutuminen" (commit) ja pull requestin luominen.

PR:n tekeminen ei päivitä tehtyjä muutoksia suoraan projektiin, vaan teknisen tiimin jäsenen tulee tarkastaa, hyväksyä ja yhdistää (merge) PR projektiin. Hyväksytyn ehdotuksen tehnyt henkilö tulee näkyviin projektin contributoriksi eli ns "kirjoittajaksi". Kuitenkin vain suoran kirjoitusoikeuden omaavat contributorit pystyvät tekemään PR-tarkistuksia. Kaikilla VRL:n teknisen tiimin jäsenillä on suorat kirjoitusoikeudet projektiin, ja tätä kautta oikeudet ja mahdollisuudet tarkistaa myös muiden tekemiä PR:ia.

# Step-by-step ohjeistus pull requestin tekemiseen

Voidaksesi tehdä muutosehdotuksia, sinun tulee olla kirjautuneena GitHub-tilillesi.

## 1. Avaa repositorio
Avaa VRL:n [repositorio](https://github.com/sim-vrl/vrl-source). 

## 2. Avaa oikea tiedosto
Sivuilla näkyvät tiedostot sijaitsevat kansiossa /fuel/application/views/. Klikkaa tiedoston nimeä, niin pääset näkemään tiedoston sisällön GitHubissa. Klikkaa oikeassa ylänurkassa olevaa kynän kuvaa päästäksesi muokkaamaan tiedostoa (kuva alla). Tässä kuvassa muokkaamme [Ohjeet rekisteröintiin-sivun](https://virtuaalihevoset.net/virtuaalihevoset/rekisterointi/ohjeet) tekstiä. Tämä tiedosto sijaitsee vielä hevoset-alakansiossa views-kansion sisällä.

![Muokkaa tiedostoa GitHubissa](https://rhyawdd.netlify.app/vrl/1.png)

## 3. Forkkaa repositorio
Mikäli et ole aikaisemmin tehnyt muutoksia tähän repositorioon, GitHub pyytää sinua forkkaamaan repon. Klikkaamalla Fork this repository-painiketta, GitHub luo tästä repositoriosta forkin sinun tilillesi (kuva alla).

![GitHub pyytää forkkaamaan repon](https://rhyawdd.netlify.app/vrl/2.png)

Koska sinulla ei ole suoria kirjoitusoikeuksia alkuperäiseen repositorioon, työskentelet nyt forkissa - eli sinun tilillesi luodussa versiossa alkuperäisestä reposta (kuva alla).

![Työskentelet omassa repossa](https://rhyawdd.netlify.app/vrl/3.png)

## 4. Luo haluamasi tekstimuutokset
Voit nyt tehdä muutoksia oman tilisi repositorioon. Tee haluamasi tekstimuutokset ja klikkaa Commit changes. Tässä testiversiossa lisäsimme kappaleen, joka sisältää tekstin "Olemme lisänneet tekstiä tähän osaan, jotta voimme testata pull requestin tekoa." (kuva alla)

![Muutoksen tekeminen](https://rhyawdd.netlify.app/vrl/4.png)

## 5. Commit message
GitHub pyytää antamaan commit messagen eli ns otsikon muutokselle. Voit myös lisätä enemmän kuvailutekstiä, mikäli tunnet tarpeelliseksi selittää tehtyjä muutoksia enemmän. Hyvä otsikko on kompakti ja avaava, eikä kuvailua välttämättä tarvita. (kuva alla)

![Commit message](https://rhyawdd.netlify.app/vrl/5.png)

## 6. Muutoksen vertaaminen
Seuraavaksi GitHub avaa sivun, jossa voit vertailla tekemiäsi muutoksia alkuperäisen repositorion versioon. Pääset eteenpäin klikkaamalla vihreää buttonia "Create pull request". Lisätyt muutokset näkyvät korostetusti vihreällä tässä vertailukohdassa. Poistetut näkyisivät punaisena, mutta tässä testissä emme poistaneet tiedostosta mitään, jolloin sitä ei myöskään tässä näy. (kuva alla)

![Muutoksen vertaaminen](https://rhyawdd.netlify.app/vrl/6.png)

## 7. Luo pull request
Tässä pääset vielä kuvailemaan tarkemmin tekemääsi muutosehdotusta. Klikkaamalla alla olevan kuvan mukaisesti Create pull request, se lähtee tekniselle tiimille tarkastukseen. Kun tekninen tiimi kommentoi PR:ia, saat siitä sähköposti-ilmoituksen, jos olet sallinut ne tilisi asetuksista.

![Pull requestin teko](https://rhyawdd.netlify.app/vrl/7.png)

## 8. Tarkastele tehtyjä PR:ia
Nyt tekemäsi ehdotus on teknisen tiimin tarkasteltavana. Avoimien pull requestien määrän näkee Pull requests-välilehdeltä. Näemme, että tekemämme PR on mennyt läpi. (kuva alla)

![PR-listaus](https://rhyawdd.netlify.app/vrl/8.png)

## 9. Suljetut PR:t
Pull request-välilehdeltä näet avoimet (tarkastettavana olevat, edellisessä kuvassa) ja suljetut PR:t (kuva alla). Hyväksytyt PR:t on merkattu violetilla haaran kuvalla ja hylätyt punaisella.

![Suljetut PR:t](https://rhyawdd.netlify.app/vrl/9.png)