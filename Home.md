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