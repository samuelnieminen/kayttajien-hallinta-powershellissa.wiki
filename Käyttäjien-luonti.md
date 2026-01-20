powershell```

# Käyttäjien luonti:

#Skripti, jolla luodaan käyttäjätilit CSV-tiedostosta

$Password = ConvertTo-SecureString "Q2werty7" -AsPlainText -Force

$UserData = Import-Csv -Path "C:\Users\Administrator\Documents\NewUsers2.csv" `
-Delimiter ";" -Encoding Default

$UserData | Out-GridView

$UserData | New-ADUser -AccountPassword $Password -Enabled 1

```


<img alt="image" src="https://github.com/user-attachments/assets/ae8687cc-5935-4501-90e5-83cb941bd293" />
