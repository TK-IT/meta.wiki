1. Find BEST-medlemmer i [IDM admin](https://www.taagekammeret.dk/admin/idm/profile/) og tilføj BEST-titler til dem

1. Skift gfår i [constance config](https://www.taagekammeret.dk/admin/constance/config/) (i Django admin)

1. Kør nedenstående kode i `manage.py shell` for at oprette Django-brugerobjekter (efter du har genereret personlige kodeord med `pwgen` eller lignende)

1. Tilføj gruppen "INKA" til Django-brugerobjektet for INKA
   (giver adgang til tket.dk/regnskab)

1. Tilføj underforenings-grupper til BESTs IDM-profiler (CERM+VC i CERMLAUGET, FORM i FORMJUNTAEN, INKA+KASS i KET, NF i NAESTFORMATIONEN, PR+SEKR i SPIRIL)

1. Opret FUer i IDM og tilføj dem til Hængerlisten og FUCK (og for FUAN også FILF)

På et tidspunkt skal GBESTs adgang fjernes ved at fjerne is_staff fra deres Django-brugerobjekter. Dette skal ikke gøres med det samme da f.eks. GSEKR muligvis stadig skal lægge billeder op fra de sidste arrangementer inden GF.

/Rav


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