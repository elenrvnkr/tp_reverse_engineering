# Correction du TP 4

## Objectif

Ce TP reprend l’idée d’un mot de passe reconstruit à l’exécution mais la comparaison est effectuée directement avec `strcmp`. Le programme utilise également `ptrace` pour détecter la présence d’un débogueur.

Lorsque le programme détecte un débogueur, il prépare une fausse valeur pour le flag. L’appel à `strcmp` compare alors avec cette chaîne :

```text
\217i\224A\345\324Y|?\~\022\b;\210r\253\362\032\347\245\306\377x\020\315j\240
```

**Flag attendu :** `brav0_d3bug_n3_t_arr3te_pa5`

## Pourquoi pas `ltrace` ou `strings` ?

- `strings` ne révèle rien.
- `ltrace` permet de voir l’appel à `strcmp`, mais affiche la fausse valeur lorsque le programme détecte le débogueur. Par exemple :

```text
strcmp("meow", "\217i\224A\345\324Y|?\~\022\b;\210r\253\362\032\347\245\306\377x\020\315j\240")
```


## Méthode 1 : patching

Dans le désassemblage, on peut repérer le test du résultat de `ptrace` puis le saut conditionnel qui choisit entre la bonne valeur et la fausse valeur.

Une fois ce branchement identifié, on peut modifier le code pour suivre le chemin qui crée le vrai flag même pendant le débogage. Dans le binaire utilisé pour ce TP, le branchement concerné se trouve à l’adresse `0x00401204`. On modifie le `jnz` en `jmp` (ou `jz`).

Après cette modification, on peut relancer le programme modifié et observer la comparaison avec `ltrace` ou GDB.

## Méthode 2 : utiliser GDB

On peut aussi laisser le binaire inchangé et modifier le résultat de `ptrace` pendant l’exécution.

Lancer GDB :

```bash
gdb ./tp4
```

Demander à GDB de s’arrêter sur les appels système `ptrace` :

```gdb
(gdb) catch syscall ptrace
(gdb) run
```

GDB s'arrête à l’entrée de l’appel système puis à sa sortie. Il faut se placer à la sortie de l’appel avant de modifier le registre contenant sa valeur de retour et lui donner la valeur correspondant à un résultat indiquant l’absence de débogueur :

```gdb
(gdb) set $rax = 0
```

Placer ensuite un point d’arrêt sur l’appel à `strcmp`, à l’adresse observée dans Ghidra :

```gdb
(gdb) break *0x00401269
(gdb) continue
```

Saisir un mot de passe quelconque lorsque le programme le demande.

On peut examiner les chaînes passées à `strcmp` :

```gdb
(gdb) x/s $rdi
(gdb) x/s $rsi
```

On obtient alors :

```text
0x7fffffffd330: "test"
0x7fffffffd310: "brav0_d3bug_n3_t_arr3te_pa5"
```
