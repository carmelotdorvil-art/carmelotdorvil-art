#  Travaux Dirigés Markdown

##  Nom : __Dorvil Carmelot__________________  
##  Date : _le 04/05/2026___________________  

---

#  1. Document avec titres, texte, listes, liens, image

## Introduction
Markdown est un langage simple qui permet de structurer du texte facilement.

---

## Liste non ordonnée
- Élément 1  
- Élément 2  
  - Sous-élément 2.1  
  - Sous-élément 2.2  

## Liste ordonnée
1. Premier élément  
2. Deuxième élément  

---

##  Lien
[Aller sur Google](https://www.google.com)

---

##  Badge (exemple)
![Badge](https://img.shields.io/badge/Markdown-Guide-blue)

---

##  Image
![Image exemple](https://via.placeholder.com/150)

---

#  2. Tableau + citation

##  Tableau
| Nom  | Âge | Filière |
|------|-----|--------|
| Jean | 22  | Réseau |
| Anna | 23  | Sécurité |

---

##  Citation
> "Markdown est un outil simple mais puissant pour la documentation."

---

#  3. Liste de tâches + code + HTML

##  Liste de tâches
- [ ] Installer VS Code  
- [x] Installer Markdown  
- [ ] Créer un fichier `.md`  

---

##  Bloc de code (Python)
```python
def bonjour():
    print("Bonjour le monde")
```

---

##  HTML dans Markdown
<div style="color: blue;">
Ce texte est écrit en HTML dans Markdown.
</div>

---

#  4. Table des matières + diagramme

##  Table des matières
[[TOC]]

---

##  Diagramme Mermaid
```mermaid
graph TD;
A[Début] --> B[Écrire Markdown];
B --> C[Ajouter contenu];
C --> D[Convertir fichier];
```

---

#  5. Conversion du document

##  Commandes

### HTML
```bash
pandoc fichier.md -o fichier.html
```

### Word
```bash
pandoc fichier.md -o fichier.docx
```

### PDF
```bash
pandoc fichier.md -o fichier.pdf
```

---

#  Conclusion
Dans ce travail, nous avons appris à utiliser Markdown pour créer un document structuré avec :
- du texte formaté  
- des tableaux  
- du code  
- des diagrammes  

Markdown est un outil simple, puissant et très utilisé en informatique.
