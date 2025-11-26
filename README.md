# TP 15 : Supervision et Journalisation (Logging + Actuator + Prometheus + Grafana)

---

### Réalisé par

**Abla MARGHOUB**

### Encadré par

**Pr. Mohamed LACHGAR**

### Module

**Techniques de Programmation Avancée**

### Établissement

**École Normale Supérieure - Université Cadi Ayyad**

---


## 1. Objectif du TP

* Activer la journalisation (logging) des actions de l’application.
* Exposer des métriques personnalisées pour Prometheus.
* Configurer la collecte et la visualisation des métriques avec **Prometheus** et **Grafana**.
* Mettre en place des alertes pour détecter les anomalies.
* Conteneuriser l’ensemble avec **Docker Compose** pour simplifier le déploiement.

---

## 2. Architecture du TP

### 2.1 Stack technologique

| Composant        | Technologie / Outil     | Rôle                                                                |
| ---------------- | ----------------------- | ------------------------------------------------------------------- |
| Backend          | Spring Boot 3           | Application principale exposant des endpoints REST et des métriques |
| Logging          | SLF4J + Logback         | Journalisation des activités et des erreurs                         |
| Monitoring       | Prometheus              | Collecte des métriques exposées par Spring Boot                     |
| Visualisation    | Grafana                 | Dashboard pour visualiser métriques et alertes                      |
| Conteneurisation | Docker + Docker Compose | Déploiement et orchestration des services                           |

### 2.2 Structure du projet


## 3. Résultat attendu

Après avoir lancé la stack avec Docker Compose :

```bash
docker-compose up -d
```
<img width="896" height="224" alt="image" src="https://github.com/user-attachments/assets/ef753c98-9f4b-45cc-917c-57e334def454" />

* **Spring Boot** tourne sur : `http://localhost:8080`
* **Prometheus** est accessible sur : `http://localhost:9090`
* **Grafana** est accessible sur : `http://localhost:3000` (login : admin/admin)

**Prometheus** 
<img width="882" height="923" alt="promth" src="https://github.com/user-attachments/assets/d2160adc-0692-49b5-bbfb-235e1544f34e" />
<img width="927" height="400" alt="metrics" src="https://github.com/user-attachments/assets/f2408a3d-2243-41bb-8bba-8901a8a547c8" />
<img width="841" height="216" alt="info" src="https://github.com/user-attachments/assets/2dcd9373-5d95-46fe-a3bd-4680b05d7448" />
<img width="882" height="190" alt="health" src="https://github.com/user-attachments/assets/c19f9cf2-8040-4c4c-8e04-7c351320fced" />
<img width="1042" height="879" alt="image" src="https://github.com/user-attachments/assets/4ef2db70-bfaf-42cb-b778-b61a9f19d0ca" />
<img width="1025" height="887" alt="image" src="https://github.com/user-attachments/assets/24bc4fa3-49e6-4e87-9eb8-a4369fe8771c" />
<img width="1061" height="718" alt="image" src="https://github.com/user-attachments/assets/e6c279e8-c63c-4698-8846-3c1aef01d360" />

**Grafana**
<img width="1014" height="860" alt="image" src="https://github.com/user-attachments/assets/51db2319-8f43-449e-8c47-b0d125a17400" />
<img width="1020" height="871" alt="image" src="https://github.com/user-attachments/assets/735272c6-f9f6-48e1-bf02-d3a4458f5b6b" />
