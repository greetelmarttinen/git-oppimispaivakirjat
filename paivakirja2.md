# Oppimispäiväkirja: Hajautettu git

__Mikä osion tehtävissä oli vaikeaa ja mikä helppoa? Mikä auttoi minua oppimaan? Miten selvitin esteet, jotka vaikuttivat tehtävän suorittamiseen?__

Tehtävä oli yllättävän helppo tehdä, sillä muutamilla aikaisemmilla kursseilla on tullut tehtyä repositoirioita, kloonattu sekä lisätty paikallisesti tehtyjä muutoksia staging -tilaan, commitoitu ja pushattu githubiin. Ainoa uusi asia mitä nyt tein, oli se että githubissa loin uuden tiedoston ja kokeilin fetch -toimintoa, ja sekin onnistui mutkattomasti.

## Osiossa käyttämäni Git-komennot

| Komento | Kuvaus |
| --------| ------ |
| git clone + url | githubista kopioitu repositorion url, mikä kloonataan koneelle, jossa voi paikallisesti työskennellä projektin parissa |
| git add . | lisätään muutokset staging -tilaan ennen commitointia |
| git commit -m "kommentit" | tehtyjen muutosten kommentit ja tallennus |
| git push | pushataan tehdyt muutokset githubiin |
| git status | seurataan tilannetta / git ohjeistaa, mitä tehdä seuraavaksi |
| git fetch | haetaan tiedosto etärepositoriosta (githubista) |
| git remote add origin + url | liitetään github etärepositorioksi paikallisessa projektikansiossa|
| git push -u origin master | pusketaan paikallinen master githubiin |
| git merge origin/master | yhdistetään origin/master-haaran muutokset --> paikallinen ja etärepositorio on nyt synkassa |
| git branch | tarkistetaan, missä haarassa ollaan |
