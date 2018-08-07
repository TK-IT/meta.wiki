# Windows

## Generel adgang til prodekanus via SSH

Installér PuTTY (den der hedder Windows Installer, 64-bit) fra
https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Kør PuTTYgen
1. Tryk Generate
2. Send public key til Prodekanus-admin, dvs. indholdet af tekstfeltet
   "for pasting into OpenSSH authorized_keys"
3. Gem private key et sikkert sted (denne er påkrævet for at tilgå prodekanus)

Prodekanus-admin skal oprette en bruger
og tilføje public key til /home/BRUGERNAVN/.ssh/authorized_keys.
I kan ikke logge ind med FileZilla før Prodekanus-admin har
modtaget jeres nøgle og oprettet brugeren.


## Adgang til hjemmesiden

Installér FileZilla.
https://filezilla-project.org/download.php?type=client

Installér [AU VPN](https://matfystutor.dk/wiki/VPN). Man skal enten være på eduroam på AU, eller på AUs VPN, for at tilgå prodekanus via SSH eller FileZilla.

I FileZilla:

* Site Manager (Ctrl-S)
* New Site
* Host: prodekanus.studorg.au.dk
* Protocol: SFTP
* Logon type: Interactive
* User: Dit brugernavn til prodekanus som du har fået af prodekanus-admin

Edit -> Settings -> Connection - SFTP -> Add keyfile...
- vælg private key gemt via PuTTYgen

# Mac/Linux

* Kør `ssh-keygen -f ~/.ssh/id_rsa_BRUGERNAVN` (erstat BRUGERNAVN med dit prodekanus-brugernavn) og send filen `~/.ssh/id_rsa_BRUGERNAVN.pub` til Prodekanus-admin.
* Opret filen `~/.ssh/config` med følgende:
```
Host prodekanus
HostName prodekanus.studorg.au.dk
User BRUGERNAVN
IdentityFile ~/.ssh/id_rsa_BRUGERNAVN
```

(erstat BRUGERNAVN med dit prodekanus-brugernavn) 

Prodekanus-admin skal oprette en bruger
og tilføje public key til /home/BRUGERNAVN/.ssh/authorized_keys.
Når Prodekanus-admin har modtaget jeres nøgle og oprettet brugeren, kan du logge ind med kommandoen `ssh prodekanus`.