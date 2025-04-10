# Windows

## Generel adgang til prodekanus via SSH

Installér PuTTY (den der hedder Windows Installer, 64-bit) fra
https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Kør PuTTYgen
1. Tryk Generate
2. Kopier indholdet af tekstfeltet "for pasting into OpenSSH authorized_keys" og send til prodekanus-admin (dette er "public key")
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

Derefter burde du kunne logge ind. Hvis det ikke virker, så kan det være nødvendigt at gå ind under
"Edit -> Settings -> Connection - SFTP -> Add keyfile..."
og vælge private key gemt via PuTTYgen

# Mac

1. Åben Terminal appen
2. Skriv `ssh-keygen -f ~/.ssh/id_rsa_BRUGERNAVN` (erstat BRUGERNAVN med dit prodekanus-brugernavn)
3. Send filen `~/.ssh/id_rsa_BRUGERNAVN.pub` til Prodekanus-admin.

Prodekanus-admin skal oprette en bruger
og tilføje public key til /home/BRUGERNAVN/.ssh/authorized_keys.
I kan ikke logge ind med FileZilla før Prodekanus-admin har
modtaget jeres nøgle og oprettet brugeren.

1. I FileZilla->Settings... vælg Connection->SFTP
2. Tryk "Add key file..."
3. Tryk Command-Shift-G og indtast stien "~/.ssh"
4. Vælg "id_rsa_BRUGERNAVN" filen og klik Open
5. Tryk OK for at lukke Settings vinduet
6. Gå ind i File->Site Manager... og tryk New Site
   * Host: prodekanus.studorg.au.dk
   * Protocol: SFTP
   * Logon type: Normal
   * User: Dit brugernavn til prodekanus som du har fået af prodekanus-admin
7. Tryk Connect, og nu burde du kunne se dine filer på prodekanus.

(Ovenstående er let redigeret fra https://wiki.filezilla-project.org/Howto)

# Linux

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