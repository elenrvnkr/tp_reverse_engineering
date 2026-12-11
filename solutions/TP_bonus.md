# Correction du TP bonus

## Objectif

Ce TP est fourni sous la forme d’un exécutable Windows (`.exe`) strippé. La première difficulté consiste à retrouver le point d’entrée correspondant à la logique principale du programme puis à analyser les conditions qui permettent d’accéder aux différentes salles.

La structure d’un exécutable Windows est différente de celle d’un ELF Linux. Une façon facile de se repérer est de chercher les strings affichés lors de l'exécution du binaire afin de repérer quel code est utile à analyser.

## Salle 1 : Exécution avec les privilèges administrateur

La première salle demande que le programme soit lancé depuis un terminal administrateur.

### Explication

Pour analyser cette fonction, il faut identifier le rôle des différentes fonctions Windows utilisées. On retrouve notamment `_SID_IDENTIFIER_AUTHORITY`, `AllocateAndInitializeSid()`, `CheckTokenMembership()` et `FreeSid()`.

Tout d'abord, le programme initialise une structure `_SID_IDENTIFIER_AUTHORITY` avec la valeur `SECURITY_NT_AUTHORITY`, correspondant à `S-1-5` (https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/ns-ntifs-_sid_identifier_authority).

Il utilise ensuite `AllocateAndInitializeSid()` pour construire un SID à partir de cette autorité et de deux sous-autorités : 0x20 (32) et 0x220 (544) (https://learn.microsoft.com/fr-fr/windows/win32/api/securitybaseapi/nf-securitybaseapi-allocateandinitializesid). Le SID obtenu est `S-1-5-32-544`, qui correspond au groupe des administrateurs Windows (https://learn.microsoft.com/fr-fr/windows/win32/secauthz/well-known-sids).

Une fois ce SID construit, le programme appelle `CheckTokenMembership()` pour vérifier si ce groupe est activé dans le jeton de sécurité du processus (https://learn.microsoft.com/fr-fr/windows/win32/api/securitybaseapi/nf-securitybaseapi-checktokenmembership).

Si la vérification réussit et que le SID est activé, l'accès à la salle suivante est autorisé. Enfin, `FreeSid()` permet de libérer la mémoire allouée pour le SID.

## Salle 2 : Username et password

La deuxième salle demande deux entrées :

- le username doit commencer par la lettre `a`
- le password doit commencer par la lettre `r`

## Salle 3 : Bloc-notes

La troisième salle vérifie que le Bloc-notes Windows (`notepad.exe`) est lancé.

### Explication

Pour analyser cette fonction, il faut analyser les différentes fonctions utilisés : `CreateToolhelp32Snapshot()`, `Process32FirstW()`, `Process32NextW()` et `CloseHandle()`.

Tout d'abord, le programme appelle `CreateToolhelp32Snapshot()` avec le paramètre `TH32CS_SNAPPROCESS` afin de prendre un instantané de la liste des processus actuellement exécutés sur le système (https://learn.microsoft.com/fr-fr/windows/win32/api/tlhelp32/nf-tlhelp32-createtoolhelp32snapshot).

Il initialise ensuite une structure `PROCESSENTRY32W`, qui permet de récupérer les informations relatives à chaque processus. Les fonctions `Process32FirstW()` et `Process32NextW()` sont utilisées pour parcourir cette liste en récupérant les informations de chaque processus (https://learn.microsoft.com/en-us/windows/win32/api/tlhelp32/nf-tlhelp32-process32firstw et https://learn.microsoft.com/en-us/windows/win32/api/tlhelp32/nf-tlhelp32-process32next).

Pour chaque processus, le programme compare son nom d'exécutable avec les chaînes `Notepad.exe` et `notepad.exe` à l'aide de `wcscmp()`. Si l'une des comparaisons correspond, cela signifie que le processus recherché a été trouvé. Le programme arrête alors le parcours de la liste.

Enfin, `CloseHandle()` permet de fermer le handle de l'instantané. Si le Bloc-notes a été trouvé, l'accès à la salle est autorisé et dans le cas contraire, l'accès est refusé.

## Salle 4 : Mot de cinq lettres

La quatrième salle demande une chaîne de cinq lettres respectant plusieurs contraintes :

1. Le premier caractère doit être une majuscule.
2. Le deuxième caractère doit avoir une valeur ASCII strictement inférieure à celle du cinquième caractère.
3. Les troisième et quatrième caractères doivent être identiques.

Un exemple qui respecte ces contraintes est :

```text
Aabbz
```

- `A` est une majuscule ;
- le deuxième caractère `a` précède `z` dans l’ordre ASCII ;
- les troisième et quatrième caractères sont tous les deux `b` ;
- la chaîne contient cinq caractères.