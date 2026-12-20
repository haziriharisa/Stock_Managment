# Stock_Managment

# StockFlow: sistem për menaxhimin e stokut

Projekt për lëndën *Sistemet e procesimit të të dhënave Dizajnuese*. Menaxhon produktet, stokun në disa depo, shitjet dhe porositë. Përpunon historikun e shitjeve me Apache Spark, ngjarjet e reja me Kafka dhe parashikon kërkesën për 28 ditë.

## Nisja

Duhet vetëm [Docker Desktop](https://www.docker.com/products/docker-desktop/) me së paku 6 GB memorie dhe Python 3 për skriptin e parë. Node.js nuk duhet instaluar.

```bash
python3 scripts/setup_env.py        # krijon .env me sekrete të rastësishme
docker compose up -d --build        # ndërton dhe nis gjithçka
docker compose logs -f worker       # prit "puna 2 përfundoi" (ETL dhe modeli), pastaj Ctrl+C
```

Hape <http://localhost:8080>. Dokumentacioni interaktiv i API-së: <http://localhost:8080/api/docs>.

| Përdoruesi | Roli | Çfarë bën |
|---|---|---|
| `admin` | Administrator | Gjithçka, përfshirë përdoruesit dhe auditimin |
| `menaxher` | Menaxher | Produktet, çmimet, porositë, analizat, importet, anulimi i shitjeve |
| `punonjes` | Punonjës | Regjistron shitje dhe sheh vetëm shitjet e veta; nuk sheh kostot |
| `depoist` | Depoist | Pranon mall, numëron, transferon, ndjek alarmet; nuk sheh kostot |

Fjalëkalimet janë në skedarin `.env`: `DEMO_PASSWORD_ADMIN`, `DEMO_PASSWORD_MENAXHER`, `DEMO_PASSWORD_PUNONJES`, `DEMO_PASSWORD_DEPOIST`. Për t'i ndryshuar, shkruaj vlerat e reja aty dhe ekzekuto:

```bash
docker compose run --rm seed python -m app.seed --reset-passwords
```

## Teknologjitë

| Pjesa | Teknologjia | Pse |
|---|---|---|
| API | Python 3.12, FastAPI 0.115, SQLAlchemy 2.0, Pydantic 2.11 | Validim nga tipet, dokumentacion OpenAPI automatik |
| Baza | PostgreSQL 16 | Transaksione, çelësa të huaj, bllokim rreshtash |
| Batch | Apache Spark 3.5 (PySpark, Python 3.11, Java 17) | ETL e shitjeve historike, FP-Growth |
| Stream | Apache Kafka 3.9 | Ngjarjet e shitjeve dhe stokut |
| ML | scikit-learn 1.6, pandas 2.2 | Parashikimi dhe grupimi |
| Cache | Redis 7.4 | Paneli, kufizimi i tentativave të kyçjes |
| Ndërfaqja | React 19, Vite 6, Recharts 2, nginx 1.27 | |
| Vendosja | Docker Compose, Kubernetes, GitHub Actions | |

Versionet e sakta: `backend/requirements.txt`, `worker/requirements.txt`, `frontend/package-lock.json`.

## Struktura

```
backend/app/routers/     shtresa HTTP: rrugët, validimi, të drejtat
backend/app/services/    logjika e biznesit dhe pyetjet analitike
backend/app/stream/      outbox → Kafka (relay) dhe Kafka → agregate (consumer)
backend/migrations/      skema e bazës (Alembic)
worker/worker/etl.py     ETL me Spark
worker/worker/ml.py      parashikimi dhe segmentimi
frontend/src/            React
k8s/                     manifestet Kubernetes
scripts/                 konfigurimi, testet, testi nga fundi në fund
docs/                    dokumentacioni teknik dhe prezantimi
```

## Testet

```bash
./scripts/test.sh                   # testet automatike, në bazë të veçantë të përkohshme
python3 scripts/e2e.py              # rrjedha e plotë mbi sistemin që po punon
docker compose run --rm migrate python -m app.benchmark     # matjet e performancës
```

`e2e.py` shton një rresht shitjeje testuese në bazën demo.

## Komanda të dobishme

```bash
docker compose ps                                  # gjendja
docker compose logs -f api relay consumer worker   # logjet
docker compose up -d --build api                   # pas një ndryshimi në backend (shto relay consumer nëse preken)
docker compose up -d --scale api=3                 # 3 replika të API-së
docker compose down                                # ndalo, ruaj të dhënat
docker compose down -v                             # FSHIN të gjitha të dhënat; nisja tjetër i krijon nga e para
```

**Para mbrojtjes:** historiku sintetik përfundon një ditë para mbushjes së bazës. Që grafikët dhe parashikimi të jenë deri te data e mbrojtjes, rikrijo bazën atë ditë me `docker compose down -v` dhe `docker compose up -d`.

## Dokumentacioni

- [Analiza dhe kërkesat](docs/01-kerkesat.md)
- [Arkitektura dhe modeli i të dhënave](docs/02-arkitektura.md)
- [Testimi, performanca dhe kufizimet](docs/03-testimi-performanca.md)
- [Përgatitja për mbrojtje](docs/04-mbrojtja.md)
- Prezantimi: `docs/prezantimi.pptx`

## Kubernetes

```bash
docker compose build
for c in backend worker frontend; do docker tag "stockflow-${c}" "stockflow-${c}:local"; done
cp .env k8s/secrets.env             # nuk ruhet në Git
kubectl apply -k k8s
kubectl -n stockflow port-forward service/frontend 8081:80
```

Me `kind`, imazhet ngarkohen më parë me `kind load docker-image stockflow-backend:local stockflow-worker:local stockflow-frontend:local`. Shkallëzimi automatik (HPA) kërkon `metrics-server`.
