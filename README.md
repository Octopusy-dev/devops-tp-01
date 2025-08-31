# TP - Mise en place de Pipelines CI/CD (GitHub Actions & GitLab CI)

## Objectifs
- Créer un pipeline de base avec :
  - un build Java,
  - un test unitaire,
  - la publication des artefacts.
  - Lancement sur clic / push 
- Ajouter la fonctionnalité multistage dans le pipeline (séparation claire des étapes : build, test, publication).

---

## 1. Mise en place de GitHub Actions (GitHub)

1. Créez un fichier dans votre repository à l'emplacement suivant :

```bash
.github/workflows/build.yml
````

2. Ajoutez les étapes suivantes dans ce fichier :

- **Build** du projet :
  ```bash
  mvn clean install
  # ou avec Gradle : ./gradlew build
  ```

- **Test** du projet :
  ```bash
  mvn test
  ```

- **Publication** de l'artefact `.jar` ou `.war` dans le répertoire des artefacts GitHub Actions.

3. Exemple de structure de pipeline :

```yaml
name: Java CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
    - name: Build with Maven
      run: mvn clean install
    - name: Run tests
      run: mvn test
    - name: Publish artifact
      uses: actions/upload-artifact@v3
      with:
        name: app
        path: target/*.jar
````

---

## 2. Mise en place de GitLab CI (GitLab)

1. Créez un fichier à la racine du projet :

   ```
   .gitlab-ci.yml
   ```

2. Ajoutez les étapes suivantes dans ce fichier :

   * **Build** du projet avec `mvn clean install`.
   * **Test** avec `mvn test`.
   * **Publication** de l'artefact `.jar` ou `.war`.

3. Exemple de pipeline :

   ```yaml
   stages:
     - build
     - test
     - publish

   build:
     stage: build
     script:
       - mvn clean install
     artifacts:
       paths:
         - target/*.jar

   test:
     stage: test
     script:
       - mvn test

   publish:
     stage: publish
     script:
       - echo "Artefact publié dans le dossier target"
     dependencies:
       - build
   ```

---

## 3. Ajout du Multistage dans les Pipelines

* Divisez bien chaque étape dans un stage distinct :

  * `build`
  * `test`
  * `publish`

### Pourquoi ?

Cela permet de rendre votre pipeline plus clair et plus efficace : chaque étape est indépendante, et les artefacts générés au `build` sont réutilisés pour le `publish`.

---

## Notes

* Le projet est déjà initialisé et disponible dans le repository Git (référence Jira associée).
* Vous pouvez utiliser Maven ou Gradle pour les builds.
* Pensez à bien tester vos pipelines sur des branches avant de les fusionner sur `main`.
* Ne pas oublier de tester que le package fonctionne c'est une API web
* Les pipeline proposer sont des idées mais sont a verifier avant d'extre executer ;) 

---

Bon courage pour le TP 🚀
