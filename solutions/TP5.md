# Correction du TP 5

## Objectif

Ce TP contient un piège : la fonction `main` semble très simple et une chaîne ressemblant à un flag est visible dans le binaire. Pourtant, cette valeur n’est pas le bon mot de passe.

Le vrai flag est reconstruit dans une fonction d’initialisation exécutée avant `main`. Cette fonction modifie la variable `flag` pendant le démarrage du programme. La reconstruction utilise la même obfuscation que dans le TP 2.

**Flag attendu :** `t0uj0urs_ch3ck_l_init`

## Analyse

- `strings` révèle une chaîne qui ressemble à un flag mais il s’agit d’une faux flag.
- `ltrace` ne permet pas de retrouver le flag.
- Dans Ghidra/IDA, il faut examiner les fonctions d’initialisation et ne pas se limiter à `main`. On doit repérer la fonction `init` qui reconstruit la valeur réellement utilisée.

Deux approches sont possibles :

1. Reproduire la transformation XOR dans un programme comme dans le TP 2.
2. Observer directement la variable `flag` avec GDB après l’exécution de la fonction d’initialisation.

## Résolution avec GDB

Lancer GDB :

```bash
gdb ./tp5
```

Rechercher les variables dont le nom correspond à `flag` :

```gdb
(gdb) info variables flag
```

Dans le binaire utilisé pour ce TP, on obtient :

```text
0x0000000000402010  flag_encode
0x0000000000404060  flag
```

Avant le lancement du programme, examiner la chaîne pointée par `flag` :

```gdb
(gdb) x/s 0x404060
```

La valeur affichée est le faux flag :

```text
0x404060 <flag>: "w0w_c_3st_vraim3nt_l3_flag_ca"
```

Placer ensuite un point d’arrêt sur `main` et lancer le programme :

```gdb
(gdb) break main
(gdb) run
```

Lorsque GDB s’arrête sur `main`, les fonctions d’initialisation exécutées avant `main` ont déjà été lancées. Examiner de nouveau la variable :

```gdb
(gdb) x/s 0x404060
```

Cette fois, on obtient le vrai flag :

```text
0x404060 <flag>: "t0uj0urs_ch3ck_l_init"
```

> Remarque : Si les adresses mémoires changent, il faut retrouver l’adresse de `flag` avec `info variables flag`.
