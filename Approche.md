[Sentiment-analysis](https://github.com/isabelleysseric/Sentiment-analysis) (GitHub)
&nbsp; • &nbsp;[Sentiment-analysis](https://github.com/isabelleysseric/Sentiment-analysis/wiki) (Wiki)
&nbsp; • &nbsp;[isabelleysseric.com](https://isabelleysseric.com) (Portfolio)
&nbsp; • &nbsp;[isabelle-eysseric](https://www.linkedin.com/in/isabelle-eysseric/) (Linkedin)
&nbsp; • &nbsp;[isabelleysseric](https://hub.docker.com/u/isabelleysseric) (Docker)
<br/>
<br/>


# TÂCHE 1 – ANALYSE SYNTAXIQUE : LA PORTÉE D’UNE NÉGATION

## LA PORTÉE D’UNE NÉGATION
( Voir fichier *negation_conversion.py* )

**Étape 1**: 
<p align='justify'>On trouve la portée en cherchant son mot de début et son mot de fin avec la méthode find_portee(doc).
On cherche d’abord les mots négatifs de la phrase puis on trouve leur mot têtes dans l’arbre de dépendance.
Pour chaque mot tête trouvés, on vérifie qu’il ne soit pas un mot négatif en vérifiant si son étiquette n’est pas ‘neg’ et s’il n’appartient pas à notre liste de mots négatifs pour éviter de lui mettre un préfixe NOT_ plus tard.
Et on finit par retourner son mot de début et son mot de fin. </p>
<br/> 
<br/>


**Étape 2**: 
<p align='justify'>En passant à travers tous les mots d’une phrase, on regarde si le mot a un sens négatif en utilisant le POS tagging dans Spacy[1] ou bien si ce mot est dans la liste de mots négatifs que nous avons construite afin de capturer les portées négatives non détectées par Spacy.  </p>

<p align='justify'>Liste de mots négatifs:<br/>
<code>
word_negatifs = [ "no", "No", "not", "Not", "without", "never do", "Never", "Without", "none", "None", "nothing", "Nothing", "hardly", "hardly be", "barely", "n't" ]
</code>
</p>
<br/>
<p align='justify'>De plus, nous avons construit une liste de mots et de signes de ponctuation désignant la fin d’une portée négative afin d'identifier la terminaison d'une portée négative pour éviter les certaines erreurs de l’analyse de dépendance.</p>  

<p align='justify'>Liste de mots et de signes de ponctuation:<br/>
<code>
word_portee = [ "but", "as","liked","even", "which", "and", "while", "why", "." ]
</code>  
</p>
<br/>
<br/>


**Étape 3**: 

<p align='justify'>On essaie de convertir la phrase en vérifiant chaque mot de celle-ci.</p>
<ul>
  <li>On ne fait rien si:</li><br/>
  <ul>
    <li>Le mot est dans la liste construite des mots d’arrêt de la portée négative</li><br/>
    <li>Le mot est dans la liste des mots d’arrêt de la portée négative de l’arbre</li><br/>
  </ul>
  <li>On applique le préfixe NOT_au mot si:</li><br/>
  <ul>
    <li>Le mot est dans la liste des mots de la portée négative de l’arbre</li><br/>
  </ul>
  <li>Sinon on applique le préfixe NOT_ au mot</li><br/>
</ul>
<br/>

<p align='justify'>Une fois tous les mots traités, on reconstruit la phrase en ajoutant un espace devant chaque mot de la liste et on retourne cette phrase.</p>
<br/>
<br/>


## Exemples
<br/>
<br/>


## Discussion
<br/>
<br/>


