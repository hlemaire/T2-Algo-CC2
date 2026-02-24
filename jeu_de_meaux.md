# Jeu De Meaux ALGO

**Nom :** Hugo LEMAIRE  
**Classe :** 1A2

---

## 1. Fonction récursive pour la distance de Levenshtein

*Cette fonction calcule le nombre de différences entre deux mots.*

```algo
Fonction Levenshtein(a, b) : Entier
    Si a est vide Alors
        Retourner Longueur(b)
    Fin Si

    Si b est vide Alors
        Retourner Longueur(a)
    Fin Si

    Si a[0] == b[0] Alors
        Retourner Levenshtein(a[1:], b[1:])
    Sinon
        suppression = Levenshtein(a[1:], b)
        insertion   = Levenshtein(a, b[1:])
        subst       = Levenshtein(a[1:], b[1:])
        
        Retourner 1 + Min(suppression, insertion, subst)
    Fin Si
Fin Fonction
```

---

## 2. Analyse par rapport au dictionnaire
*Cette fonction cherche la distance la plus petite et on compte combien de mots l'ont.*

```algo
Fonction AnalyserDictionnaire(mot, dictionnaire)
    dist_min = 1000  // J'initialise avec un grand nombre
    compteur = 0
    
    Pour chaque mot_dico dans dictionnaire Faire
        
        d = Levenshtein(mot, mot_dico)
        
        Si d < dist_min Alors
            // On a trouvé mieux, on reset le compteur
            dist_min = d
            compteur = 1
            
        Sinon Si d == dist_min Alors
            // C'est la même distance, on ajoute 1
            compteur = compteur + 1
        Fin Si
    Fin Pour
    Retourner (dist_min, compteur)
Fin Fonction
```

---

## 3. Calcul du score d'humour
*La formule mathématique pour noter le mot.*

```algo
Fonction CalculerHumour(prop, ref, dico) : Réel
    PHI = 1.618 
    dist_ref = Levenshtein(prop, ref)
    (min_dict, nb_proches) = AnalyserDictionnaire(prop, dico)
    
    t1 = (dist_ref - PHI) ^ 2
    t2 = min_dict ^ 2
    t3 = (1 - nb_proches) ^ 2
    
    deno = PHI * RacineCarree(t1 + t2 + t3)

    Si deno == 0 Alors
        Retourner 0
    Fin Si

    Resultat = 1 / deno
    Retourner Resultat
Fin Fonction
```

---

## 4. Construction des variantes (Recursif)
*La fonction utilise une liste globale pour pas m'embêter à la renvoyer à chaque fois.*

```algo
Variable Globale : ListeCandidats = []

Procedure GenererVariantes(mot, nb_modifs)
    Ajouter mot dans ListeCandidats
    Si nb_modifs == 0 Alors
        Retourner 
    Fin Si

    Pour i de 0 à Longueur(mot) - 1 Faire
        nouveau = mot sans le caractère i
        GenererVariantes(nouveau, nb_modifs - 1)
    Fin Pour
Fin Procedure
```

---

## 5. Trouver le mot le plus drôle pour "Trancho"

```algo
Fonction TrouverMeilleur(mot_ref, dico)
    ListeCandidats = [] 
    GenererVariantes(mot_ref, 2) 

    TopMot = ""
    TopScore = 0.0

    Pour chaque candidat dans ListeCandidats Faire
        
        score = CalculerHumour(candidat, mot_ref, dico)
        
        Si score > TopScore Alors
            TopScore = score
            TopMot = candidat
            
            Afficher "Nouveau leader trouvé : " + TopMot
        Fin Si
    Fin Pour
    Retourner TopMot
Fin Fonction
```
---

**Hugo LEMAIRE - 1A2**
