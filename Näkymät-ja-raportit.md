# Näkymät
Lihojen jakoon liittyvä laskenta on toteutettu näkymien avulla. Sovelluksessa on seuraavat näkymät:

1. jaetut_lihat näyttää ryhmittäin ryhmän saamien lihamäärien yhteissumman

```sql
-- View: public.jaetut_lihat

-- DROP VIEW public.jaetut_lihat;

CREATE OR REPLACE VIEW public.jaetut_lihat
 AS
 SELECT jakoryhma.ryhman_nimi,
    sum(jakotapahtuma.maara) AS "yhteensä"
   FROM jakoryhma
     LEFT JOIN jakotapahtuma ON jakotapahtuma.ryhma_id = jakoryhma.ryhma_id
  GROUP BY jakoryhma.ryhman_nimi
  ORDER BY jakoryhma.ryhman_nimi;

ALTER TABLE public.jaetut_lihat
    OWNER TO postgres;
```
2. jakoryhma_yhteenveto näyttää jakoryhmän tiedot:

```sql
-- View: public.jakoryhma_yhteenveto

-- DROP VIEW public.jakoryhma_yhteenveto;

CREATE OR REPLACE VIEW public.jakoryhma_yhteenveto
 AS
 SELECT jakoryhma.ryhman_nimi AS "ryhmä",
    count(jasenyys.jasen_id) AS "jäseniä",
    sum(jasenyys.osuus)::double precision / 100::real AS "yhteensä"
   FROM jakoryhma
     JOIN jasenyys ON jasenyys.ryhma_id = jakoryhma.ryhma_id
  GROUP BY jakoryhma.ryhman_nimi
  ORDER BY jakoryhma.ryhman_nimi;

ALTER TABLE public.jakoryhma_yhteenveto
    OWNER TO postgres;
```
3. ryhmien_osuudet näyttää jako-osuudet ryhmittäin:

```sql
-- View: public.ryhmien_osuudet

-- DROP VIEW public.ryhmien_osuudet;

CREATE OR REPLACE VIEW public.ryhmien_osuudet
 AS
 SELECT jasenyys.ryhma_id AS "ryhmä",
    sum(jasenyys.osuus) AS "yhteensä"
   FROM jasenyys
  GROUP BY jasenyys.ryhma_id
  ORDER BY jasenyys.ryhma_id;

ALTER TABLE public.ryhmien_osuudet
    OWNER TO postgres;
```