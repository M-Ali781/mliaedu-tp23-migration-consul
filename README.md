# TP 23 : Migration de Eureka vers Consul

Le client et la passerelle utilisent Consul pour la découverte des services. Le serveur Eureka est conservé sous le profil de comparaison `avant-migration`.

## Exécution

```powershell
docker compose up -d --build
docker compose ps
```

Consul est accessible sur http://localhost:8500, le client sur le port 8088 et la passerelle sur le port 8888. Le moteur Docker doit être démarré. Pour les tests unitaires, exécuter `mvn -B test` dans `client` et `gateway`.

## Captures des commandes

### 01 client maven

![Sortie de commande locale](screenshots/01-client-maven.png)

### 02 gateway maven

![Sortie de commande locale](screenshots/02-gateway-maven.png)

### 05 compose config

![Sortie de commande locale](screenshots/05-compose-config.png)

Les images sont des rendus de sorties de commandes exécutées sur cette machine. Les commandes Docker et Kubernetes nécessitent leurs moteurs respectifs.
