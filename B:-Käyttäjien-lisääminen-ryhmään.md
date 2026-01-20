```powershell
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
