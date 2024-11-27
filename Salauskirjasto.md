# Salauskirjasto
Salasanoja ei pitäisi koskaan tallentaa sovelluksen asetuksiin **selväkielisessä (plain text)**-muodossa. Python- kirjosto `cryptography`-muodollistaa tiedostojen ja yksittäisten merkijonojen salaamisen. Salatusta tekstistä käytetään termiä **salateksi (cryptotext)**. Salausta voidan periaatteessa tehdä kahdella eri tekniikalla: **symmetrinen** tai **asymmetrinen** salauksella. Symmetrist salausta eli ns.  salaisen avaimen salausta tehdään siten, että salaamaton ns. selkoteksti muutetaan salakieliseksi kryptotekstiksi käyttämällä salausfunktiota ja salausavainta. Salakielinen teksti muutetaan takaisin selkotekstiksi salausfunktion käänteisfunktiolla käyttäen samaa avainta.

> 🗝️ Klassisin salaus lienee **Caesar** salaus, jota Rooman keisarin Julius Caesarin kerrotaan käyttäneen viesteissään roomalaisille sotapäälliköille. Esim. Viestin sisältö on selkotekstinä "MOI" salausfunktiona on yhteenlasku (+) ja avaimena on luku 3. Salattaessa siirretään kirjaimi aakkosissa avaimen verran ateenpäin: "PRL" Viosti puretaan käänteisfunktiolla, joka on vähennyslasku (-) jolloin "PRL":stä saadaan alkuperäinen "MOI"

Asymmetrinen salaus taas perustuu funktioihin, joille ei ole olemassa käänteisfunktiota. Silloin salausta ei voi purkaa enää sillä avaimella, jolla salaus on tehty. Tarvitaan toinen funktio ja toinen avain, jolla salaus puretaan. Avainta, jolla salakirjoitetaan kutsutaan julkiseksi avaimeksi (public key) ja avainta, jolla purkaminen tapahtuu **yksityisavaimerksi (private key)** Teknologia perustuvat matemaattikkojen Rivest, Shamir ja Adelman tekemiin alkuluku (prime number) tutkimuksiin.

## Cryptography-kirjasto
Kirjasto on ulkoinen kirjasto, joka asennetaan komennolla `pip install cryptograghy` ja se kannattaa saman tien listä `requirements.txt`-tiedostoon. kirjastossa on **Ferenet**-salaus symmetriseen, esim. tallennettavien salasanojen, suojaukseen. Asymmetriseen salaukseen voi käyttää **RSA**-salausta,  joka sisältää myös työkalut käyttäjän luotettavaan tunnistamiseen.

> :bulb: Tavanomaiseen sähköpostin ja tiedostojen salaukseen kannattaa käyttää **GPG-WIN**-sovellusta. Sen mukana tulee pdf-ohje, Jossa on kerrottu hauskasti erilaisista salaustekniikoista ja niiden toiminnasta. https://www.gpg4win.org/index.html Mac-käyttäjät löytävät vastaavat työkalut osoitteesta: https://gpgtools.org/

### Fernet-salaus
Kirjastosta löytyvästä `fernet`-moduulista löytyy `Fernet`-luokka, jonka avulla voidaan suorittaa salaaminen, salauksen purkaminen sekä luoda oikean mittainen avain. Salaus käyttää tavukoodia (byte), jotta salausavaimen merkit ja salakirjoitettavan tekstin merkit ovat suoraan matemaattisesti yhdistettävissä loogisilla operaatioilla.

Seuraavassa esimerkissä on koodi, joka salakirjoittaa ja purkaa salasanan:

```python

# KIRJASTOJEN JA MODUULIEN LATAUS
# -------------------------------

# Fernet-salauksen moduuli
from cryptography import fernet 

# Luodaan oikean mittainen salausavain
chipherKey = fernet.Fernet.generate_key()

# Määritellään salaualgoritmi käyttämään luotua avainta
chipher = fernet.Fernet(chipherKey)

# Määritellään teksti tavuiksi (8 bit)
plainPassword = b'Q2werty7'

# Suoritetaan salaus
encryptedPassword = chipher.encrypt(plainPassword)

print('Salatussa muodossa:', encryptedPassword)

# Puretaan salaus ja poistetaan byte code -merkintä merkkijonosta
decryptedPassword = chipher.decrypt(encryptedPassword).decode()

print('Salaus purettuna salasana on', decryptedPassword)
```