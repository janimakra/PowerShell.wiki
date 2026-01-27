## Haetaan kaikkien tietokoneiden tiedot AD:sta ja tallennetaan ne CSV-tiedostoon

``` 
# Muuttuja tiedostoon nimi ja polku
$Tiedosto = "C:\Users\Administrator\Documents\konetilit.csv"

# Muuttuja johon tallennetaan konelista
$Konelista = Get-ADComputer -Filter *

# Näytetään tulokset koneen ruudulla 
$Konelista | Out-GridView
 
# Tallennetaan  konelista CSV-tiedostoon
$Konelista | Export-Csv -Path $Tiedosto -Delimiter ";" -Encoding Unicode
 
```

```
# Skripti AD:n ryhmien ja niiden jäsenten dokumentointiin
# =======================================================

# Kysytään käyttäjältä, mihin tiedot tallennetaan
$CsvTiedosto = Read-Host "Anna tiedoston nimi ja polku"

# Tallennetaan ryhmät muuttujaan
$Ryhmät = Get-ADGroup -Filter *

# Luodaan vektorimuuttuja, johon tulokset sijoitetaan
$Tulokset = @()

# Otetaan ryhmät yksitellen käsittelyyn silmukassa
forEach($Ryhmä in $Ryhmät)
{
    # Tallennetaan ryhmän jäsenet muuttujaan
    $Jäsenet = Get-ADGroupMember -Identity $Ryhmä.SamAccountName
    Write-Host "Haetaan jäsentiedot ryhmästä $Ryhmä"
    
    # Luodaan silmukka, jossa käsitellään jäsenet yksitellen
    forEach($Jäsen in $Jäsenet)
    {
        $Tulos = New-Object -TypeName PSObject
        $Tulos | Add-Member -MemberType NoteProperty -Name Ryhmä -Value $Ryhmä.SamAccountName
        $Tulos | Add-Member -MemberType NoteProperty -Name Nimi -Value $Jäsen.name
        $Tulos | Add-Member -MemberType NoteProperty -Name Tunnus -Value $Jäsen.SamAccountName
        $Tulokset = $Tulokset + $Tulos
    }
}

$Tulokset | Export-Csv -Path $CsvTiedosto -Delimiter ":" -Encoding Unicode
Write-Information "Ryhmät ja niiden jäsenet tallennettu tiedostoon $Csvtiedosto"
```
