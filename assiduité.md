# Exercice Assiduité ALGO

**Nom :** Hugo LEMAIRE  
**Classe :** 1A2

---

# Liste des exercices sélectionnés :

1. Exercice 33 : Factorielle (Chap. 6 - Récursivité)
2. Exercice 34 : Fibonacci (Chap. 6 - Récursivité)
3. Exercice 36 : Somme récursive (Chap. 6 - Récursivité)
4. Exercice 41 : Répétition de chaîne (Chap. 7 - Tableaux avancés)
5. Exercice 42 : Conversion de base (Chap. 7 - Tableaux avancés)
6. Exercice 49 : Modélisation de vecteurs (Chap. 8 - Enregistrements)

---

## 1. Exercice 33 : Factorielle
*Calcul de n! de manière récursive.*

```algo
fonction factorielle (n : entier) : entier
    si n = 0 alors
        retourner 1
    fin si
    retourner n * factorielle (n - 1)
fin fonction
```

---

## 2. Exercice 34 : Fibonacci
*Calcul du terme n de la suite de Fibonacci.*

```algo
fonction fibonacci (n : entier) : entier
    si n <= 1 alors
        retourner n
    fin si
    retourner fibonacci(n - 1) + fibonacci(n - 2)
fin fonction
```

---

## 3. Exercice 36 : Somme des premiers entiers
*Calcul de la somme de 0 à n de manière récursive.*

```algo
fonction SommeRec (n : entier) : entier
    si n <= 0 alors
        retourner 0
    fin si
    retourner n + SommeRec (n - 1)
fin fonction
```

---

## 4. Exercice 41 : Répétition d'une chaîne
*Répéter une chaîne a, n fois. Voici une version récursive simple.*

```algo
fonction repeter (a : chaîne de caractères, n : entier) : chaîne de caractères
    si n <= 0 alors
        retourner ""
    fin si
    si n = 1 alors
        retourner a
    fin si
    retourner a . repeter(a, n - 1)
fin fonction
```

---

## 5. Exercice 42 : Affichage dans une base donnée
*Convertir un entier a dans une base b (ex: binaire, hexadécimal).*

```algo
fonction conversion (a : entier, b : entier) : chaîne de caractères
    si a = 0 alors
        retourner ""
    fin si
    retourner conversion(a div b, b) . ALPHABET[a mod b]
fin fonction
```

---

## 6. Exercice 49 : Modélisation de vecteurs
*Définition d'un enregistrement pour un vecteur 3D et fonctions associées.*

```algo
types :
    Vecteur3 = enregistrement :
        x : réel
        y : réel
        z : réel

fonction dot (v1 : Vecteur3, v2 : Vecteur3) : réel
    retourner v1.x * v2.x + v1.y * v2.y + v1.z * v2.z
fin fonction

fonction norm (v : Vecteur3) : réel
    retourner racine(dot(v, v))
fin fonction

fonction sub (v1 : Vecteur3, v2 : Vecteur3) : Vecteur3
    retourner Vecteur3(v1.x - v2.x, v1.y - v2.y, v1.z - v2.z)
fin fonction

fonction distance (v1 : Vecteur3, v2 : Vecteur3) : réel
    retourner norm(sub(v1, v2))
fin fonction
```

---


**Hugo LEMAIRE - 1A2**
