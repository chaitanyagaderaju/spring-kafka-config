# Config Repository (push this to its own Git repo)

This folder contains **only configuration** for the Spring Kafka Hackathon services.

## Two-repo setup

- **This folder** → push to a **separate Git repository** (e.g. `spring-kafka-config`).
- **Application repo** → order-service, inventory-service, fraud-service, config-server, event-contracts (no config files).

## Steps

1. Create a **new empty Git repository** (e.g. on GitHub/GitLab): `spring-kafka-config`.

2. From **this folder**, init Git, commit first (creates the branch), then push:
   ```bash
   cd config-repo-template
   git init
   git add application.yml order-service.yml inventory-service.yml fraud-service.yml README.md
   git commit -m "Initial config"
   git branch -M main
   git remote add origin https://github.com/YOUR_ORG/spring-kafka-config.git
   git push -u origin main
   ```
   (You must **commit before** `git branch -M main` or `git push`, otherwise no branch exists yet.)

3. In the **application repo**, run Config Server with that repo URL:
   ```bash
   export CONFIG_SERVER_GIT_URI=https://github.com/YOUR_ORG/spring-kafka-config
   java -jar config-server/target/config-server-0.0.1-SNAPSHOT.jar
   ```

4. Run order, inventory, and fraud services with Config Server URL:
   ```bash
   export CONFIG_SERVER_URL=http://localhost:8888
   java -jar order-service/target/order-service-0.0.1-SNAPSHOT.jar
   # same for inventory-service and fraud-service
   ```

Config Server will clone the config repo and serve these YAML files to the services. No config files live in the application repository.
