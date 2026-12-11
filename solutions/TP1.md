# Correction du TP 1

## Objectif

Le programme demande un mot de passe à l’utilisateur, puis le compare à une valeur stockée directement en clair dans le binaire.

```c
if (strcmp(mdp, "w0w_faci13_c3_tp") == 0) {
    printf("Bravo !\n");
} else {
    printf("Réessaye.\n");
}
```

**Flag attendu :** `w0w_faci13_c3_tp`

## Résolution

Ce premier TP sert à découvrir les outils. Le secret est présent tel quel dans l'exécutable.

### 1. Avec `strings`

La commande suivante affiche le mot de passe :

```bash
strings ./tp1
```

### 2. Avec un désassembleur

Dans Ghidra ou IDA, on peut examiner la fonction `main` et repérer l’appel à `strcmp`. L’un des arguments de cette fonction pointe vers la chaîne contenant le mot de passe.

### 3. Avec `ltrace`

On peut également utiliser :

```bash
ltrace ./tp1
```

On peut voir les deux chaînes passées à `strcmp`, par exemple :

```text
strcmp("test", "w0w_faci13_c3_tp")
```

La première chaîne correspond à la saisie de l’utilisateur et la seconde au mot de passe attendu.

### 4. Avec GDB

L’énoncé présente également une méthode pas à pas avec GDB pour observer l’exécution et retrouver la valeur utilisée lors de la comparaison.