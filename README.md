# DevSecOps avec Java – Pipeline CI/CD Sécurisé

Application **Java 21 / Spring Boot / Maven** réalisée dans le cadre de l'atelier pratique **DevSecOps** (Module : Sécurité des applications – ENSET Mohammedia).

## Architecture du pipeline GitHub Actions

Le dépôt intègre deux workflows dans `.github/workflows/` :
* **`devsecops.yml`** :
  * `ci-tests` : exécution des tests de sécurité automatisés (`mvn -B clean verify` avec JUnit 5 & MockMvc).
  * `security-scan` : analyse SCA (dépendances Maven) et Secret Scanning avec **Trivy** (`severity: HIGH,CRITICAL`, `exit-code: 1`).
* **`codeql.yml`** :
  * Analyse statique (**SAST**) du code Java avec **CodeQL** (`languages: java-kotlin`, `queries: security-extended`).

## Endpoints et politique de sécurité

| Endpoint | Anonyme | `ROLE_USER` | `ROLE_ADMIN` |
| :--- | :---: | :---: | :---: |
| `GET /api/public` | `200 OK` | `200 OK` | `200 OK` |
| `GET /api/admin/report` | `401 Unauthorized` | `403 Forbidden` | `200 OK` |

## Exécution locale

```bash
# Lancer l'application
mvn spring-boot:run

# Exécuter les tests de sécurité
mvn clean verify
```
