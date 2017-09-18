1. Find BEST-medlemmer i [IDM admin](https://www.taagekammeret.dk/admin/idm/profile/) og tilføj BEST-titler til dem

1. Skift gfår i [constance config](https://www.taagekammeret.dk/admin/constance/config/) (i Django admin)

   * NB. Dette ændrer automatisk GF-året på [hjemmesiden](https://www.taagekammeret.dk/bestfu/), i INKA-programmet, og i mailsystemet så BEST@-emailadressen nu går til den nye BEST

1. Kør nedenstående kode i `manage.py shell` for at oprette Django-brugerobjekter (efter du har genereret personlige kodeord med `pwgen` eller lignende)

1. Tilføj gruppen "INKA" til Django-brugerobjektet for INKA
   (giver adgang til tket.dk/regnskab)

1. Tilføj underforenings-grupper til BESTs IDM-profiler (CERM+VC i CERMLAUGET, FORM i FORMJUNTAEN, INKA+KASS i KET, NF i NAESTFORMATIONEN, PR+SEKR i SPIRIL)

1. Opret FUer i IDM vha. nedenstående kode og tilføj dem til Hængerlisten og FUCK (og for FUAN også FILF)

1. Læg 1 til alle EFUIT-titlers `period` for at EFUIT ikke bliver til GEFUIT osv. med nedenstående kode

På et tidspunkt skal GBESTs adgang fjernes ved at fjerne is_staff fra deres Django-brugerobjekter. Dette skal ikke gøres med det samme da f.eks. GSEKR muligvis stadig skal lægge billeder op fra de sidste arrangementer inden GF.

/Rav

## Kode til oprettelse af BEST

```python
from django.contrib.auth.models import User
from tkweb.apps.idm.models import Title
prev_user = User.objects.get(username='fuak')
groups = prev_user.groups.all()
s = '''
FORM sofie      generate_using_pwgen
CERM faerge     generate_using_pwgen
NF   fuji       generate_using_pwgen
KASS graf       generate_using_pwgen
INKA kalus      generate_using_pwgen
SEKR rusper     generate_using_pwgen
PR   fusj       generate_using_pwgen
VC   markmusen  generate_using_pwgen
'''
people = [l.split() for l in s.strip().splitlines()]
users = []
for root, username, pw in people:
        title = Title.objects.get(root=root, period=2017)
        profile = title.profile
        first, last = profile.name.rsplit(None, 1)
        email = title.profile.email
        assert email
        user = User(first_name=first, last_name=last, username=username, email=email, is_staff=True)
        user.set_password(pw)
        users.append(user)

for u in users:
        u.save()
        u.groups = groups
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

## Kode til at opdatere EFU-titler

```python
from tkweb.apps.idm.models import Title
from django.db.models import F
Title.objects.filter(kind='EFU').update(period=F('period')+1)
```