# Correction du TP 2 

## Objectif

Ce TP reprend le principe du premier exercice, mais le mot de passe n’est plus stocké en clair. Il est obfusqué avec une opération XOR utilisant la constante `0x2A`. Le binaire est également strippé.

**Flag attendu :** `X0R_m_a_b13n_3u`

## Pourquoi pas `ltrace` ou `strings` ?

- `strings` ne retrouve pas le flag car les octets stockés sont obfusqués.
- `ltrace` n’est pas utile ici : le programme ne fait pas appel à `strcmp`. La comparaison est réalisée caractère par caractère.

## Analyse statique

Dans Ghidra ou IDA, on peut repérer la boucle qui traite les caractères saisis par l’utilisateur. Chaque caractère est XORé avec `0x2A` puis le résultat est comparé à une suite d’octets stockée.

On peut alors retrouver le mot de passe en appliquant à nouveau le XOR avec `0x2A` aux octets obfusqués. En effet, XOR est une opération réversible :

$$(x \oplus k) \oplus k = x$$

Deux approches sont possibles :

1. Écrire un petit programme qui récupère les octets stockés dans le binaire et leur applique XOR avec `0x2A`.  

```Python
key = 0x2a
enc = [0x72,0x1a,0x78,0x75,0x47,0x75,0x4b,0x75,0x48,0x1B,0x19,0x44,0x75,0x19,0x5f]
	
text = ""
for i in range(len(enc)):
	text += chr(enc[i] ^ key)

print(text)
```

2. Observer les comparaisons une par une dans GDB et reconstruire le mot de passe caractère par caractère. 

