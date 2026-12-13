# Storingsmelder

Met deze app kun je storingen melden en afsluiten. De app draait in twee pods en gebruikt PostgreSQL via de service `db`.

## Starten

Zorg dat je Kubernetes-cluster draait en dat `kubectl` naar dat cluster wijst. De app gebruikt het publieke image `ghcr.io/r1003817/storingsmelder:1.0` voor Linux (amd64).

~~~sh
git clone https://github.com/r1003817/cloud-computing.git
cd cloud-computing
kubectl create namespace proef
kubectl apply -f k8s/ -n proef
kubectl -n proef rollout status deployment/storingsmelder --timeout=5m
kubectl -n proef port-forward service/storingsmelder 8000:80
~~~

Laat de port-forward aanstaan en open [localhost:8000](http://localhost:8000). Maak een melding aan en sluit ze weer af. Op [/health](http://localhost:8000/health) zie je of de app verbinding heeft met PostgreSQL. Je verwacht `status: ok` en `opslag: PostgreSQL`.

Klaar met testen? Stop de port-forward met Ctrl+C. Met `kubectl delete namespace proef` ruim je de testomgeving op. De database gebruikt tijdelijke opslag. Als de databasepod wordt vervangen, ben je de meldingen kwijt.
