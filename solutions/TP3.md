# Correction du TP 3

## Objectif

Dans ce TP, le flag est construit par le programme d’une manière moins facile. Le binaire n’est pas strippé.

**Flag attendu :** `d3Bug`

## Analyse

- `strings` ne permet pas de retrouver le flag.
- `ltrace` aussi.
- Une analyse statique dans Ghidra permet de comprendre comment le flag est construit. On pourrait écrire un programme qui reproduit cette construction mais la consigne demande une résolution dynamique.

## Résolution avec GDB

L’idée est de placer un point d’arrêt au niveau de la comparaison, puis d’observer le caractère calculé par le programme dans le registre `AL`.

Lancement de GDB :

```bash
gdb ./tp3
```

Démarrer le programme et afficher le désassemblage de `main` :

```gdb
(gdb) start
(gdb) disassemble main
```

Placer ensuite un point d’arrêt à l’adresse de l’instruction pertinente, relevée dans le désassemblage :

```gdb
(gdb) break *0x0000000000401221
```

Poursuivre l’exécution :

```gdb
(gdb) continue
```

À chaque arrêt, afficher le contenu de `AL` comme un caractère :

```gdb
(gdb) p/c $al
$4 = 100 'd'
```

Puis continuer et observer les caractères suivants :

```gdb
(gdb) continue
(gdb) p/c $al
$2 = 51 '3'
```

On répète l’opération pour les caractères suivants. Les valeurs observées permettent de reconstituer progressivement le flag : `d3Bug`.

> Remarque : l’adresse `0x401221` dépend du binaire fourni. 
