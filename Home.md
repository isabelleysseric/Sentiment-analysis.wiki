# Analyse de sentiments pour commerce électronique

<p align='center'>
  <a href="https://github.com/isabelleysseric/Sentiment-analysis">Sentiment-analysis</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Sentiment-analysis/wiki">Sentiment-analysis</a> (Wiki)<br/>
  <a href="https://github.com/isabelleysseric">isabelleysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://isabelleysseric.com/">isabelleysseric.com</a> (Portfolio)
  &nbsp; • &nbsp;<a href="https://www.linkedin.com/in/isabelle-eysseric/">isabelle-eysseric</a> (LinkedIn) <br/><br/><br/>
</p>
<br/>
<br/>


## Equipe
- [Isabelle Eysseric](https://github.com/isabelleysseric)
- David Poisson
- Nicolas Garde
<br/>
<br/>


## Mise en situation

<p align='justify'>PyCharm avec Python 3.7 a été utilisé pour que la librairie Spacy puisse fonctionner correctement.</p>

<p align='justify'>Nous avons écrit 2 méthodes pour convertir les phrases: une qui écrit le dataset avec children/head (1h) et l'autre sans (20 minutes).</p>

<p align='justify'>En accord avec le professeur Luc Lamontagne, pour que la tache 3 aille plus rapidement, nous avons écrit les phrases converties de la méthode utilisant l’arbre de dépendance du fichier <i>negation_conversion.py</i> dans des fichiers texte.</p>

<p align='justify'>Ces fichiers ont été produit avec la méthode <code>write_negated</code> qui se trouve dans le fichier <i>sentiment_analysis.py</i>. Ils se trouvent stockés dans le dossier data.</p>

<p align='justify'>Aussi, il est nécessaire de télécharger le corpus de NLTK, Sentiwordnet afin que le fichier <i>sentiment_analyse.py</i> puisse fonctionner.</p>

<br/>
<br/>


## Etapes
( Voir fichier *negation_conversion.py* )

- Étape 1: Trouver la portée de la phrase
- Étape 2: Capturer la portée négative
- Étape 3: Conversion et reconstitution de la phrase

<br/>
<br/>


## Resultats
<p align="center">
  <img src="url" /><br/>
  Figure: <br/>
</p>
<br/>
<br/>


## Discussion

<br/>
<br/>


## References

<p align='justify'>[0] Site web SpaCy, article "<a href="https://spacy.io/models/en#en_core_web_sm">CORE MODELS : English : en_core_web_sm</a>".</p>
<p align='justify'>[1] Site web SpaCy, article "<a href="https://spacy.io/api/annotation#pos-tagging">Annotation Specs : Dependencies : Part-of-speech tagging</a>".</p>
<p align='justify'>[2] Site web SpaCy, article "<a href="https://spacy.io/usage/linguistic-features#displacy">GUIDES: Linguistic Features : Dependency Parse: Visualizing dependencies</a>".</p>
<p align='justify'>[3] Site web SpaCy, article "<a href="https://spacy.io/usage/linguistic-features#navigating">GUIDES: Linguistic Features : Dependency Parse: Navigating the parse tree</a>".</p>
<p align='justify'>[4] Site web SpaCy, article "<a href="https://spacy.io/api/annotation#dependency-parsing">Annotation Specs : POS Tagging : Syntactic Dependency Parsing</a>"</p>
<p align='justify'>[7] Site web Scikit-Learn, article "<a href="https://scikit-learn.org/stable/modules/generated/sklearn.naive_bayes.MultinomialNB.html?highlight=multinomialnb#sklearn.naive_bayes.MultinomialNB">Naive Bayes classifier for multinomial models</a>"</p>
<p align='justify'>[8] Site web Scikit-Learn, article "<a href="https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html#sklearn.linear_model.LogisticRegression">Logistic Regression (aka logit, MaxEnt) classifier</a>"</p>
<p align='justify'>[9] Site web Scikit-Learn, article "<a href="https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html#sklearn.neural_network.MLPClassifier">Multi-layer Perceptron classifier</a>"</p>
<p align='justify'>[10] Site web Scikit-Learn, article "<a href="https://scikit-learn.org/stable/modules/feature_extraction.html">6.2. Feature extraction</a>"</p>
<p align='justify'>[17] Site web Scikit-Learn, article "<a href="">sklearn.feature_extraction.text.CountVectorizer.transform</a>"</p>
<p align='justify'>[11] Site web SpaCy, article "<a href="https://spacy.io/api/annotation#vocab-jsonl">Annotation Specs : Named Entities : Lexical data for vocabulary</a>"</p>
<p align='justify'>[12] Site web Universal Dependencies, article "<a href="https://universaldependencies.org/u/pos/">Universal POS tags</a>"</p>
<p align='justify'>[13] Site web SpaCy, article "<a href="https://spacy.io/usage/adding-languages#language-data">GUIDES : Adding languages : Language data</a>"</p>
<p align='justify'>[14] Site web NLTK, article "<a href="http://www.nltk.org/howto/sentiwordnet.html">SentiWordNet Interface</a>"</p>
<p align='justify'>[15] Site web Stack Abuse, article "<a href="https://stackabuse.com/python-for-nlp-creating-bag-of-words-model-from-scratch/">Python for NLP: Creating Bag of Words Model from Scratch</a>"</p>
<p align='justify'>[16] Site web SpaCy, article "<a href="https://scikit-learn.org/stable/user_guide.html">User guide</a>"</p>

<br/>
<br/>



