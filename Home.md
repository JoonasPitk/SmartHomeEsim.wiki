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