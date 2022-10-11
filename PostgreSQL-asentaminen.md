# Tietokantapalvelimen asentaminen
Postgresql-palvelimen asennusohjelma on ladattavissa osoitteesta: [https://www.enterprisedb.com/downloads/postgres-postgresql-downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads). Sovellus on suunniteltu käyttämään versiota 14.5.

## Asetukset

| Asetus | Arvo
|---|---|
Asennushakemisto | `C:\Program Files\PostgreSQL\14`
Asennettavat osat | PostgreSQL Server, pgAdmin4, Stack Builder ja Command Line Tools
Datahakemisto | `C:\Program Files\PostgreSQL\14\data`
Pääkäyttäjä | Tunnus `postgres`, salasana `Q2werty`
TCP-portti | 5433 (5432, jos ensimmäinen PostgreSQL-palvelin koneessa)
Lokalisointi | Finnish, Finland

Asetusten yhteenveto
```
Installation Directory: C:\Program Files\PostgreSQL\14
Server Installation Directory: C:\Program Files\PostgreSQL\14
Data Directory: C:\Program Files\PostgreSQL\14\data
Database Port: 5433
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-14
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\14
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\14\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\14
Installation Log: C:\Users\MikaV\AppData\Local\Temp\install-postgresql.log
```
## Stack Builder asetukset
Stack Builderin avulla asennetaan seuraavat komponentit
* EDB Language Pack v. 2.0
* Npsql v. 3.2.6
* pgBouncer v. 1.16
* pgJDBC v.42.2.18
* psqlODBC v. 13 (64 bit)
* PostGIS v. 3.2.3

### PGAgent
PGAgent-palvelulle luotiin käyttäjätunnus `postgres14` ja sille määriteltiin salasanaksi `Q2werty`. Oletuksena tunnus on postgres