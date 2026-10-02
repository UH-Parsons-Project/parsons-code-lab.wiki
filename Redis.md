# Redis-muutosten käyttöönotto ja validointi

> ⚠️ Varmista aina ennen aloittamista työskenteletkö **staging- vai production-ympäristössä**.

## 1. Kirjaudu OpenShiftiin

Kirjaudu OpenShiftiin oikean ympäristön tokenilla.

## 2. Valitse projekti

```bash
oc project timed-parsons
```

---

## 3. Ota Redis käyttöön

### Staging

```bash
oc apply -f manifest/staging/redis.yaml
```

### Production

```bash
oc apply -f manifest/production/redis.yaml
```

---

## 4. Tarkista Redis deployment

### Staging

```bash
oc rollout status deployment/faded-parsons-redis-staging -n timed-parsons
```

### Production

```bash
oc rollout status deployment/faded-parsons-redis -n timed-parsons
```

---

## 5. Tarkista Redis-podit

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

## 6. Testaa Redis-yhteys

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

## 7. Tarkista Redis Service

### Staging

```bash
oc get service faded-parsons-redis-staging -n timed-parsons
```

### Production

```bash
oc get service faded-parsons-redis -n timed-parsons
```

---

## 8. Ota sovellus käyttöön

### Staging

```bash
oc apply -f manifest/staging/deployment.yaml
```

### Production

```bash
oc apply -f manifest/production/deployment.yaml
```

---

## 9. Tarkista sovelluksen deployment

Aja sama rollout-tarkistus kuin Redisille käyttäen sovelluksen deployment-nimeä.

---

## 10. Tarkista sovelluksen podit

Varmista, että uusi podi on käynnissä ilman virheitä.

---

## 11. Tarkista lokit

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

## 12. Testaa cache selaimella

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

## 13. Tarkista Redis-avaimet

### Staging

```bash
oc exec deployment/faded-parsons-redis-staging -n timed-parsons -- redis-cli --scan --pattern 'stats:*'
```

### Production

```bash*oc exec deployment/faded-par*ons-redis -n timed-parsons -- redi*-cli --scan --pattern 'stats:*'
``*

Odotettavia avaimia:

```text*stats:task:1:set:1:v1*stats:taskset:aggregate:1:v1
stats*student:4:task:1:set:1:v1
```

*--

*# 14. Varmista suorituskyky*yöty

### Ty*jennä Redis

Tyhj*nnä Redis ennen testi*.

### Mittaus

1. Avaa tilastosiv* ensimmäistä kertaa.
2.*Mittaa vasteaika DevTools → Networ*.
3.*Päivitä sama sivu.
4.*Mittaa vaste*ika uudelleen.

### Odotettu tulos*
- Ensimmäinen pyyntö = Cache Miss*- Toinen pyyntö = Cache Hit
- To*sen py*nnön tulee olla nopeampi

### Redi*-komennot

Ensimmä*sellä latauksella tulisi näkyä*

```text
GET
SET
```

Toisella la*auksella pääasiassa:

```text
GET
*``

---

##*Tällä hetkellä Redis-välimuistitet*u

- Task Set Statistics / Overvie*
- Task*Set*n yksittäisen tehtävän oppilasko*tainen näkymä
- Global Statistics
*---

## Muista

⚠️*Kun Redis-koodiin tehdään muut*ksia:

- Redis pitää päivittää Ope*Shiftiin.
- Mu*t*kset pitää ottaa käyttöön sekä sta*ingissa että tuotannossa.
- Varmis*a aina huolellisesti missä ympäris*össä työskentelet ennen komentojen*suorittamista.
````*