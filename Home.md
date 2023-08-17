# Sovelluksen perusarkkitehtuuri
Sovellus koostuu web-sivustosta, joka näyttää sähkön tuntihinnat seuraavan 24 tunnin ajalta päivittäin kello 12.00. Lisäksi se hakee Ilmatieteen laitoksen sääennustedataa. Tavoitteena on luoda ennustemalli pidemmän aikavälin sähkön hinnan arviointiin. Sivuston palvelin tallentaa keräämänsä tiedot **SQL**-pohjaiseen tietokantapalvelimeen. Sivusto toteutetaan **MVC**-mallin mukaisesti **Node.js**-palvelimen avulla. Palvelimen hintatietojen perusteella kodin sähkölaitteita voidaan ohjata **Raspberry Pi** -mikrokontrollerin avulla.

![Sovelluksen perusarkkitehtuuri.](https://github.com/JoonasPitk/SmartHomeEsim/blob/main/docs/pictures/arkkitehtuurismarthomeesim.png)


## Web-palvelin
Palvelin toteutetaan Node.js-kirjaston toimintojen avulla. Seuraavassa taulukossa on joitain linkkejä vanhoihin Node.js-harjoituksiin ja internetin tietolähteisiin.

| Linkki | Sisältö |
|---|---|
| [PostgreSQL WEB API -wikisivut](https://github.com/MikaVainio/PostgreSQL-WEB-API/wiki) | Perustietoja Node-pohjaisen API:n rakentamiseen. |
| [Huoltotietokanta-wikisivut](https://github.com/MikaVainio/Huoltotietokanta/wiki) | Hyödyllisiä linkkejä tukisivuihin. |
| [Node.js - Express Framework](https://www.tutorialspoint.com/nodejs/nodejs_express_framework.htm) | Tutoriaali Express-kirjaston käyttämisestä Node.js-palvelimessa.
| [Express/Node introduction](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction) | Node.js- ja Express-kirjastojen esittely MDN:n sivustolla. |


## Tietokantapalvelin
Asiakas käyttää ennestään PostgreSQL-palvelinta, joten sovelluksen tietokannaksi tulee PostgreSQL 14.

| Linkki | Sisältö |
|---|---|


## Välityspalvelin
Asiakkaalla on käytössä Linux-pohjainen NGINX.palvelin, joka toimii reverse proxy -tilassa ja välittää varsinaisen web-palvelimen tiedot asiakasohjelmistoille.

| Linkki | Sisältö |
|---|---|


# Asiakasvaatimukset
Asiakas haluaa, että sovelluksella on seuraavat perusominaisuudet:
1. Sovellusta voidaan käyttää erilaisilla laitteilla. Sää- ja sähkön hintatietoja tutkitaan useimmiten älypuhelimen näytöltä. Myöhemmin on tarkoitus lanseerata tabletilta käytettävä älykotisovellus. Satunnaisesti sovellusta käytetään myös tietokoneelta. Varsinaisesta kotiautomaatiosta huolehditaan Raspberry Pi -mikro-ohjaimen avulla.
2. Sovelluksen pitää näyttää sähkön hinta seuraavalle 24 tunnin jaksolle. Tiedot julkaistaan päivittäin klo 12.00.
3. Sovelluksen pitää näyttää paikkakunnan sääennuste seuraavalle viidelle vuorokaudelle.
4. Käyttäjän on voitava määritellä itse sähköhinnan "kipuraja", jonka ylimenevien tuntien pitää erottua selkeästi.
5. Sovelluksen pitää kerätä historiatiedot lämpötilasta, tuulesta ja sähkön tuntihinnasta ja niitä pitää voida selata.
6. Sovelluksen kohderyhmään kuuluvat eri ikäiset käyttäjät. Sitä ei ole lähtökohtaisesti suunniteltu diginatiiveille, vaan oletetaan, että käyttäjät eivät esim. tunne älylaitteissa käytettäviä eleitä. Niille voidaan rakentaa tuki, mutta sovellusta on voitava käyttää myös pelkkien painikkeiden avulla.


# Resursseja
| Linkki | Sisältö |
|---|---|
| [Figma](https://www.figma.com/) | Web-luonnosten ja prototyyppien tekemiseen tarkoitettu työkalu. |
| [Pexels](https://www.pexels.com/) | Kuvapankki |
| [Pixabay](https://www.pixabay.com/) | Kuvapankki |
