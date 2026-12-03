# Exos Java avancés

Exercices Java en console, sans dépendance externe. Chaque exemple possède son propre point d’entrée.

## Exemples

| Classe | Sujet |
| --- | --- |
| `Celebrities` | Recherche de célébrités à partir des relations entre invités et validation des données |
| `FoundException` | Interception d’une exception et exécution d’un bloc `finally` |
| `TestRunnable` | Exécution d’une tâche avec `Runnable` |
| `TestThread` | Démarrage de plusieurs threads |
| `ThreadTime` | Affichage d’une horloge en console depuis un thread |

## Exécution

Depuis la racine du dépôt, avec un JDK :

```bash
javac -encoding UTF-8 -d out src/fr/fms/ex/*.java
java -cp out fr.fms.ex.Celebrities
```

Remplacer `Celebrities` par la classe à lancer. Interrompre `ThreadTime` depuis le terminal pour arrêter l’affichage.
