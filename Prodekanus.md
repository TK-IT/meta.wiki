prodekanus.studorg.au.dk er en virtuel server hostet af AU IT som studenterforeninger på Scitech, AU kan bruge til at køre hjemmesider, mail, og lignende.

**Historie:** Steffen Videbæk Fredsgaard skrev d. 25. april 2014 til Niels Damgaard (adm.chef på Scitech) for at få bevilget en virtuel server til studenterforeninger på Scitech. Niels sendte mailen videre til Michael Glad i AU IT som oprettede serveren d. 30. april 2014.

Serveren er en erstatning for serveren pulerau.scitechtinget.dk, etableret 18. juli 2012 ved HostEurope.de af Steffen, som stadig (pr. juli 2017) driver en del hjemmesider og mail for studenterforeningerne.

**AU IT-kontakt:** Hvis prodekanus går ned, kan Michael Glad i AU IT kontaktes for at få den genstartet.

## Brugerkonti

Medlemmer af UNIX-gruppen `sudo` har sudo-adgang. Medlemmer af gruppen `tkadm` har adgang til `sudo -u tkammer`.

* rav Mathias Rav (sudo)
* neic Mathias Dannesbo (sudo)
* svif Steffen Videbæk Fredsgaard (sudo)
* oehc Oliver Emil Harritslev Christensen (`sudo -u tkammer`)
* tkammer
* alkymia Philip Jakobsen
* mftutor
* orgmail
* housa Alexandra Hou
* fuve Thomas Skovlund Hansen

### pulerau

#### Foreninger

* mftutor Mat/Fys-Tutorgruppen (web+mail) [GH](https://github.com/matfystutor/web)
* scitech SciTechTinget (web)
* mfsr Mat/Fys StudenterRaad (ubrugt)
* tkammer TÅGEKAMMERET (mail) [GH](https://github.com/TK-IT/mail)
* kdruk KDRUK (web+mail)
* phaust PHAUST (web)
* alkymia @lkymia (mail)
* nanorama Nanorama (mail)
* nova NOVA (web; mail indtil sept 2015)
* ffb Fysisk Fredagsbar (mail, men ubrugt siden nov 2013)
* (intet login) Mads Føk (mail, men ubrugt siden aug 2015)

`(intet login)` = findes i Postfix-opsætning, men har ingen dedikeret UNIX-brugerkonto.

#### Sysadmins

* spet Steffen Videbæk (sudo)
* rav Mathias Rav (sudo)
* baeklund Jonas Bæklund (sudo)

#### Mat/Fys-Tutorgruppen (har adgang til `sudo -u mftutor -i`)

* nb Nick Bakkegaard (mftutor 2014)
* oellegaard Nikolai Øllegaard (mftutor 2015+2016; apacheadm)
* housa Alexandra Hou Olsen (mftutor 2016+2017; apacheadm)
* fuve Thomas Skovlund Hansen (mftutor 2017+2018; apacheadm)

`apacheadm` = har adgang til `sudo apache2ctl graceful` og `sudo less /var/log/apache2/error.log`

#### Andre

* martin Martin Sand (nova 2013; apacheadm)
* theis Kristoffer Theis Skalmstang (ffb)
* talouv Tobias Ansbak Louv (mftutor 2013)
* ctc Christian Kraglund Andersen (phaust)
* vinther Mathias Vinther (nova 2014)
* moss Jakob Roersted Mosumgaard (mftutor 2014)
* marcel Marcel Stenvang (nova 2014)
* henrik Henrik Jeppesen (nanorama 2014+2015)
* (intet personligt login) Jonatan Melkær Midtgaard (phaust 2015)
* schmidt Steffan Schmidt (nanorama 2016)
* (intet personligt login) Bo Tranberg (phaust 2017)

`(intet personligt login)` = har SSH-adgang til en forenings UNIX-brugerkonto.


## Hjemmesider

På prodekanus:

* TAAGEKAMMERET.dk + TÅGEKAMMERET.dk + tket.dk (neic+rav) [GH](https://github.com/TK-IT/web)
* enkasseienfestforening.dk (rav) [GH](https://github.com/TK-IT/kasse)
* mail.tket.dk (rav) [GH](https://github.com/TK-IT/mailhole)
* lokaleplan.tket.dk (rav) [GH](https://github.com/Mortal/lokaler)
* kdruk.dk (rav)
* j60.tket.dk (rav) [GH](https://github.com/TK-IT/j60adm)
* matfystutor.dk [GH](https://github.com/matfystutor/web)
* scitechtinget.dk

### pulerau

* phaust.dk
* nova-aarhus.dk
