# RRedisin käyttöönotto ja toiminnan varmistus

> ⚠️ Varmista aina ennen aloittamista työskenteletkö **staging- vai production-ympäristössä**.

## Kirjaudu OpenShiftiin

Kirjaudu OpenShiftiin oikean ympäristön tokenilla.

## Valitse projekti

```bash
oc project timed-parsons
```

---

## Ota Redis käyttöön

### Staging

```bash
oc apply -f manifest/staging/redis.yaml
```

### Production

```bash
oc apply -f manifest/production/redis.yaml
```

---

## Tarkista Redis deployment

### Staging

```bash
oc rollout status deployment/faded-parsons-redis-staging -n timed-parsons
```

### Production

```bash
oc rollout status deployment/faded-parsons-redis -n timed-parsons
```

---

## Tarkista Redis-podit

### Staging

```bash
oc get pods -l app=faded-parsons-redis-staging -n timed-parsons
```

### Production

```bash
oc get pods -l app=faded-parsons-redis -n timed-parsons
```

Podin tulee olla tilassa:

```text
Running
```

---

## Testaa Redis-yhteys

Vastauksen tulee olla:

```text
PONG
```

### Staging

```bash
oc exec deployment/faded-parsons-redis-staging -n timed-parsons -- redis-cli ping
```

### Production

```bash
oc exec deployment/faded-parsons-redis -n timed-parsons -- redis-cli ping
```

---

## Tarkista Redis Service

### Staging

```bash
oc get service faded-parsons-redis-staging -n timed-parsons
```

### Production

```bash
oc get service faded-parsons-redis -n timed-parsons
```

---

## Ota sovellus käyttöön

### Staging

```bash
oc apply -f manifest/staging/deployment.yaml
```

### Production

```bash
oc apply -f manifest/production/deployment.yaml
```

---

## Tarkista sovelluksen deployment

Aja sama rollout-tarkistus kuin Redisille käyttäen sovelluksen deployment-nimeä.

---

## Tarkista sovelluksen podit

Varmista, että uusi podi on käynnissä ilman virheitä.

---

## Tarkista lokit

### Staging

```bash
oc logs deployment/faded-parsons-staging -n timed-parsons --tail=100
```

### Production

```bash
oc logs deployment/faded-parsons-production -n timed-parsons --tail=100
```

Lokista ei saa löytyä esimerkiksi:

```text
ModuleNotFoundError: No module named 'redis'
```

---

## Testaa cache selaimella

1. Avaa sovellus.
2. Kirjaudu opettajana.
3. Avaa Task Setin tilastosivu.
4. Odota että tilastot latautuvat.
5. Päivitä sivu.

### Ensimmäinen lataus

```text
Cache Miss
Tilastot lasketaan
Tulos tallennetaan Redisiin
```

### Toinen lataus

```text
Cache Hit
Valmis tulos palautetaan Redisistä
```

---

## Tarkista Redis-avaimet

### Staging

```bash
oc exec deployment/faded-parsons-redis-staging -n timed-parsons -- redis-cli --scan --pattern 'stats:*'
```

### Production

```bash oc exec deployment/faded-par*ons-redis -n timed-parsons -- redis-cli --scan --pattern 'stats:*'
```

Odotettavia avaimia:

```text stats:task:1:set:1:v1 
stats:taskset:aggregate:1:v1
stats student:4:task:1:set:1:v1
```

---

## Varmista suorituskykyhyöty

### Tyhjennä Redis

Tyhjennä Redis ennen testit.

### Mittaus

1. Avaa tilastosivu ensimmäistä kertaa.
2. Mittaa vasteaika DevTools → Network.
3. Päivitä sama sivu.
4. Mittaa vasteaika uudelleen.

### Odotettu tulos
- Ensimmäinen pyyntö = Cache Miss, Toinen pyyntö = Cache Hit
- Toisen pyynnön tulee olla nopeampi

### Redis-komennot

Ensimmäisellä latauksella tulisi näkyä

```text
GET
SET
```

Toisella latauksella pääasiassa:

```text
GET
```

---

### Tällä hetkellä Redis-välimuistitettu

- Task Set Statistics / Overview
- Task Setin yksittäisen tehtävän oppilaskohtainen näkymä
- Global Statistics
---
