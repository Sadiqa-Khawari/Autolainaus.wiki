Erityisesti selaimella ilman käyttäjän luotettavaa tunnistamimista toimivat sovellukset ovat alttiita erilaisille hyökkäyksille. Yksi yleisimmistä hyökkäyksistä on SQL-injektio. Siinä hyökkääjä syöttää käyttöliittymään arvon, joka sisältää SQL-koodia. Jos sovellus on rakennettu huonosti ja sovelluksen käyttöoikeuksia ei ole rajoitettu, seuraukset voivat olla tuhoisia.

Sovelluskehittäjän ajatus SQL-lauseesta ja käyttöliittymästä, jolla lisätään rivi asiakas-tauluun:

```python
INSERT INTO asiakas (nimi, ika) VALUES ('Kunto Kalpa', 57)
```
Pahantahtoinen käyttäjä hyödyntää SQL-injektiota syöttämällä datan lisäksi myös SQL-koodia

```python
-- Tallennetaan asiakkaan tiedot asiakas-tauluun
INSERT INTO asiakas (nimi, ika) VALUES ('Jonne Janttari', 17); DELETE FROM asiakas --)
```