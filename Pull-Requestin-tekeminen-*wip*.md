# *work in progress*

# Peruskäytännöt

Pull Request (PR) tarkoittaa ehdotuksen tekemistä projektin pääkoodiin, joka sijaitsee repositoriossa (repo) GitHubissa. Kuka tahansa GitHub-käyttäjä voi haarukoida (fork) projektin luodakseen siitä oman kopion, jota kautta hän voi luoda ehdotuksia alkuperäiseen repositorioon. 

PR-prosessi etenee yksinkertaisuudessaan seuraavasti: haarukointi, kloonaaminen, muutosten tekeminen, "sitoutuminen" (commit), "työntäminen" (push) ja pull requestin luominen.

PR:n tekeminen ei päivitä tehtyjä muutoksia suoraan projektiin, vaan teknisen tiimin jäsenen tulee tarkastaa, hyväksyä ja yhdistää (merge) PR projektiin. Hyväksytyn ehdotuksen tehnyt henkilö tulee näkyviin projektin contributoriksi eli ns "kirjoittajaksi". Kuitenkin vain suoran kirjoitusoikeuden omaavat contributorit pystyvät tekemään PR-tarkistuksia ja suoria muutoksia ilman repositorion haarukointia. Kaikilla VRL:n teknisen tiimin jäsenillä on suorat kirjoitusoikeudet projektiin, ja tätä kautta oikeudet ja mahdollisuudet tarkistaa myös muiden tekemiä PR:ia.

VRL:n tapauksessa on sovittu, että mitään muutoksia projektiin ei tehdä ilman, että työstetään aktiivisena olevaa ongelmaa (issue), joka on jo listattu GitHubin issues-välilehdelle. Issuet kerätään VRL:n tuen sähköpostista ja VRL:n Discord-palvelimelta ”Koodiongelmat”-kanavalta. _Vain teknisen tiimin jäsenet voivat lisätä issueita. ??_ Työn alla olevat issuet on nähtävissä [GitHubissa Issues-välilehdellä](https://github.com/sim-vrl/vrl-source/issues). Jokainen muutos tehdään myös omaan haaraansa (branch). Branch tulee nimetä issuen numeron mukaan, eli esim. ”VRL-019”.

# Step-by-step ohjeistus pull requestin tekemiseen

## 1. Haarukoi (fork) repositorio
Ensimmäinen askel on luoda oma kopio repositoriosta, johon haluat ehdottaa muutosta. Sinun tulee olla kirjautuneena GitHub-tilillesi, jotta voit forkata repoja.
- Mene sen GitHub-repon sivuille, johon haluat ehdottaa muutosta.
- Napsauta sivun oikeassa yläkulmassa olevaa Fork-nappia.
- Tämä luo kopion reposta sinun omalle GitHub-tilille.
![Repon forkkaus](https://rhyawdd.netlify.app/vrl/1.png)