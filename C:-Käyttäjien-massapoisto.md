powershell```
#poistetaan AD:n käyttäjätilejä CSV-tiedoston perusteella

$Polku = Read-Host "Tiedosto, josta poistettavat henkilöt löytyvät on"

$Henkilölista = Import-Csv -Encoding Default -Path $Polku

foreach($Henkilö in $Henkilölista)
{
	$Identity = $Henkilö.SamAccountName
	Remove-ADUser -Identity  $Identity -Confirm:0
	Write-Warning "Poistettiin käyttäjä $Identity"
}
```

<img alt="image" src="https://github.com/user-attachments/assets/4fd1ec67-69e5-476d-bc25-27b356686040" />




