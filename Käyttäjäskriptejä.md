## Haetaan käyttäjätiedot AD:sta


### Vaihtoehto 1
```
Get-ADUser -Filter * | Get-Member
```

## Käyttäjän luominen skriptin perusteella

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

### Vaihtoehto 2
```
Get-ADUser -Identity mikko.mallikas
```

## Skripti, jolla luodaan käyttäjätilit CSV-tiedostosta

```
$Password = ConvertTo-SecureString "Q2werty7" -AsPlainText -Force

$UserData = Import-Csv -Path "C:\Users\Administrator\Documents\NewUsers2.csv" `
-Delimiter ";" -Encoding Default

$UserData | Out-GridView
```

### Tämä komento lisätään käyttöön kun haluat luoda käyttäjiä salasanan kanssa.

```
$UserData | New-ADUser -AccountPassword $Password -Enabled 1
```

### Luodaan ryhmä joka lisää myös rooleja siihen.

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