# Protoilu
Silloin, kun halutaan nopeasti näyttää asiakkaalle sovelluksen toimintaa, tehdään usein ns. prototyyppejä. Web-sovelluksissa käytetään usein Figmaa. C#-sovelluksiin se ei kuitenkaan sovellu, jolloin voi käyttää Office-paketin Access-lomakkeita, käyttöliittymän suunnitteluun ja esittelyyn.

# SQL Server näkymät
Käyttöliittymässä tarvitaan usein useammasta taulusta saatavia tietoja tai joudutaan yhdistämään eri sarakkeiden tietoja. Luomalla näkymiä tietokantapalvelimille saadaan tarvittavat tiedot. Seuraavassa esimerkissä luodaan näkymä, jolla yhdistetään sukunimi ja etunimi yhdeksi tiedoksi Access:n yhdistelmäruutua (combo box) varten.

```sql 
USE [Laite2]
GO

/****** Object:  View [dbo].[LainaajaLista]    Script Date: 20/08/2024 9.53.56 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[LainaajaLista]
AS
SELECT        TOP (100) PERCENT LainaajaID, Sukunimi + ' ' + Etunimi AS Kokonimi
FROM            dbo.Lainaaja
GO
```
Näkymää hyödynntetään seuraavassa lomakeessa:

Sovellusta varten tarvitaan seuraavat näkymät

Lainassa olevat laitteet: lainauspäivä on määritelty, palautuspäivä puuttuu
Vapaat laitteet, ei lainauspäivää, joka olisi tänään tai tulevaisuudessa ja palautuspäivä kirjaamatta
Laitteet, joista varaus nyt tai tulevaisuudessa
Laitteet, jotka ovat lainassa tai niistä on varaus tälle päivälle eli onko laite tänään varattuja
Laitteet, jotka ovat tänään vapaana
Laitteet, jotka ovat vapaana halutulla aikavälillä
💡 NULL-arvot, suurempi tai yhtäsuuri, joukko-opillinen erotus (EXCEPT)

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
* IDListaEiVapaaTanaan on unioni kahdesta edellisestä näkymästä. Listaa ID: sekä lainassa olevista että varatuista laitteista
* IDListaVapaatLaitteetTanaan on lista kuluvana päivänä lainattavissa olevien laitteiden tunnuksista. Se on toteutettu joukko-opillisena erotuksena

```
USE [Laite]
GO

/****** Object:  View [dbo].[IDListaLainassa]    Script Date: 22.8.2024 13.24.47 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[IDListaLainassa]
AS
SELECT        LaiteID
FROM            dbo.Lainaus
WHERE        (Palautuaspaiva IS NULL)
GO

```

```
USE [Laite]
GO

/****** Object:  View [dbo].[IDListaVarausTanaan]    Script Date: 22.8.2024 13.36.14 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[IDListaVarausTanaan]
AS
SELECT        LaiteID
FROM            dbo.Varaus
WHERE        (Paattyy >= GETDATE()) AND (Alkaa <= GETDATE())
GO

```

```

USE [Laite]
GO

/****** Object:  View [dbo].[IDListaEiVapaaTanaan]    Script Date: 22.8.2024 13.38.03 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[IDListaEiVapaaTanaan]
AS
SELECT        dbo.IDListaLainassa.LaiteID
FROM            dbo.IDListaLainassa 
                       UNION
SELECT dbo.IDListaVarausTanaan.LaiteID
FROM dbo.IDListaVarausTanaan
GO

```

```

USE [Laite]
GO

/****** Object:  View [dbo].[IDListaVapaatLaitteetTanaan]    Script Date: 22.8.2024 13.40.18 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[IDListaVapaatLaitteetTanaan]
AS
SELECT        dbo.Laite.LaiteID
FROM            dbo.Laite
EXCEPT
SELECT dbo.IDListaEiVapaaTanaan.LaiteID
FROM dbo.IDListaEiVapaaTanaan
GO

```

Joukko-opillisen erotuksen sijaan olisi voinut myös käyttää listaehtoa:

```

-- Esimerkki listan käyttämisestä kyselyn ehtona
USE Laite
GO

SELECT * 
FROM dbo.Laite
WHERE LaiteID NOT IN (SELECT dbo.IDListaEiVapaaTanaan.LaiteID FROM dbo.IDListaEiVapaaTanaan)

```

Esimerkissä näytetään laitteen kaikki tiedot. Jos halutaan pelkät ID:t, muutetaan tähden tilalle dbo.Laite.LaiteID.

Joukko-opin avulla tuotetusta vapaiden laitteiden ID-listanäkymää käytetään lopuksi Laitevalinta-yhdistelmäruudun tietolähteenä luomalla seuraava näkymä:

```

USE [Laite]
GO

/****** Object:  View [dbo].[LaiteValintaVapaaTanaan]    Script Date: 22.8.2024 14.09.01 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[LaiteValintaVapaaTanaan]
AS
SELECT        dbo.Laite.LaiteID, dbo.Laite.Laitetyyppi, dbo.Laite.Nimi, dbo.Laite.Lisatieto
FROM            dbo.Laite INNER JOIN
                         dbo.IDListaVapaatLaitteetTanaan ON dbo.Laite.LaiteID = dbo.IDListaVapaatLaitteetTanaan.LaiteID
GO

```

Tämän näkymän avulla on toteutettu lomake Uusi Lainauslomake joka antaa ottaa lainaan vain vapaana olevia laitteita:
