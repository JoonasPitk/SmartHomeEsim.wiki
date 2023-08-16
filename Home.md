# Sovelluksen perusarkkitehtuuri

Sovellus koostuu web-sivustosta, joka näyttää sähkön tuntihinnat seuraavan 24 tunnin ajalta päivittäin kello 12.00. Lisäksi se hakee Ilmatieteen laitoksen sääennustedataa. Tavoitteena on luoda ennustemalli pidemmän aikavälin sähkön hinnan arviointiin. Sivuston palvelin tallentaa keräämänsä tiedot **SQL**-pohjaiseen tietokantapalvelimeen. Sivusto toteutetaan **MVC**-mallin mukaisesti **Node.js**-palvelimen avulla. Palvelimen hintatietojen perusteella kodin sähkölaitteita voidaan ohjata **Raspberry Pi** -mikrokontrollerin avulla.

![Sovelluksen perusarkkitehtuuri.](https://github.com/JoonasPitk/SmartHomeEsim/blob/main/docs/pictures/arkkitehtuurismarthomeesim.png)