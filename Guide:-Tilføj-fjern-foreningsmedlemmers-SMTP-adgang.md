# Tilføj foreningsmedlem

Vælg et brugernavn til medlemmet.

1. På prodekanus, kør `sudo -u docker -i`

1. `cd /home/docker/compose/config/postfix-accounts`

1. `./adduser.sh`

   `adduser.sh` vil bede dig om at skrive et brugernavn, og så genererer den et kodeord automatisk og gemmer det i `postfix-accounts.txt`.

1. `cd /home/docker/compose/config`

1. `./postfix-accounts.sh`

   Dette script hasher kodeordene i `postfix-accounts.txt` og gemmer resultatet i `postfix-accounts.cf`.

1. Genstart containeren

# Tilføj/fjern afsenderadresser

1. Rediger `config/sender_login_map` i [prodekanus-docker-compose](https://github.com/TK-IT/prodekanus-docker-compose)

1. På prodekanus, kør `sudo -u docker -i`

1. `cd /home/docker/compose/config ; git pull`

1. Kør `docker exec mail postmap /tmp/docker-mailserver/sender_login_map`

   Dette postfix-program oversætter `sender_login_map` til filen `sender_login_map.db`.

1. Genstart containeren