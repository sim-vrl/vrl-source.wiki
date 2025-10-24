# *work in progress*

Pull Request (PR) tarkoittaa ehdotuksen tekemistä projektin pääkoodiin, joka sijaitsee repositoriossa (repo) GitHubissa. Kuka tahansa GitHub-käyttäjä voi haarukoida (fork) repon, jotta hän pääsee tekemään ehdotuksia GitHubissa oleviin repositorioihin.

PR-prosessi etenee yksinkertaisuudessaan seuraavasti: haarukointi, kloonaaminen, muutosten tekeminen, commitointi, pushaaminen ja pull requestin luominen. PR:n tekeminen ei päivitä tehtyjä muutoksia suoraan projektiin, vaan jonkun contributorin tulee tarkastaa, hyväksyä ja yhdistää (merge) PR projektiin.

VRL:n tapauksessa on sovittu, että mitään muutoksia projektiin ei tehdä ilman, että työstetään aktiivisena olevaa ongelmaa (issue), joka on jo listattu GitHubin issues-välilehdelle. Issuet kerätään VRL:n tuen sähköpostista ja VRL:n Discord-palvelimelta ”Koodiongelmat”-kanavalta. Vain contributorit voivat lisätä issueita. Työn alla olevat issuet on nähtävissä [GitHubissa Issues-välilehdellä](https://github.com/sim-vrl/vrl-source/issues). Jokainen muutos tehdään myös omaan haaraansa (branch). Branch tulee nimetä issuen numeron mukaan, eli esim. ”VRL-019”.

## 1. Haarukoi (fork) repositorio
Ensimmäinen askel on luoda oma kopio repositoriosta, johon haluat ehdottaa muutosta.
- Mene sen GitHub-repon sivuille, johon haluat ehdottaa muutosta.
- Napsauta sivun oikeassa yläkulmassa olevaa Fork-nappia.
- Tämä luo kopion reposta sinun omalle GitHub-tilille.
![Repon forkkaus](https://ibb.co/TMRwN6XG)