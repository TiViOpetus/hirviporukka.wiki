# Näkymät
Lihojen jakoon liittyvä laskenta on toteutettu näkymien avulla. Sovelluksessa on seuraavat näkymät:

1. jaetut_lihat näyttää ryhmittäin ryhmän saamien lihamäärien yhteissumman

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

![image](https://user-images.githubusercontent.com/24242044/195081651-6be1f093-7890-4753-b9c3-9e91175ffe3b.png)



2. jakoryhma_yhteenveto näyttää jakoryhmän tiedot:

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

![image](https://user-images.githubusercontent.com/24242044/195082854-1d8289c3-7107-41a3-888c-e4938429ef6f.png)



3. ryhmien_osuudet näyttää jako-osuudet ryhmittäin:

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

![image](https://user-images.githubusercontent.com/24242044/195086451-332202b1-5c8e-480b-87c0-ebb3460a2361.png)

* Näkymä, joka kertoo ryhmien saaman lihan keskiarvon (kg)

## Kaatoon liittyvät näkymät
* Kaadot eläimittäin kpl + kg (ruhopainot)
* Kaadot eläimittäin ja ryhmittäin kpl + kg
* Kaadot eläimittäin ja ampujittain kpl + kg

## Lupiin liittyvät näkymät
* Lupia käyttämättä eläimittäin, ikäryhmittäin ja sukupuolittain kpl
* Lupia käyttämättä eläimittäin, ikäryhmittäin ja sukupuolittain prosenttia 
* Lupia käyttämättä/käytetty kaikkista luvista prosentteina

## Mietittäviä asioita
Vierailevan metsästäjän tekemän kaadon merkitseminen: tehdääkö jäsentauluun Vierailija-jäsen, jolle kaato merkitään?