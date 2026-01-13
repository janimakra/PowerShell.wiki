## Haetaan käyttäjätiedot AD:sta


### Vaihtoehto 1
```
Get-ADUser -Filter * | Get-Member
```

### Vaihtoehto 2
```
Get-ADUser -Identity mikko.mallikas
```

### Tämä komento lisätään käyttöön kun haluat luoda käyttäjiä salasanan kanssa.

```
$UserData | New-ADUser -AccountPassword $Password -Enabled 1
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

## Skripti, jolla luodaan käyttäjätilit CSV-tiedostosta

```
$Password = ConvertTo-SecureString "Q2werty7" -AsPlainText -Force

$UserData = Import-Csv -Path "C:\Users\Administrator\Documents\NewUsers2.csv" `
-Delimiter ";" -Encoding Default

$UserData | Out-GridView
```