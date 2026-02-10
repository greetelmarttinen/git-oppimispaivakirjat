# Oppimispäiväkirja: Paikallinen git

__Mikä osion tehtävissä oli vaikeaa ja mikä helppoa? Mikä auttoi minua oppimaan? Miten selvitin esteet?__

Vaikeinta tehtävissä oli hahmottaa ja ymmärtää erilaisia peruutustoimintoja, ja mikä peruutustoiminto tekee mitäkin. 

Tehtävänannot tuntuvat myös hieman sekavilta eivätkä ole johdonmukaisia edes näin kurssin alkuvaiheessa, kun kaikki on niin uutta. Sen takia pyysin ChatGPT:ltä apua ymmärtämään tehtävänantoja selkeämmin.

Helppoa oli perustoiminnot, sillä Ohjelmointi 2 kurssilla käytiin joitain komentoja läpi. Uutena ja yllättävän ymmärrettävänä asiana opin ominaisuushaaroista.

## Osiossa käyttämäni Git-komennot

| Komento | Kuvaus |
| --------| ------ |
| echo. > tiedoston_nimi.txt | tiedoston luomiseen tarkoitettu komento |
| cd | hakemiston vaihtaminen |
| cd .. | hakemiston vaihtaminen taaksepäin/ylemmäs |
| dir | hakemiston sisällön tarkastelu, mitä tiedostoja sisältää |
| index.html . | avaa tiedoston selaimessa |
| code index.html . | avaa tiedoston vscodessa |
| git add . | lisätään tehdyt muutokset staging -tilaan |
| git commit -m "muutosten kommentit" | tallennetaan tehdyt muutokset Git-versionhallintaan kommentteineen |
| git status | työhakemiston git-tilan tarkastelu |
| git branch | nähdään missä haarassa ollaan |
| git switch -c tyylit | loin ja siirryin uuteen haaraan  |
| git mv hello.html index.html | tiedoston nimen muuttaminen |
| git rm test.txt | tarpeettoman tiedoston poistaminen |
| git log | git committien tarkastelu |
| git log --stat | yksityiskohtaisempi committien tarkastelu |
| git merge --no-ff tyylit | tyylit -haaran lisääminen master-haaraan|
| git clone  -url- | url:in kloonaaminen |
