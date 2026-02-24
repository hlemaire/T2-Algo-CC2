## A1
```algo
Fonction RenverserTableau(T : Tableau, N : Entier)
    Pour i allant de 0 à (N div 2) - 1 faire
        temp <- T[i]
        T[i] <- T[N - 1 - i]
        T[N - 1 - i] <- temp
    Fin Pour
    Retourner T
Fin Fonction
```
---
## A2
```algo
Fonction ProduitScalaire(V1 : Tableau, V2 : Tableau, N : Entier) : Réel
    somme <- 0
    Pour i allant de 0 à N - 1 faire
        somme <- somme + (V1[i] * V2[i])
    Fin Pour
    Retourner somme
Fin Fonction
```
---
## A3
```algo
Fonction DistanceTableaux(T1 : Tableau, T2 : Tableau, N : Entier) : Réel
    sommeCarres <- 0
    Pour i allant de 0 à N - 1 faire
        diff <- T1[i] - T2[i]
        sommeCarres <- sommeCarres + (diff * diff)
    Fin Pour
    Retourner RacineCarree(sommeCarres)
Fin Fonction
```
---
