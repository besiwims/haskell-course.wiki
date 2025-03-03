Here is the translated outline in French:  

---

### **Qu'est-ce que Haskell ?**  
- **Langages de programmation fonctionnelle**  
- **Composition de fonctions**  
- **Effets explicites (Pureté)**  
- **Syntaxe de base**  
  - Indentation et commentaires  
  - Définition et utilisation des fonctions  
- **Système de types de Haskell**  
- **Évaluation paresseuse (Laziness)**  
- **Outils : GHC (GHCi), Cabal, Stack**  

### **Comment utiliser JupyterLab**  
- Chaque leçon est un notebook Jupyter.  
- Chaque notebook Jupyter est une série de cellules.  
- Pour exécuter une cellule, cliquez sur ⇧⏎ (Shift + Enter).  
- Vous pouvez expérimenter avec le code à l'intérieur des cellules.  
- Une fois que vous fermez l'onglet, toutes les modifications seront perdues.  

---

## **Qu'est-ce que Haskell ?**  
Nous allons examiner chaque propriété de Haskell individuellement et répondre à cette question à la fin du cours.  

### **Langages de programmation fonctionnelle**  
Haskell est un langage de programmation fonctionnelle.  

Dans les langages impératifs, les définitions de fonctions sont une séquence d'instructions impératives.  

Dans les langages fonctionnels, les définitions de fonctions sont des arbres d'expressions qui mappent des valeurs à d'autres valeurs.  

Les programmes sont construits en appliquant et en composant des fonctions.  

### **Composition de fonctions**  
La composition de fonctions consiste à enchaîner le résultat d'une fonction en entrée d'une autre, créant ainsi une nouvelle fonction.  

Comme en mathématiques, le résultat de chaque fonction est passé comme argument à la suivante, et le résultat final est celui de la composition complète.  

Exemple :  
Si nous avons deux fonctions `f` et `g` :  
- Composer `f` et `g` signifie d'abord calculer `f(x)` pour obtenir `y`, puis utiliser `y` comme argument pour `g(y)`, ce qui donne le résultat final.  

Création d'une fonction allant de `x` à `z` en utilisant la composition de `f` et `g` :  
```haskell
h = g . f
```
Cela permet de construire des fonctions complexes à partir de fonctions simples.  

Par exemple :  
- Une fonction qui prend une feuille de calcul et retourne la liste des joueurs qu'elle contient.  
- Une fonction qui trie une liste de joueurs par score.  
- Une fonction qui extrait les 3 meilleurs joueurs d'une liste.  
On peut composer ces trois fonctions pour obtenir une seule fonction qui extrait les 3 meilleurs joueurs d’une feuille de calcul.  

---

### **Effets explicites (pureté fonctionnelle)**  
Les langages purement fonctionnels traitent tous les calculs comme l'évaluation de fonctions mathématiques.  

En mathématiques, une expression `y = f(x)` signifie que `y` dépend uniquement de `x`.  

Dans un langage purement fonctionnel, une fonction retourne toujours le même résultat pour un même argument, sans effets de bord.  

#### **Avantages de la pureté :**  
- Facilite la preuve de correction du code.  
- Évite les erreurs dues aux effets de bord imprévisibles.  
- Facilite l'exécution parallèle et concurrente.  

Haskell est un langage purement fonctionnel, mais il permet les effets de bord (communication réseau, entrées/sorties, etc.) en les marquant explicitement dans le système de types.  

---

### **Syntaxe de base**  

#### **Commentaires**  
```haskell
-- Commentaire sur une seule ligne

{- 
   Commentaire
   multi-lignes
-}
```

#### **Indentation**  
Haskell est sensible à l'indentation. Les blocs de code doivent être correctement alignés.  

#### **Définition de fonctions**  
```haskell
greaterThan18 x = x > 18
```
- `greaterThan18` est le nom de la fonction.  
- `x` est un paramètre.  
- `=` assigne l'expression `x > 18` à la fonction.  

#### **Utilisation des fonctions**  
```haskell
greaterThan18 30  -- Retourne True
```

#### **Autres exemples**  
```haskell
-- Fonction qui additionne 6 nombres
add6numbers u v w x y z = u + v + w + x + y + z

-- Calcul du volume d'un cylindre
volumeOfACylinder r h = pi * r^2 * h

-- Conversion Fahrenheit → Celsius
fToC x = (x - 32) * 5 / 9
```

#### **Principaux points à retenir :**  
- Les paramètres sont séparés par des espaces.  
- Tout ce qui suit `=` est le corps de la fonction.  
- Les noms de fonctions commencent par une lettre minuscule.  
- Les parenthèses sont utilisées pour définir la priorité des opérations.  

---

### **Le système de types de Haskell**  
Haskell est un langage **statiquement typé**, ce qui signifie que chaque expression a un type défini.  

#### **Types et vérification de type**  
- Une valeur numérique peut être `32`, `9999695939294`, `0.5`, etc.  
- Une valeur mal formée comme `6A3` est rejetée par le compilateur.  

#### **Langages dynamiquement vs statiquement typés**  
- **Dynamique** (JavaScript, Python, PHP) : types vérifiés à l'exécution.  
- **Statique** (Java, C, Haskell) : types vérifiés à la compilation, évitant certains bugs.  

#### **Inférence de types en Haskell**  
Haskell devine automatiquement les types (`type inference`).  
Exemple :  
```haskell
3 + 4  -- Déduit comme un nombre
```
Il est recommandé d'écrire les signatures de type des fonctions pour améliorer la lisibilité.  

---

### **L'évaluation paresseuse (Laziness)**  
Haskell **n'évalue pas** une expression tant que son résultat n'est pas nécessaire.  

#### **Exemples de paresse**  

- **Listes infinies**  
```haskell
giveMe x = take x [1..]
giveMe 7
```

- **Éviter les calculs inutiles**  
```haskell
cheapComputation = 7 
expensiveComputation = sum [1..10000000]  
if cheapComputation > 5 || expensiveComputation > 5 then "Fini" else "Jamais affiché"
```
Si `cheapComputation` est supérieur à `5`, `expensiveComputation` ne sera jamais évalué.  

---

### **Conclusion : Qu'est-ce que Haskell ?**  
Haskell est un langage de programmation :  
- **statiquement typé**,  
- **paresseux**,  
- **fonctionnel**,  
- avec **effets explicites**,  
- et une syntaxe claire et concise.  

Exemple de fonction Haskell :  
```haskell
volumeOfACylinder r h = pi * r^2 * h
```
Nous verrons plus tard d'autres concepts comme les **types algébriques, classes de types, polymorphisme**...  

---

### **Outils**  

#### **GHC et GHCi**  
GHC (Glasgow Haskell Compiler) est un compilateur et un interpréteur interactif pour Haskell.  

- Compiler et exécuter des programmes  
- Utiliser `GHCi` pour tester du code interactivement  

Commande pour lancer GHCi :  
```sh
ghci
```
Charger un fichier dans GHCi :  
```sh
:l chemin/relatif.hs
```
Quitter GHCi :  
```sh
:q
```

#### **Cabal et Stack**  
Cabal et Stack sont des gestionnaires de bibliothèques et de projets Haskell.  
Nous utiliserons **Cabal** dans ce cours.  

Pour installer Haskell, consultez [[www.haskell.org/ghcup/](https://www.haskell.org/ghcup/)](https://www.haskell.org/ghcup/).  

---

Cela vous semble-t-il clair ? 😊