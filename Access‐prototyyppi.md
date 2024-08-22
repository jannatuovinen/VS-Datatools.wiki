# Protoilu
Silloin, kun halutaan nopeasti näyttää asiakkaalle sovelluksen toimintaa, tehdään usein ns. prototyyppejä. Web-sovelluksissa käytetään usein Figmaa. C#-sovelluksiin se ei kuitenkaan sovellu, jolloin voi käyttää Office-paketin Access-lomakkeita, käyttöliittymän suunnitteluun ja esittelyyn.

# SQL Server näkymät
Käyttöliittymässä tarvitaan usein useammasta taulusta saatavia tietoja tai joudutaan yhdistämään eri sarakkeiden tietoja. Luomalla näkymiä tietokantapalvelimille saadaan tarvittavat tiedot. Seuraavassa esimerkissä luodaan näkymä, jolla yhdistetään sukunimi ja etunimi yhdeksi tiedoksi Access:n yhdistelmäruutua (combo box) varten.
```sql 
USE [Laite2]
GO

/****** Object:  View [dbo].[Lainaajat]    Script Date: 20/08/2024 9.53.56 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[Lainaajat]
AS
SELECT        TOP (100) PERCENT LainaajaID, Sukunimi + ' ' + Etunimi AS Kokonimi
FROM            dbo.Lainaaja
GO
```

``` -- Näkymä, joka näyttää lainassa olevien laitteiden ja niiden lainaajien tiedot

USE [Laite2]
GO

/****** Object:  View [dbo].[Lainassa olevat laitteet]    Script Date: 22.8.2024 9.44.12 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[Lainassa olevat laitteet]
AS
SELECT        dbo.Laite.Laitetyyppi, dbo.Laite.Nimi, dbo.Lainaus.Lainauspaiva, dbo.Lainaaja.Sukunimi, dbo.Lainaaja.Etunimi, dbo.Lainaaja.Ryhma, dbo.Lainaus.Palautuaspaiva
FROM            dbo.Lainaus INNER JOIN
                         dbo.Laite ON dbo.Lainaus.LaiteID = dbo.Laite.LaiteID INNER JOIN
                         dbo.Lainaaja ON dbo.Lainaus.LainaajaID = dbo.Lainaaja.LainaajaID
WHERE        (dbo.Lainaus.Palautuaspaiva IS NULL)
GO
```
Sovellusta varten tarvitaan seuraavat näkymät
* Lainassa olevat laitteet: lainauspäivä on määritelty, palautuspäivä puuttuu
* Vapaat laitteet, ei lainauspäivää, joka olisi tänään tai tulevaisuudessa ja palautuspäivä kirjaamatta
* Laitteet, joista varaus nyt tai tulevaisuudessa
* Laitteet, jotka ovat lainassa tai niistä on varaus tälle päivälle eli onko laite tänään varattuna
* Laitteet, jotka ovat tänään vapaana
* Laitteet, jotka ovat vapaana halutulla aikavälillä

NULL-arvot, suurempi tai yhtäsuuri, joukko-opillinen erotus (EXCEPT)

## Aktiiviset varaukset

Aktiiviset varaukset saadaan seuraavasta näkymästä:

```tsql
USE [Laite2]
GO

/****** Object:  View [dbo].[Aktiiviset varaukset]    Script Date: 22.8.2024 13.20.00 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[Aktiiviset varaukset]
AS
SELECT        Paattyy, Sukunimi, Etunimi, Ryhma, Laitetyyppi, Nimi, Alkaa
FROM            dbo.KaikkiVaraukset
WHERE        (Paattyy >= GETDATE())
GO
```
Näkymä näyttää varauksen tiedot, mikäli varaus päättyy tulevaisuudessa tai kuluvan päivän kuluessa.
´Getdate()`-funktio palauttaa kuluvan päivän päivämäärän.

## Listat laitetunnuksista
Varattujen ja lainassa olevien laitteiden selvittämiseksi tietokantaan on luotu seuraavat näkymät
* IDListaLainassa, joka antaa listana palauttamattomien laitteiden ID:t
* IDListaVarausTanaan, joka listaa laitteet, joilla on varaus kuluvana päivänä
* IDListaEiVapaaTanaan on unioni kahdesta edellisestä näkymästä. Listaa ID: skeä lainassa olevista, että varatuista laitteista.
* IDListaVapaatLaitteetTanaan on
