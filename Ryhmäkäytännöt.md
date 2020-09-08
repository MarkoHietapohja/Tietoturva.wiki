# Toimialueen ryhmäkäytäntö (Default Domain Policy)

Toimialuetta koskevaan ryhmäkäytäntöön tehtiin seuraavat muutokset:

* Tili lukkiutuu kolmesta virheellisestä salasanasta
* Ainoastaan järjestelmänvalvoja voi avata lukituksen
* Virheellisten salasanojen laskuri nollataan 24 tunnissa
* Pakotettu uloskirjaus sallittujen kirjautumisaikojen ulkopuolella

### Skripti ryhmäkäytäntöjen dokumentointiin

Ryhmäkäytännöt voi dokumentoida skriptin `GPOraportti.ps1` avulla.

```powershell
# skripti joka tuottaa  HTML -pohjaisen raportin ryhmäkäytännöistä

# Kysytään käyttäjältä tiedostonimi ja polku
$Tiedosto = Read-Host -Prompt " Anna tiedoston polku ja nimi"

# Luodaan kaikki GPO;t sisältävä HTML-raportti ja tallennetaan se
Get-GPOReport -All -ReportType Html -Path $Tiedosto
```

### Ryhmäkäytäntöraportti

Viimeisin [Raportti](https://github.com/MarkoHietapohja/Tietoturva/blob/master/GPO-raportti.html) löytyy Code-sivulta.