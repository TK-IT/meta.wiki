
prodekanus.studorg.au.dk er en virtuel server hostet af AU IT som studenterforeninger på Scitech, AU kan bruge til at køre hjemmesider, mail, og lignende.

**Historie:** Steffen Videbæk Fredsgaard skrev d. 25. april 2014 til Niels Damgaard (adm.chef på Scitech) for at få bevilget en virtuel server til studenterforeninger på Scitech. Niels sendte mailen videre til Michael Glad i AU IT som oprettede serveren d. 30. april 2014.

Serveren er en erstatning for serveren pulerau.scitechtinget.dk, etableret 18. juli 2012 ved HostEurope.de af Steffen, som indtil oktober 2017 drev en del hjemmesider og mail for studenterforeningerne.

**AU IT-kontakt:** Hvis prodekanus går ned, kan Michael Glad i AU IT kontaktes for at få den genstartet.

## Brugerkonti, emaildomæner, hjemmesider

Medlemmer af UNIX-gruppen `sudo` har sudo-adgang. Medlemmer af gruppen `tkadm` har adgang til `sudo -u tkammer`.

Hver forenings PHP-website kører under den pågældende forenings UNIX-bruger (siden 2018-07-08). Mat/Fys-Tutorgruppens og KDRUKs Django-hjemmesider kører også under de pågældende brugere. TKs Django-hjemmeside er nødt til at køre som `www-data`, da den bruger NumPy og derfor skal køre med `WSGIProcessGroup %{GLOBAL}`.

* Personer:
  * `~rav` Mathias Rav (sudo)
  * `~neic` Mathias Dannesbo (sudo)
  * `~svif` Steffen Videbæk Fredsgaard (sudo)
  * `~oehc` Oliver Emil Harritslev Christensen (`sudo -u tkammer`)
  * `~housa` Alexandra Hou (sudo)
  * `~fuve` Thomas Skovlund Hansen (sudo)
  * `~dorte` Dorte Thrige Plauborg
* Foreninger:
  * `~tkammer` TÅGEKAMMERET `*@taagekammeret.dk` https://TAAGEKAMMERET.dk https://TÅGEKAMMERET.dk https://tket.dk
  * `~alkymia` @lkymia (styret af Philip Jakobsen) `*@alkymia.dk` http://alkymia.dk
  * `~mftutor` Mat/Fys-Tutorgruppen `*@matfystutor.dk` https://matfystutor.dk
  * `~phaust` Ph.d.-foreningen på Scitech http://phaust.dk
  * `~nova` NOVA http://nova-aarhus.dk
  * `~madsfoek` Mads Føk `*@madsfoek.dk` http://madsfoek.dk
  * `~kdruk` KDRUK `*@kdruk.dk` https://kdruk.dk
  * Nanorama `*@nanorama.dk`
  * Datalogisk Studenterforening `*@dsau.dk`
  * `~euler` Eulers Venner http://www.euler.au.dk
  * `~moef` Foreningen for Matematik-Økonomer http://moef.au.dk
  * `~huejunta` Huejuntaen på Fysik http://huejunta.au.dk
* Projekter der ikke er knyttet nogen forening:
  * `~orgmail` http://orgmail.tket.dk
  * Scitechtinget `*@scitechtinget.dk`
  * En kasse i en festforening https://enkasseienfestforening.dk (ligger under `~rav`)
  * https://j60.tket.dk (ligger under `~rav/j60adm`)
  * https://mail.tket.dk (ligger under `~rav`)
