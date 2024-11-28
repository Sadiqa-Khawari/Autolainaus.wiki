# käsitemalli
Tietokannan käsitelmalli (ER-kaavio) on seuraava:

![Autolainaussovelluksen käsitelmä](https://github.com/Sadiqa-Khawari/Autolainaus/blob/development/docs/pictures/AutolainausArchitect.png)

Tietokanta koostuu kahdesta pääkäsitteestä `lainnja`ja `auto`. Välittävänä käsitteenä toimii `lainaus`joka yhdistää käsitteet toisiinsa 1-moneen-relaatiolla. Käsitemallia luetaan sanallisesti: "Yhdellä lainaajalla on monta lainausta ja autolla on monta lainausta" Lainaustapahtumassa `lainaus` voi olla kerrallaan vain yksi `lainaaja` ja yksi `auto`.

# Tietokannan hallintajärjestelmä
Sovelluksen tietokannaksi on ennalta valittu **PostgreSQL**, joka on valmiiksi asennettuna työasemissa. Halli