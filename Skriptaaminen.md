# Skriptaaminen

Tietokanta voidaan kokonaisuudessaan asentaa tuotantojärjestelmään skriptin avulla.
Joskus taas halutaan lisätä (CREATE), poistaa (DROP) tai muuttaa (ALTER) yksittäisiä tietokantaobjekteja, kuten tauluja, indeksejä tai näkymiä. Niille tehdään usein objektikohtaiset skriptit.

## Objektien sktriptaaminen

SQL Server Management Studiossa skriptin luominen onnistuu hiiren 2-painikkeella, valitsemalla script _objektityyppi_ as. Sivuvalikosta valitaan halutaanko luonto, poisto tai muutos tai niiden yhdistelmä. Valikossa ei kuitenkaan ole skriptiä, joka selvittäisi ensin onko objekti olemassa, ennen kuin se tekee halutun toiminnon. Okjektin olemassa olon voi tarkistaa esim. seuraavilla tavoilla. 

### Tietokannan olemassaolon selvittämionen

```tsql

--Selvitetään onko tietokanta olemassa funktiolla DB_ID
SELECT DB_ID('Esimerkki')
```
### Tietokantaobjektin olemassaolon selvittäminen