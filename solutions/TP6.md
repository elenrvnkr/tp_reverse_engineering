# Correction du TP 6

## Objectif

Le binaire fourni est compressé avec UPX. La consigne demande ensuite de retrouver le flag uniquement en modifiant le programme.

**Flag attendu :** `c3rtains_pack3rs_s0nt_faci13s_a_d3t3ct3r`

## 1. Identifier le packer

En utilisant strings :

```bash
strings ./tp6
```

On peut y trouver:

```text
$Info: This file is packed with the UPX executable packer [http://upx.sf.net] $
$Id: UPX 4.22 Copyright (C) 1996-2024 the UPX Team. All Rights Reserved. $
```

Cela indique que le programme a été packé avec UPX.

## 2. Décompresser le binaire

On peut utiliser UPX pour obtenir une version décompressée :

```bash
upx -d ./tp6 -o ./tp6unpacked
```

## 3. Repérer le branchement à modifier

Dans Ghidra ou IDA, on peut suivre le chemin d’exécution après la saisie du mot de passe.

On remarque que lorsque la vérification réussit, le programme appelle la fonction `afficher()`, qui affiche le flag.

La consigne demande de résoudre le TP par patching. Il suffit donc de modifier le branchement conditionnel qui dépend du résultat de `verifier(mdp)`, afin que l’exécution atteigne `afficher()` même lorsque le mot de passe est incorrect.

Dans le binaire utilisé pour ce TP, le branchement concerné se trouve à l’adresse `0x004012e2`. Inverser la condition ou neutraliser le saut peut permettre de forcer le chemin vers `afficher()`.

## 4. Exécuter le binaire modifié

Après avoir enregistré le binaire patché, on peut le lancer :

```bash
./tp6unpackedpatched
```

Par exemple, en saisissant `test`, on obtient :

```text
Mot de passe : test

Bravo ! Tu as réussi le sixième TP.
Le mot de passe était bien : c3rtains_pack3rs_s0nt_faci13s_a_d3t3ct3r
```
