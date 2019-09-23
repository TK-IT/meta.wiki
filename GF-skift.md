Når der efter TÅGEKAMMERETs generalforsamling er valgt en ny bestyrelse og et nyt festudvalg, skal hjemmesiden og den udgående SMTP-server opdateres.

# GF skift på hjemmeside

1. Find BEST-medlemmer i [IDM admin](https://www.taagekammeret.dk/admin/idm/profile/) og tilføj BEST-titler til dem

1. Skift gfyear i [constance config](https://www.taagekammeret.dk/admin/constance/config/) (i Django admin)

   * NB. Dette ændrer automatisk GF-året på [hjemmesiden](https://www.taagekammeret.dk/bestfu/), i INKA-programmet, og i mailsystemet så BEST@-emailadressen nu går til den nye BEST

1. Opret Django-brugerobjekter til BEST.

   * Hver bruger skal være **aktiv** (is_active=True) og have **admin-status** (is_staff=True) og ikke være superbruger (is_superuser=False)

   * Hver bruger skal være i grupperne `IDM editor`, `Indholdseditor`, `Print`, `Send emails`, og INKA skal desuden være i gruppen `INKA`

   * Hvis du har adgang til `manage.py shell`, kan du køre koden nedenfor efter du har genereret personlige kodeord med `pwgen` eller lignende, og så behøver du kun manuelt tilføje INKA til gruppen INKA.

1. Send email til BEST med deres Django-kodeord og skriv at de skal skifte kodeord ved at gå ind på https://www.taagekammeret.dk/admin/password_change/

1. Ret underforenings-grupper i BESTs IDM-profiler
   * CERM+VC i CERMLAUGET, FORM i FORMJUNTAEN, INKA+KASS i KET, NF i NAESTFORMATIONEN, PR+SEKR i SPIRIL
   * Tidligere (E)FUer i den nye BEST skal fjernes fra FUCK
   * Tidligere (E)FUer i den nye GBEST skal tilføjes til FUCK


1. Læg 1 til alle EFUIT-titlers `period` for at EFUIT ikke bliver til GEFUIT osv.

   * Hvis du har adgang til `manage.py shell` kan du bruge koden nedenfor.

1. [Opret FUer i IDM](https://www.taagekammeret.dk/admin/idm/profile/add/) inkl. emailadresser (evt. årskort@post.au.dk) og tilføj dem til Hængerlisten og FUCK (og for FUAN også FILF)

   * Hvis du har adgang til `manage.py shell` kan du bruge koden nedenfor. Så mangler du kun at tilføje dem til Hængerlisten, FUCK, og FILF.

1. [Tilføj BEST/FU til krydslisten](https://www.taagekammeret.dk/regnskab/profile/search/)

   * Hvis du har adgang til `manage.py shell` kan du bruge koden nedenfor.

På et tidspunkt skal GBESTs adgang fjernes ved at fjerne admin-status (is_staff=False) fra deres Django-brugerobjekter. Dette skal først gøres efter et par uger da f.eks. GSEKR muligvis stadig skal lægge billeder op fra de sidste arrangementer inden GF, og måske skal BEST have hjælp af GBEST til at opdatere ting på hjemmesiden.

/Rav

## Kode til oprettelse af BEST

```python
# Warning: Untested code!
from django.contrib.auth.models import User
from tkweb.apps.idm.models import Title, Profile

PERIOD = 2019
usernames = "dam fjer fudl fuli rushannes fufo fuks fues".split()
passwords = "generate using pwgen 8 8".split()
qs = Title.objects.filter(period=PERIOD, kind="BEST")
qs = qs.order_by("root").values_list("profile_id", "root")
profiles = [
    (Profile.objects.get(id=i), r)
    for i, r in qs
]
old_users = {"%s %s" % (o.first_name, o.last_name): o for o in User.objects.all()}
people = [l.split() for l in s.strip().splitlines()]
users = []
for username, (profile, root), pw in zip(usernames, profiles, passwords):
    old_profile = Title.objects.get(root=root, period=PERIOD - 1).profile
    first, last = profile.name.rsplit(None, 1)
    email = profile.email
    assert email
    user = User(
        first_name=first, last_name=last, username=username, email=email, is_staff=True
    )
    old_user = old_users[old_profile.name]
    user.set_password(pw)
    users.append((user, old_user.groups.all()))

for u, g in users:
    u.save()
    u.groups = g
```

## Kode til at opdatere EFU-titler

```python
from tkweb.apps.idm.models import Title
from django.db.models import F
Title.objects.filter(kind='EFU').update(period=F('period')+1)
```


## Kode til oprettelse af FU

```python
from tkweb.apps.idm.models import Profile, Title
# NB årskortnumre er tilfældigt valgt i dette eksempel
s = '''
FURE 201702907 Kathrine Thorsøe
FUAN 201702642 Christian Haag Frederiksen
FULA 201701243 Bjørg Glad
FULZ 201703418 Luna Lynge Malzard
FUOÜ 201701039 Rolf Jürgensen Aaskov
FUMI 201702909 Martin Mikkelsen
FUDL 201701546 Ida Rose Nielsen
FUFI 201707932 Signe Fischer Lambertsen
FUTR 201700585 Viktor Hjorth Miltersen
FUDO 201709404 Søren István Adorján Dyhr
'''
persons = [l.split(None, 2) for l in s.strip().splitlines()]
profiles = []
titles = []
year = 2017
for root, student_id, name in persons:
	profiles.append(Profile(name=name, email=student_id+'@post.au.dk'))
	titles.append(Title(profile=profiles[-1], root=root, period=year, kind='FU'))
for p in profiles:
	p.clean()
	p.save()
for t in titles:
	t.profile = t.profile
	t.clean()
	t.save()
```

## Kode til oprettelse af BEST/FU på krydslisten

```python
# Untested code ahead! /Rav
from django.contrib.auth.models import User
me = User.objects.get(username='your_username_here')
from constance import config
year = config.GFYEAR
from tkweb.apps.idm.models import Profile, Title
profiles = set(Profile.objects.filter(title__period=year, title__kind__in=(Title.BEST, Title.FU)).values_list('pk', flat=True))
existing = set(SheetStatus.objects.filter(profile_id__in=profiles, end_time=None).values_list('profile_id', flat=True))
now = timezone.now()
for pk in profiles - existing:
    SheetStatus.objects.create(profile_id=pk, start_time=now, created_by=me, created_time=now)
```

# Nye SMTP-brugere

1. Generér nye SMTP-kodeord med kommandoen `pwgen -sy 48 8`
1. Tilføj disse nye kodeord til `~docker/compose/config/postfix-accounts/postfix-accounts.txt` på prodekanus
1. Kør `~docker/compose/config/postfix-accounts.sh` for at opdatere `~docker/compose/config/postfix-accounts`
1. Opdatér `~docker/compose/config/sender_login_map`
1. Kør `docker-compose -f ~docker/compose/docker-compose.yml exec mail postmap /tmp/docker-mailserver/sender_login_map`
1. Genstart containeren med `sudo systemctl restart docker-compose`
