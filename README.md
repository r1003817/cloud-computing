# Storingsmelder R1003817

Met Storingsmelder kun je storingen melden, bekijken en afsluiten. Op Kubernetes draaien twee exemplaren van de applicatie met één gedeelde PostgreSQL-database.

## Benodigdheden

- Git en `kubectl`.
- Een draaiend Kubernetes-cluster met een Linux-node op amd64, bijvoorbeeld Docker Desktop met Kubernetes ingeschakeld.
- Toegang vanaf het cluster tot GitHub Container Registry en Docker Hub. De images zijn publiek beschikbaar.

## Uitrollen in een verse namespace

Controleer met `kubectl config current-context` of je het juiste cluster gebruikt. Voer daarna in een lege map uit:

```sh
git clone https://github.com/r1003817/cloud-computing.git
cd cloud-computing
kubectl create namespace proef
kubectl apply -f k8s/ -n proef
kubectl -n proef rollout status deployment/db --timeout=5m
kubectl -n proef rollout status deployment/storingsmelder --timeout=5m
kubectl -n proef get pods,services
```

Kubernetes haalt `ghcr.io/r1003817/storingsmelder:1.0` op. De applicatie bereikt PostgreSQL via de interne Service `db` op poort `5432`. De applicatiepods wachten bij het opstarten tot deze Service verbindingen aanneemt. De database-instellingen en het oefenwachtwoord staan in de manifests.

## Controleren

Start een port-forward naar de Service van de applicatie en laat dit commando draaien:

```sh
kubectl -n proef port-forward service/storingsmelder 8000:80
```

Open [Storingsmelder](http://localhost:8000) en maak een testmelding aan. De melding verschijnt in de lijst en onderaan de pagina staat `PostgreSQL` als opslag. Je kunt de melding ook afsluiten.

Op [`/health`](http://localhost:8000/health) verwacht je:

```json
{"opslag":"PostgreSQL","status":"ok"}
```

## Opruimen

Stop de port-forward met Ctrl+C. Verwijder daarna de testnamespace indien je ze niet meer nodig hebt:

```sh
kubectl delete namespace proef
```

PostgreSQL gebruikt een tijdelijk volume (`emptyDir`). De meldingen verdwijnen wanneer de databasepod wordt vervangen of de namespace wordt verwijderd.
