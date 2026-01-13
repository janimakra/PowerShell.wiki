## Haetaan käyttäjätiedot AD:sta


### Vaihtoehto 1
```
Get-ADUser -Filter * | Get-Member
```

### Vaihtoehto 2
```
Get-ADUser -Identity mikko.mallikas
```