## Screens

```mermaid
graph TD;
Accueil(Accueil : inscription - sans Header)-->Une(A la une - avec Header); 
Une-->Direct(Direct - avec Header)
Une-->Paris(Mes paris - avec Header)
Une--clic sur encart-->Description(Description des paris - avec Header)
Description-->Panier(Panier - sans Header)
Une--clic sur cote-->Panier
Panier-->Une
```

## Header

```mermaid
graph TD;

Header-->Menu
Header-->Profil
Profil-->Param(Paramètres)
Param-->Justificatifs
Profil-->Crediter
Profil-->Retirer
Profil-->Paris2(Mes Paris)
Menu-->Une2(A la une)
```