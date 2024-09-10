<p align='center'>
<h2 align="center">    

  <!-- GitHub -->
  <a href="https://github.com/isabelleysseric/">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" >
  </a>  

  <!-- Project Repo -->
  <a href="https://github.com/isabelleysseric/Sentiment-analysis/">
    <img src="https://img.shields.io/badge/Repo-Sentiment_analysis-green?style=for-the-badge&logo={Sentiment-analysis}&logoColor=white" >
  </a>

  <!-- Wiki Project -->
  <a href="https://github.com/isabelleysseric/Sentiment-analysis/wiki/">
    <img src="https://img.shields.io/badge/Wiki-Sentiment_analysis-green?style=for-the-badge&logo={Sentiment-analysis}&logoColor=white" >
  </a><br>
    
  <!-- AI Page -->
  <a href="https://isabelleysseric.ai/">
    <img src="https://img.shields.io/badge/AI-Page-blue?style=for-the-badge&logo={AI-Page}&logoColor=white" >
  </a>
    
  <!-- Portfollio -->
  <a href="https://isabelleysseric.com/Resume.html">
    <img src="https://img.shields.io/badge/Portfollio-bfbfbf?style=for-the-badge&logo={Portfollio}&logoColor=white" >
  </a>
    
  <!-- LinkedIn -->
  <a href="https://www.linkedin.com/in/isabelleysseric/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" >
  </a>
  <!-- GMAIL -->
  <a href="mailto: isabelleysseric@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" >
  </a>
  
  <!-- Docker Hub -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Docker_Hub-2496ED?style=for-the-badge&logo={dockerhub}&logoColor=#2496ed" >
  </a>

  <!-- Gazebo Sim -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Gazebo_Sim-orange?style=for-the-badge&logo={gazebosim}&logoColor=#2496ed" >
  </a><br>
  
</h2>
<br>


# TÂCHE 1 – ANALYSE SYNTAXIQUE : LA PORTÉE D’UNE NÉGATION

## LA PORTÉE D’UNE NÉGATION
( Voir fichier *negation_conversion.py* )
<br/>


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
( Voir ANNEXE 1 – Résultats de la tâche 1 )
<br/>


<p align='justify'>A l’aide de displaCy nous avons pu afficher l’arbre de dépendance pour chacune des phrases afin de pouvoir les étudier[2].</p>
<br/>

<p align='justify'>Cette phrase a deux portées négatives, une qui commence par le mot “no” et se finit avec une virgule et l’autre débute par “not” et fini par un point.</p>
<br/>

<p align='justify'>Cette portée négative commence dès le début de la séquence et se finit avec une virgule.</p>


<br/>
<br/>


## Difficultes rencontrees

<p align='justify'>Construire la portée négative en utilisant l’arbre de dépendance et non en utilisant une liste de mots négatifs. </p>
<br/>

<p align='justify'>Traiter les différents cas spéciaux qui nous menaient à faux. </p>
<br/>
<br/>

<p align='justify'><b>Nous avons résolu ceci</b>:</p><br/>

<p align='justify'>• Une portée négative qui n’est pas reconnue dans l’arbre de dépendance:<br/>
<code>Conversion: I hardly recommend to you Abitazione Pigneto .</code><br/>
<code>Real phrase: I hardly NOT_recommend NOT_to NOT_you NOT_Abitazione NOT_Pigneto .</code><br/>
</p><br/>


<p align='justify'>• Les petits détails comme les signes de ponctuation à la fin d’une phrase:<br/>
<code>Conversion: Should n't NOT_it NOT_be NOT_minor NOT_league NOT_?</code><br/>
<code>Real phrase: Should n't it be NOT_minor NOT_league ?</code><br/>
</p><br/>
<br/>

<p align='justify'><b>Nous n’avons choisi (par manque de temps) de ne pas résoudre ceci</b>:</p><br/>

<p align='justify'>• L’application du prefixe _NOT dans certain cas n’est pas immédiatement après un mot négatif.<br/>
<code>Conversion: A bigger difference could hardly NOT_be NOT_imagined .</code><br/>
<code>Real phrase: A bigger difference could hardly be NOT_imagined .</code><br/>
</p><br/>

<p align='justify'>• Des erreurs de tokenisation de Spacy:<br/>
<code>Conversion: I have tried for two weeks without NOT_a NOT_returned NOT_e NOT_- NOT_mail and none NOT_have NOT_come NOT_back</code><br/>
<code>Real phrase: I have tried for two weeks without NOT_a NOT_returned NOT_e-mail and none NOT_have NOT_come NOT_back</code><br/>
</p><br/>

<p align='justify'>• Une fin de portée mal détectée:<br/>
<code>Conversion: I am barely NOT_able NOT_to NOT_stay awake while reading it .</code><br/>
<code>Real phrase: I am barely NOT_able NOT_to NOT_stay NOT_awake while reading it .</code><br/>
</p><br/>
<br/>


<p align='justify'><b>Nous n’avons pas pu résoudre ceci</b>:</p><br/>

<p align='justify'>• Ajout d’un espace au début:<br/>
<code>Conversion: I can cook all these things without NOT_a NOT_book .</code><br/>
<code>real phrase: I can cook all these things without NOT_a NOT_book .</code><br/>
</p><br/>


<br/>
<br/>


