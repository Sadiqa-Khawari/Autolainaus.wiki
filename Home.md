# Projektin alkutoimet
Projektin aluksi luodaan repositorioon **virtuaaliympäristö komennolla** `python -m venv venv`. Ympäristö aktivoidaan `venv\scripts`-hakemistosta komennolla `.\Activate.ps1`. Aktivoinnin jälkeen varmistetaan, että käytetään venv:n python tulkkia. Sen varmistamiseksi voi luoda Python-tiedoston, jolloin tulkki ja sen versiotiedot näkyvät Visual Studio Coden tilarivillä.

Virtuaaliympäristön luonnin jälkeen päivitetään pakettienhallintasovellus pip komennolla `python -m pip install --upgrade pip`

Kun pakettien hallinta on päivitetty asennetaan PySide6:n kirjastot komennolla `pip install PySide6`. Uusien kirjastojen latauksen jälkeen päivitetään `requirements.txt-tiedosto komennolla ``pip freeze > requirements.txt`. Muut sovelluskehittäjät voivat tämän jälkeen päivittää oman repositorionsta riippuvuudet komennolla `pip install -r requirements.txt`
 
# Käyttöliittymätiedoston kääntäminen Python-koodiksi
Visual Studio Code -laajennus `Qt` for `Python` mahdollistaa `.ui`-tiedostojen automaattisen konvertoinnin. Jos laajennus ei käynnisty:

1. Sulje Visual Studio Code
1. Avaa se uudelleen
1. Tallenna ui-tiedosto QtDesignerissa uudelleen. Varmista, että tallennukansio on VSCodeessa projektin juurikansio.
1. Kuittaa laajennuksen ilmoitusikkuna OK-painikkeella.
Jos `_ui.py`-tiedostoa ei muodostu, sen voi myös tehdä komentoriviltä `pyside6-uic tiedosto.ui  -o tiedosto_ui.py`, jossa `tiedosto` on QtDesignerin käyttöliittymätiedoston nimi.

# Sovelluksen moduulirakenne
Ohjelmisto hyödyntää PostgreSQL-tietokantapalvelinta. Siinä on kaksi erillistä sovellusta:

1. Opiskelijan sovellus, joka mahdollistaa ainoastaa auton lainaamisen ja palauttamisen. Sen pääikkunan sisältö on määritelty tiedostossa lending.ui. Python kielelle käännetty tiedosto on `lending_ui.py` ja varsinainen ohjelmatiedosto `lending.py`
1. Opettajan sovellus, joka mahdollistaa uusien opiskelijoiden ja autojen rekisteröinnin. Pääikkuna on administrative.ui. Python kielelle käännetty tiedosto on `administrative_ui.py` ja varsinainen ohjelmatiedosto `administrative.py`
Lisäksi sovellukset käyttävät yhteisiä moduuleita, jotka ilmenevät seuraavasta taulukosta:

<html>
<body>
<!--StartFragment-->
Tiedosto | Käyttötarkoitus
-- | --
cipher.py | Moduuli, jonka funktioiden avulla salataan ja puretaan asetustiedostoissa olevat salasanat
settings.json | Tietokantapalvelimen astukset on tallennettu JSON-objektiin

<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: var(--base-size-16); color: rgb(240, 246, 252); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Tiedostojen väliset riippuvuudet ilmenevät seuraavasta kaaviosta:</p><!--EndFragment-->
</body>
</html>




