# Exercices — Formats GLAM, namespaces et schémas XML

## 1. Reconnaître les formats XML du monde GLAM

Vous trouverez trois documents XML, nommés document-A.xml à document-C.xml.

Pour les 3 documents, répondez aux questions suivantes

- De quel type de document s'agit-il ? Que représente-t-il ? Quel règles (schéma) XML suit-il ?
- Quel serait un titre représentatif de cette notice ?
- Quelle institution possède ce document ?
- En quelle année ce document a-t-il été publié ?


## 2. Ajouter un champ marc à notice marc xml

Vous souhaitez compléter une notice bibliographique en y ajoutant les informations de publication suivantes, exprimées au format MARC 21 :

```
264 #1 $a Bussigny $b Bibliothèque numérique romande $c 2025
```
En vous basant sur la structure des champs déjà présents dans le fichier `eclair-voile.xml`, ajoutez ces informations dans leur représentation MARCXML.

Veillez à respecter :
- la structure des éléments et des attributs MARCXML
- les valeurs des deux indicateurs (# représente un espace)
- les codes des sous-champs
- la bonne formation du document XML.

Enregistrez le fichier modifié et vérifiez sa validité à l'aide du schéma MARCXML.

Source du document : https://permalink.snl.ch/bib/sz991019572669803976

### 3. Espaces de noms

TBD

Combien d'espaces de noms dans une notice ?

Quels sont-ils ?



### 4. Valide ou non valide ?

TBD

Prendre des fichiers et les rendre valides (premis, tei, xml). Y compris indentation cf. renouvaud.