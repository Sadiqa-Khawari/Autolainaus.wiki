## Resurssitiedostot
Kuvat ja kuvakkeet kannattaa tallentaa erilliseen resurssitiedostoon, jolloin sovelluksen muuntaminen `exe`-tidostoksi PyInstaller-ohjelmalla yksinkertaistuu. QtDesigner sisältää Resource Browser -työkalun, jonka avulla resurssitiedosto luodaan:

![image](https://github.com/user-attachments/assets/7d42f5bb-9600-49af-b49b-bbb60b5a8919)

Esimerkissä on `user.py` ohjelmaan liittyvä kansio `uiPictures` ja siinä olevista kuvista luotu resurssitiedosto. Klikkaamalla kiintoavain-kuvaketta saadaan näkyviin työkalu, jolla resurssitiedostot luodaan:

![image](https://github.com/user-attachments/assets/7d8e5e71-82ce-4688-a501-30adaaa98262)

Luodaan uusi resurssitiedosto (1), jonka jälkeen luodaan virtuaalinen alikansio eri tyyppisille resursseille (2). Tämän jälkeen lisätää varsinaiset kuvatiedostot (3).

Resurssitiedosto kannattaa sijoittaa projektin juurihakemistoon. Kuville voi määritellä oman kansion (`uiPictures`), jolloin juuren tiedostomäärä pysyy järkevänä. Prefix / Path on resurssitiedoston virtuaalinen kansio, joka mahdollistaa erilaisten resurssien ryhmittelyn. Kuvassa se on `pictures`. Työkalu luo juurihakemistoon tiedoston `userUIResources.qrc`. Käyttöliittymän kääntämisen jälkeen syntyy myös `userUiResources_rc.py`-tiedosto.

Tämän jälkeen resurssitiedostosta voi valita kuvia ja kuvakkeita käyttöliittymän elementeille:

![image](https://github.com/user-attachments/assets/d585f08a-1e1a-4806-9233-3863be2b82d4)





