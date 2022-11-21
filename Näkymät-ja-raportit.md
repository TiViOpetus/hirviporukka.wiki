# Näkymät
Lihojen jakoon liittyvä laskenta on toteutettu näkymien avulla. Sovelluksessa on seuraavat näkymät:

## 1. jaetut_lihat näyttää ryhmittäin ryhmän saamien lihamäärien yhteissumman


> :warning: SQL ei käsittele `null`-arvoa rivinä, jolloin keskiarvo lasketaan vain niistä ryhmistä, jotka ovat saaneet lihaa. Jos halutaan, että keskiarvo huomioi kaikki ryhmät, pitää tehdä 0 kg jako kaikille ryhmille vuoden alussa, jolloin `null`-arvoja ei esiinny missään vaiheessa. 

Jos `null`-arvoja käytetään tulosjoukko näyttää tältä:

![image](https://user-images.githubusercontent.com/24242044/195081651-6be1f093-7890-4753-b9c3-9e91175ffe3b.png)

Jos null-arvot on poistettu lisäämällä 0 kg -rivit kaikille ryhmille, tulosjoukko näyttää tältä:

![image](https://user-images.githubusercontent.com/24242044/195317597-2a25eb79-36b4-4920-9ce4-a7b0ea72b0ff.png)

```sql
-- View: public.jaetut_lihat

-- DROP VIEW public.jaetut_lihat;

CREATE OR REPLACE VIEW public.jaetut_lihat
 AS
 SELECT jakoryhma.ryhman_nimi,
    sum(jakotapahtuma.maara) AS kg
   FROM jakoryhma
     LEFT JOIN jakotapahtuma ON jakotapahtuma.ryhma_id = jakoryhma.ryhma_id
  GROUP BY jakoryhma.ryhman_nimi
  ORDER BY jakoryhma.ryhman_nimi;

ALTER TABLE public.jaetut_lihat
    OWNER TO postgres;
```
## 2. jakoryhma_yhteenveto näyttää jakoryhmän tiedot:


![image](https://user-images.githubusercontent.com/24242044/195082854-1d8289c3-7107-41a3-888c-e4938429ef6f.png)

```sql
-- View: public.jakoryhma_yhteenveto

-- DROP VIEW public.jakoryhma_yhteenveto;

CREATE OR REPLACE VIEW public.jakoryhma_yhteenveto
 AS
 SELECT jakoryhma.ryhman_nimi AS "ryhmä",
    count(jasenyys.jasen_id) AS "jäseniä",
    sum(jasenyys.osuus)::double precision / 100::real AS "osuuksia"
   FROM jakoryhma
     JOIN jasenyys ON jasenyys.ryhma_id = jakoryhma.ryhma_id
  GROUP BY jakoryhma.ryhman_nimi
  ORDER BY jakoryhma.ryhman_nimi;

ALTER TABLE public.jakoryhma_yhteenveto
    OWNER TO postgres;
```


## 3. ryhmien_osuudet näyttää jako-osuudet ryhmittäin:



![image](https://user-images.githubusercontent.com/24242044/195086451-332202b1-5c8e-480b-87c0-ebb3460a2361.png)

```sql
-- View: public.ryhmien_osuudet

-- DROP VIEW public.ryhmien_osuudet;

CREATE OR REPLACE VIEW public.ryhmien_osuudet
 AS
 SELECT jasenyys.ryhma_id AS "ryhmä",
    sum(jasenyys.osuus)/100::float AS "osuuksia"
   FROM jasenyys
  GROUP BY jasenyys.ryhma_id
  ORDER BY jasenyys.ryhma_id;

ALTER TABLE public.ryhmien_osuudet
    OWNER TO postgres;

```

## 4. Näkymä, joka kertoo ryhmien saaman lihan keskiarvon (kg)
Ryhmien keskimääräisen lihajaon suuruus saadaan seuraavasta näkymästä:


![image](https://user-images.githubusercontent.com/24242044/195318675-07965d49-32ed-43bb-b8c4-bbd2977724d3.png)


```sql
-- View: public.jako_ka

-- DROP VIEW public.jako_ka;

CREATE OR REPLACE VIEW public.jako_ka
 AS
 SELECT avg(jaetut_lihat.kg) AS liha_ka
   FROM jaetut_lihat;

ALTER TABLE public.jako_ka
    OWNER TO postgres;
```
> :warning: Jos jaetut lihat näkymässä on ryhmiä, joiden kg-kentässä on `null`-arvo, niitä ei huomioida keskiarvon laskennassa. Jos kg-sarakkeessa on arvona 0, ne huomioidaan keskiarvon laskennassa. Tästä syystä lopulliseen sovellukseen kannattaa lisätä kaikille ryhmille pohjaosa 0 kg.

## Kaatoon liittyvät näkymät
* Kaadot eläimittäin kpl + kg (ruhopainot)

![image](https://user-images.githubusercontent.com/24242044/195319424-83868f98-ffc1-4ba1-8d1d-205c0a9f1cb9.png)

```sql
-- View: public.kaatoyhteenveto

-- DROP VIEW public.kaatoyhteenveto;

CREATE OR REPLACE VIEW public.kaatoyhteenveto
 AS
 SELECT kaato.elaimen_nimi,
    kaato.sukupuoli,
    kaato.ikaluokka,
    count(kaato.elaimen_nimi) AS kpl,
    sum(kaato.ruhopaino) AS kg
   FROM kaato
  GROUP BY kaato.elaimen_nimi, kaato.sukupuoli, kaato.ikaluokka;

ALTER TABLE public.kaatoyhteenveto
    OWNER TO postgres;
```


* Kaadot eläimittäin ja ryhmittäin kpl + kg

![image](https://user-images.githubusercontent.com/24242044/195320808-f7f5e453-7488-4744-a043-1d9159d7a3e8.png)

```sql
-- View: public.kaadot_ryhmittain

-- DROP VIEW public.kaadot_ryhmittain;

CREATE OR REPLACE VIEW public.kaadot_ryhmittain
 AS
 SELECT jakoryhma.ryhman_nimi,
    kaato.elaimen_nimi,
    kaato.sukupuoli,
    kaato.ikaluokka,
    count(kaato.elaimen_nimi) AS kpl,
    sum(kaato.ruhopaino) AS kg
   FROM jakoryhma
     JOIN jasenyys ON jakoryhma.ryhma_id = jasenyys.ryhma_id
     JOIN kaato ON jasenyys.jasen_id = kaato.jasen_id
  GROUP BY jakoryhma.ryhman_nimi, kaato.elaimen_nimi, kaato.sukupuoli, kaato.ikaluokka;

ALTER TABLE public.kaadot_ryhmittain
    OWNER TO postgres;

```

* Kaadot eläimittäin ja ampujittain kpl + kg

![image](https://user-images.githubusercontent.com/24242044/195327609-f2595887-34a7-4b02-9bc2-236efde74de5.png)

```sql
-- View: public.kaadot_ampujittain

-- DROP VIEW public.kaadot_ampujittain;

CREATE OR REPLACE VIEW public.kaadot_ampujittain
 AS
 SELECT (jasen.etunimi::text || ' '::text) || jasen.sukunimi::text AS ampuja,
    kaato.elaimen_nimi AS "eläin",
    kaato.sukupuoli,
    kaato.ikaluokka,
    count(kaato.elaimen_nimi) AS kpl,
    sum(kaato.ruhopaino) AS kg
   FROM kaato
     JOIN jasen ON kaato.jasen_id = jasen.jasen_id
  GROUP BY ((jasen.etunimi::text || ' '::text) || jasen.sukunimi::text), kaato.elaimen_nimi, kaato.sukupuoli, kaato.ikaluokka
  ORDER BY ((jasen.etunimi::text || ' '::text) || jasen.sukunimi::text);

ALTER TABLE public.kaadot_ampujittain
    OWNER TO postgres;

```
> :bulb: GROUP BY ja ORDER BY -lauseissa voi käyttää myös aliasnimiä, esim. `GROUP BY ampuja` toimii yhtä hyvin. Tietotyyppimuunnoksia ei välttämättä tarvita, koska yhdistettävien kenttien tietotyypit ovat samat.

## Lupiin liittyvät näkymät
* Lupia käyttämättä eläimittäin, ikäryhmittäin ja sukupuolittain (kpl).
* Lupia käyttämättä eläimittäin, ikäryhmittäin ja sukupuolittain (prosenttia).
* Lupia käyttämättä/käytetty kaikista luvista (prosentteina).

## Mietittäviä asioita
Vierailevan metsästäjän tekemän kaadon merkitseminen: tehdääkö jäsentauluun Vierailija-jäsen, jolle kaato merkitään?