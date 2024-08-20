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

