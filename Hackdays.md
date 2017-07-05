# 2017-07-05

Til stede:

* FUHI Mathias Dannesbo
* Kundeservice Steffen Videbæk Fredsgaard
* Rav Mathias Rav
* Drewsen Asger Drewsen
* Pedalen Oskar Haarklou Veileborg

**Mail**: Den nuværende mailløsning på pulerau modtager mails fra internettet på SMTP-porten og videresender til internettet på SMTP-porten. Amavis kører anti-virus og anti-spam. TK og Tutorgruppen har hver sit specialiserede mailprogram (en SMTP-server der kører på hhv. port [9000](https://github.com/TK-IT/mail) og [9001](https://github.com/matfystutor/mail)), og andre domæner (alkymia.dk, nanorama.dk, etc.) er sat op med Postfix vmail + postfixadmin. Da pulerau i maj 2017 blev blokeret af Hotmail (fordi vi videresendte for meget spam), indførte vi [mailhole](https://github.com/TK-IT/mailhole) på prodekanus, som er en Django-app til at opbevare mails til Hotmail-brugere så admingruppen manuelt kan videresende ikke-spam-mails til brugerne gennem AU ITs outbound SMTP server.

Vi erstatter den nuværende mailløsning med AU ITs inbound SMTP med Exchange-spamfilter og en Docker-mailstack. Postfix vmail (for alle andre domæner end TK og tutor) bliver erstattet af ét specialiseret mailprogram (codename: `orgmail`) à la TKs og tutorernes som får et admin-interface à la postfixadmin hvor foreningerne kan opdatere maillister. For at være sikker på vi ikke videresender for meget spam, vil vi til at starte med køre *alle* mails gennem `mailhole`. Senere vil vi tilføje en switch så vi kan slå mailhole-ophold fra for enkelte domæner (så f.eks. matfystutor-mails ikke holdes tilbage under russtarten). Hvis det viser sig at AU ITs inbound SMTP's spamfilter er godt nok og vi ikke videresender meget spam, vil vi slå mailhole-ophold fra for alle indkomne mails.

**Rizzoma**: Vi er usikre på Rizzomas fremtid, da der ikke har været opdateringer i 2 år, og det lader ikke til at folkene bag tjener penge på sitet, så måske går det nedenom og hjem. Vi har besluttet at TK-IT kan gå væk fra Rizzoma til fordel for et [GitHub meta-repo](https://github.com/TK-IT/meta) samt GitHub issues på relevante GitHub-projekter.

Kundeservice:

* Rodet med Docker-mailstack
* TODO: Færdiggør Docker-mailstack med override af config-filer

FUHI:

* Rodet med at køre [tkweb](https://github.com/TK-IT/web) i Docker.
* TODO: Færdiggør Docker-tkweb.
* TODO: Flyt Rizzoma-ting til GitHub.

Rav:

* TODO: Mailhole mail-notifikationer til sysadmins når mails holdes tilbage for længe (eller der er mange i kø).
* TODO: Implementér orgmail.
* TODO: Integration test af tkweb+regnskab+uniprint.

Drewsen:

* Fjernet Django 1.11-stopper bugs så vi kan opgradere tkweb til Django 1.11: [tkweb pull #141](https://github.com/TK-IT/web/pull/141).

Pedalen:

* Implementeret hjælpetekst til flatpages: [tkweb pull #142](https://github.com/TK-IT/web/pull/142).

Kundeservice og Rav mødes 21. juli 2017 og kigger mere på mail.