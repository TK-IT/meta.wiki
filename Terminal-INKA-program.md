Om det gamle INKA- (tidligere KASS-) program der holder styr på regningerne fra krydslisten. Det er erstattet af [det nye web baseret program](https://github.com/TK-IT/regnskab) i slutningen af 2016. Denne side er derfor kun af historisk interesse.

Rav skriver:
> Pt. logger INKA ind på en orc (Linux-server på matematik) med tkammer-login en gang om måneden og gør regningen op. Regnskabsprogrammet gør følgende:
> - Holder styr på folks øl/vand-forbrug og betalte regninger (som INKA taster ind)
> - Udskriver regningen (et genereret LaTeX-dokument som compiles og udskrives på A2-printeren) som INKA hænger op på TK
> - Sender emails ud til alle folk om deres regning
> - Matematiks Linux-servere er perfekte til formålet, da de kan sende emails fra AUs mailservere og udskrive direkte på A2.

> Admingruppen har d. 3. juni 2016 fået mail fra daleif om at orc-serverne bliver slukket i løbet af dette kalenderår og slettes senest til nytår. Derfor foreslår jeg at vi flytter det eksisterende regnskabsprogram til prodekanus. Det kræver imidlertid at prodekanus kan sende mail, så jeg har d. 4. juni kontaktet Michael Glad om at prodekanus skal have lov til at sende mails (dvs. lave forbindelser ud af huset til port 25/smtp).

Kundeservice skriver:
> Når INKA-programmet sender mails us, så encoder det ikke headerfelter korrekt, så når TO-feltet indeholder et navn med æ, ø, å eller lignende, så går der kuk i det. Det betyder, at visse spamfiltre, fx det udgående på pulerau, markerer mailen som spam.

> Med andre ord: Hvis dit navn indeholder ikke-ASCII-tegn og du har en kammer- eller tutor-mailadresse, så får du ikke mails om regning for tiden.