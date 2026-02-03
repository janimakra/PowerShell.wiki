## Käyttäjän luominen skriptin perusteella
<details>
<summary>Luodaan salattu salasana</summary>

```
# Luodaan salattu salasana
$Password = ConvertTo-SecureString -String "Q2werty7" -AsPlainText -Force

# Käyttäjän etunimi
$FirstName = "Mikko"

# Käyttäjän sukunimi
$LastName = "Mallikas"

# Käyttäjän koko nimi
$FullName = "Mikko Mallikas"

# Tehdään käyttäjälle NetBIOS-tunnus
$WinNTUserId = "mikko.mallikas"

# Tehdään käyttäjälle nykyaikainen tunnus
$UserId = "mikko.mallikas@net2.intra"

# Varsinainen käyttäjän luontiskripti
New-ADUser -GivenName $FirstName -Surname $LastName -Name $FullName `
-SamAccountName $WinNTUserId -UserPrincipalName $UserId `
-AccountPassword $Password -Enabled 1
```
</details>

## Skripti, jolla luodaan käyttäjätilit CSV-tiedostosta

```
$Password = ConvertTo-SecureString "Q2werty7" -AsPlainText -Force

$UserData = Import-Csv -Path "C:\Users\Administrator\Documents\NewUsers2.csv" `
-Delimiter ";" -Encoding Default

$UserData | Out-GridView
$UserData | New-ADUser -AccountPassword $Password -Enabled 1

```

### Luodaan ryhmä joka lisää myös rooleja siihen.

<details>
<summary>Luodaan uusi ryhmä projektille</summary>

```
# Luodaan uusi ryhmä projektille

# Kysytään luotavan ryhmän nimi
$RyhmänNimi = Read-Host -Prompt "Mikä on ryhmän nimi?"
Write-Host "Ryhmän nimeksi tulee $RyhmänNimi"

# Kysytään CSV-tiedoston nimi ja polku, josta jäsenet löytyvät
$JäsenTiedosto = Read-Host "Anna tiedoston nimi ja polku, josta jäsenet löytyvät"
Write-Host "Luetaan jäsenten nimet tiedostossa $JäsenTiedosto"

# Muodostetaan lista CSV-tiedoston perusteella
$JäsenLista = Import-Csv -Path $JäsenTiedosto -Delimiter ";" -Encoding Default

# Luodaan uusi ryhmä
New-ADGroup -Name $RyhmänNimi -DisplayName $RyhmänNimi -GroupScope Global
Write-Host "Luotiin ryhmä nimeltä $RyhmänNimi"

# Luetaan listaa silmukassa ja lisätään jäsen kerrallaan ryhmään
foreach($Jäsen in $JäsenLista)
{
    Add-ADGroupMember -Identity $RyhmänNimi -Members $Jäsen.SamAccountName
    Write-Host "Lisättiin $($Jäsen.SamAccountName) ryhmään $RyhmänNimi"
}
Write-Host "Valmis"
```
</details>

### Skripti jolla poistetaan paljon käyttäjiä kerralla.

```
# Poistetaan AD:n käyttäjätilejä CSV-tiedoston perusteella

$Polku = Read-Host "Tiedosto, josta poistettavat henkilöt löytyvät on"

$Henkilölista = Import-Csv -Encoding Default -Path $Polku

foreach($Henkilö in $Henkilölista)
{
    $Identity = $Henkilö.SamAccountName
    Remove-ADuser -Identity $Identity -Confirm:0
    Write-Warning "Poistettiin käyttäjä $Identity"
}
```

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

## Skripti AD:n ryhmien ja niiden jäsenten dokumentointiin

```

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

## Ajastettu skripti

```
# Ajettavan skriptin nimi ja polku
$Skripti = "C:\Users\Administrator\Documents\Muutokset.ps1"

# PowerShell-ohjelman polku
$PSPolku = "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe"

# Määritellään suoritettava toiminto
$Toiminto = New-ScheduledTaskAction -Execute $PSPolku -Argument "-NonInteractive -NoLogo -NoProfile -File $Skripti"

# Määritellään ajoaikataulu
$Käynnistys = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Tuesday -At "20:25"

# Määritellään uusi työ scheduler-ohjelman työjonoon
$Työ = New-ScheduledTask -Action $Toiminto -Trigger $Käynnistys -Settings (New-ScheduledTaskSettingsSet)

# Rekisteröidään työ scheduler-ohjelmaan
$Työ | Register-ScheduledTask -TaskName "MuutosDokumentointi" -User "NET2\Administrator" -Password "Q2werty7"
```

<details>
   <summary> Ajettu skripti </summary>

```
# Kysytään käyttäjältä, mihin tiedot tallennetaan
$CsvTiedosto = "C:\Users\Administrator\Documents\ADGroupsAndMembers.csv"

# Tallennetaan ryhmät muuttujaan
$Ryhmät = Get-ADGroup -Filter *

# Luodaan vektorimuuttuja, johon tulokset sijoitetaan
$Tulokset = @()

# Otetaan ryhmät yksitellen käsittelyyn silmukassa
forEach($Ryhmä in $Ryhmät)
{
    # Tallennetaan ryhmän jäsenet muuttujaan
    $Jäsenet = Get-ADGroupMember -Identity $Ryhmä.SamAccountName
    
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
```

</details>

<details>
   <summary> Ajettu Skripti 2 </summary>

```
class GroupAndUserData
{
    [String]$GroupName
    [String]$UserName
    [String]$UserSamAccountName
}

# Kysytään käyttäjältä, mihin tiedot tallennetaan
$CsvTiedosto = "C:\Users\Administrator\Documents\ADGroupsAndMemb.csv"

# Tallennetaan ryhmät muuttujaan
$Ryhmät = Get-ADGroup -Filter *

# Luodaan vektorimuuttuja, johon tulokset sijoitetaan
$Oliovektori = @()

# Otetaan ryhmät yksitellen käsittelyyn silmukassa
forEach($Ryhmä in $Ryhmät)
{
    # Tallennetaan ryhmän jäsenet muuttujaan
    $Jäsenet = Get-ADGroupMember -Identity $Ryhmä.SamAccountName
    
    # Luodaan silmukka, jossa käsitellään jäsenet yksitellen
    forEach($Jäsen in $Jäsenet)
    {
        
        $Olio = [GroupAndUserData]::New()
        $Olio.UserName = $Ryhmä.SamAccountName
        $Olio.GroupName = $Jäsen.name
        $Olio.UserSamAccountName = $Jäsen.SamAccountName
        $Oliovektori = $Oliovektori + $Olio
    }
}

$Oliovektori | Export-Csv -Path $CsvTiedosto -Delimiter ":" -Encoding Unicode

```
</details>