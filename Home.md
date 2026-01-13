## Haetaan kaikkien tietokoneiden tiedot AD:sta ja tallennetaan ne CSV-tiedostoon

``` 
# Muuttuja tiedostoon nimi ja polku
$Tiedosto = "C:\Users\Administrator\Documents\konetilit.csv"
 
# Muuttuja, johon tallennetaan konelista
$Konelista = Get-ADComputer -Filter *
 
# Tallennetaan  konelista cvs-tiedostoon
$Konelista | Export-Csv -Path $Tiedosto -Delimiter ";" -Encoding Unicode
 
# Näytetään tulokset koneen ruudulla 
$Konelista | Out-GridView
```