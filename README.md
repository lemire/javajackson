# Activité avec la librairie Jackson

Jackson est une bibliothèque Java populaire et puissante pour le traitement des données JSON et XML. Elle permet de convertir facilement des objets Java en formats de données structurés et vice versa, facilitant ainsi l'échange de données dans les applications modernes. Cette librairie est largement utilisée dans l'écosystème Java pour sa performance, sa flexibilité et son support étendu des annotations et configurations personnalisées.

Ce projet est une démonstration de l'utilisation de la bibliothèque Jackson pour sérialiser et désérialiser des objets Java en formats JSON et XML.


## Installation de Java et Maven

### Sous macOS

1. Installez [Homebrew](https://brew.sh/) si ce n'est pas déjà fait :
   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
2. Installez Java 21 ou mieux :
   ```sh
   brew install openjdk@21
   ```
   Ajoutez Java à votre PATH (si nécessaire) :
   ```sh
   echo 'export PATH="/opt/homebrew/opt/openjdk@21/bin:$PATH"' >> ~/.zshrc
   source ~/.zshrc
   ```
3. Installez Maven :
   ```sh
   brew install maven
   ```

### Sous Windows

1. Téléchargez Java 21 (ou mieux) depuis [Adoptium.net](https://adoptium.net/fr/temurin/releases/).
   - Choisissez l'installateur MSI pour Windows, puis suivez les instructions pour installer Java.
   - Lors de l'installation, cochez l'option pour ajouter Java au PATH si disponible.
2. Installez Maven :
   - Téléchargez la dernière version binaire de Maven depuis [https://maven.apache.org/download.cgi](https://maven.apache.org/download.cgi).
   - Décompressez l'archive ZIP dans un dossier (ex : `C:\maven`).
   - Ajoutez le chemin du dossier `bin` de Maven à la variable d'environnement `PATH` :
     1. Ouvrez le menu Démarrer, recherchez « variables d'environnement » et ouvrez « Modifier les variables d'environnement système ».
     2. Cliquez sur « Variables d'environnement… ».
     3. Dans la section « Variables système », sélectionnez la variable `Path` puis cliquez sur « Modifier… ».
     4. Cliquez sur « Nouveau » et ajoutez le chemin complet du dossier `bin` de Maven (ex : `C:\maven\bin`).
     5. Cliquez sur OK pour valider et fermez toutes les fenêtres.
3. Redémarrez le terminal pour que les variables d'environnement soient prises en compte.

### Vérification

Vérifiez l'installation avec :
```sh
java -version
mvn -version
```
Les deux commandes doivent afficher la version installée.

## Récupération du projet

Clonez le dépôt GitHub ou téléchargez le fichier ZIP :
- Clone : `git clone https://github.com/dlemire/javajackson.git`
- ZIP : [Télécharger le ZIP](https://github.com/dlemire/javajackson/archive/refs/heads/main.zip)

Placez les fichiers dans un dossier approprié sur votre machine.

## Prérequis

- Java 17 ou supérieur
- Maven 3.6 ou supérieur

## Installation et exécution


1. Compilez le projet :
   ```
   mvn compile
   ```

2. Exécutez l'application :
   ```
   mvn exec:java -Dexec.mainClass="fr.example.jackson.App"
   ```

## Comment ça marche

Le programme principal (`App.java`) crée une instance de la classe `Person` avec des valeurs d'exemple. Il utilise ensuite Jackson pour :

1. **Sérialiser en JSON** : Convertit l'objet en une chaîne JSON à l'aide d'`ObjectMapper.writeValueAsString()`.
2. **Désérialiser depuis JSON** : Reconstruit l'objet à partir de la chaîne JSON avec `ObjectMapper.readValue()`.
3. **Sérialiser en XML** : Convertit l'objet en une chaîne XML à l'aide d'`XmlMapper.writeValueAsString()`.
4. **Désérialiser depuis XML** : Reconstruit l'objet à partir de la chaîne XML avec `XmlMapper.readValue()`.

Les résultats sont affichés dans la console.

## Explication

Prenons-la peine d'examiner le code.

### La classe Person

La classe `Person` est un modèle simple représentant une personne avec deux attributs : `name` (nom) et `age` (âge).

```java
public class Person {
    private String name;
    private int age;

    // Constructeur par défaut requis pour la désérialisation
    public Person() {}

    // Constructeur avec paramètres
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // Getters et setters pour accéder aux attributs privés
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }

    // Méthode toString pour afficher l'objet de manière lisible
    @Override
    public String toString() {
        return "Person{name='" + name + "', age=" + age + "}";
    }
}
```

### La classe App

La classe `App` contient la méthode `main` qui démontre l'utilisation de Jackson.

#### Étape 1 : Création d'un objet Person

```java
Person person = new Person("Jean Dupont", 30);
```

Nous créons une instance de `Person` avec des valeurs d'exemple. Cet objet sera notre sujet de test pour la sérialisation et désérialisation.

#### Étape 2 : Sérialisation JSON

```java
ObjectMapper jsonMapper = new ObjectMapper();
String json = jsonMapper.writeValueAsString(person);
System.out.println("JSON: " + json);
```

- `ObjectMapper` est la classe principale de Jackson pour travailler avec JSON.
- `writeValueAsString()` est la méthode qui convertit un objet Java en une chaîne JSON.
- Le résultat affiché sera quelque chose comme : `{"name":"Jean Dupont","age":30}`

Cette étape transforme notre objet en un format texte standardisé.

#### Étape 3 : Désérialisation JSON

```java
Person fromJson = jsonMapper.readValue(json, Person.class);
System.out.println("Depuis JSON: " + fromJson);
```

- `readValue()` prend deux paramètres : la chaîne JSON et la classe du type à créer.
- Jackson utilise le constructeur par défaut, puis les setters pour reconstruire l'objet.
- Cela démontre que nous pouvons "aller-retour" : objet → JSON → objet.

#### Étape 4 : Sérialisation XML

```java
XmlMapper xmlMapper = new XmlMapper();
String xml = xmlMapper.writeValueAsString(person);
System.out.println("XML: " + xml);
```

- `XmlMapper` hérite d'`ObjectMapper` et ajoute le support du format XML.
- Le résultat sera : `<Person><name>Jean Dupont</name><age>30</age></Person>`
- Notez comment la structure de l'objet est représentée en XML.

#### Étape 5 : Désérialisation XML

```java
Person fromXml = xmlMapper.readValue(xml, Person.class);
System.out.println("Depuis XML: " + fromXml);
```

- Même principe que pour JSON, mais en partant d'une chaîne XML.
- Jackson analyse le XML et remplit l'objet en conséquence.

### Concepts clés appréhendés

- **Sérialisation** : Le processus de conversion d'un objet en mémoire en un format texte (JSON ou XML) pour le stockage ou la transmission.
- **Désérialisation** : L'opération inverse, recréant l'objet à partir du texte.
- **ObjectMapper** : L'outil central de Jackson pour la manipulation JSON.
- **XmlMapper** : Extension pour le support XML.
- **Constructeur par défaut** : Essentiel pour que Jackson puisse instancier des objets lors de la désérialisation.
- **Getters/Setters** : Fournissent l'accès aux propriétés privées de l'objet.

Cette démonstration montre les bases de Jackson. Dans des projets réels, vous pourriez utiliser des annotations comme `@JsonProperty` pour personnaliser les noms de champs, ou `@JsonIgnore` pour exclure certains champs de la sérialisation.

### Comment Jackson fonctionne en interne : la réflexion

Jackson utilise intensivement la **réflexion** (reflection) de Java pour analyser et manipuler les objets à runtime. La réflexion permet à un programme d'inspecter et de modifier la structure d'une classe (champs, méthodes, constructeurs) sans connaître ces détails à la compilation.

#### Pourquoi la réflexion est-elle nécessaire ?

- **Accès aux champs privés** : Les objets ont souvent des champs privés. Jackson utilise la réflexion pour accéder à ces champs via les getters/setters ou directement (si configuré ainsi).
- **Instanciation dynamique** : Lors de la désérialisation, Jackson doit créer des instances de classes sans connaître leur constructeur exact. Il utilise `Class.newInstance()` ou des constructeurs spécifiques via réflexion.
- **Inspection des types** : Jackson analyse les types des champs pour déterminer comment les sérialiser (par exemple, un `int` devient un nombre JSON, une `String` devient une chaîne).

#### Exemple concret dans notre code

Quand `jsonMapper.readValue(json, Person.class)` est appelé :

1. Jackson utilise la réflexion pour obtenir la `Class<Person>` à partir de `Person.class`.
2. Il inspecte la classe pour trouver un constructeur sans paramètres (notre `public Person() {}`).
3. Il appelle ce constructeur via réflexion pour créer une nouvelle instance.
4. Il analyse les champs (`name` et `age`) et leurs types.
5. Pour chaque champ dans le JSON, il utilise les setters correspondants (trouvés par réflexion) pour assigner les valeurs.

## Structure du projet

- `pom.xml` : Configuration Maven avec les dépendances Jackson
- `src/main/java/fr/example/jackson/Person.java` : Classe modèle simple
- `src/main/java/fr/example/jackson/App.java` : Classe principale avec la démonstration
- `README.md` : Ce fichier

## Dépendances

- `jackson-core` : Noyau de Jackson
- `jackson-databind` : Liaison de données pour JSON
- `jackson-dataformat-xml` : Support du format XML

Ces dépendances sont automatiquement téléchargées par Maven lors de la compilation.

## Exercices

Pour approfondir votre compréhension de Jackson, voici quelques exercices pratiques. Modifiez le code et recompilez/exécutez pour voir les résultats.

### Exercice 1 : Ajouter un champ à la classe Person

1. Ajoutez un champ `email` de type `String` à la classe `Person`.
2. Mettez à jour le constructeur, les getters/setters et la méthode `toString()`.
3. Modifiez la création de l'objet dans `App.java` pour inclure l'email.
4. Exécutez le programme et observez comment le JSON/XML inclut maintenant le champ `email`.

### Exercice 2 : Utiliser des annotations Jackson

1. Importez les annotations nécessaires : `import com.fasterxml.jackson.annotation.JsonProperty;`
2. Ajoutez `@JsonProperty("nom")` au getter de `name` pour changer le nom du champ en JSON.
3. Ajoutez `@JsonProperty("âge")` au getter de `age`.
4. Exécutez et voyez comment les noms de champs changent dans la sortie JSON.

### Exercice 3 : Gérer une liste d'objets

1. Créez une classe `Address` avec des champs comme `street`, `city`, `zipCode`.
2. Ajoutez un champ `List<Address> addresses` à `Person`.
3. Mettez à jour le code pour créer et sérialiser une personne avec plusieurs adresses.
4. Observez la structure imbriquée dans le JSON/XML.

### Exercice 4 : Désérialisation depuis un fichier

1. Créez un fichier `person.json` avec du contenu JSON valide pour une `Person`.
2. Modifiez `App.java` pour lire depuis ce fichier au lieu d'une chaîne :
   ```java
   Person fromFile = jsonMapper.readValue(new File("person.json"), Person.class);
   ```
3. Testez avec différents contenus JSON.

### Exercice 5 : Gestion des erreurs

1. Essayez de désérialiser un JSON invalide (par exemple, avec des types incorrects).
2. Capturez l'exception `JsonProcessingException` et affichez un message d'erreur.
3. Expérimentez avec des JSON manquants de champs requis.

Ces exercices vous aideront à maîtriser les concepts clés de Jackson. N'hésitez pas à consulter la documentation officielle de Jackson pour plus d'options avancées.
