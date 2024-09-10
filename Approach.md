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


# TASK 1 – SYNTAX ANALYSIS: THE SCOPE OF A NEGATION

## THE SCOPE OF A NEGATION
( See file [negation_conversion.py](https://github.com/isabelleysseric/Sentiment-analysis/blob/main/images/analyse_sentiment_tache1_ex1.png) )
<br/>

**Step 1**:
<p align='justify'>We find the scope by searching for its start word and its end word with the find_portee(doc) method.
We first search for the negative words in the sentence and then find their head words in the dependency tree.
For each head word found, we check that it is not a negative word by checking if its label is not ‘neg’ and if it does not belong to our list of negative words to avoid giving it a NOT_ prefix later.
And we end by returning its start word and its end word. </p>
<br/>
<br/>

**Step 2**:
<p align='justify'>Going through all the words in a sentence, we look to see if the word has a negative meaning using POS tagging in Spacy[1] or if this word is in the negative word list that we built in order to capture negative scopes not detected by Spacy. </p>

<p align='justify'>List of negative words:<br/>
<code>
word_negatifs = [ "no", "No", "not", "Not", "without", "never do", "Never", "Without", "none", "None", "nothing", "Nothing", "hardly", "hardly be", "barely", "n't" ]
</code>
</p>
<br/>
<p align='justify'>In addition, we have constructed a list of words and punctuation marks designating the end of a negative scope in order to identify the end of a negative scope to avoid certain errors in dependency analysis.</p>

<p align='justify'>List of words and punctuation marks:<br/>
<code>
word_portee = [ "but", "as","liked","even", "which", "and", "while", "why", "." ]
</code>
</p>
<br/>
<br/>

**Step 3**:

<p align='justify'>We try to convert the sentence by checking each word in it.</p>
<ul>
<li>We do nothing if:</li><br/>
<ul>
<li>The word is in the constructed list of stop words of the negative scope</li><br/>
<li>The word is in the list of stop words of the negative scope of the tree</li><br/>
</ul>
<li>We apply the NOT_ prefix to the word if:</li><br/>
<ul>
<li>The word is in the list of words of the negative scope of the tree</li><br/>
</ul>
<li>Otherwise we apply the NOT_ prefix to the word</li><br/>
</ul>
<br/>

<p align='justify'>Once all the words have been processed, we reconstructs the sentence by adding a space in front of each word in the list and returns this sentence.</p>
<br/>
<br/>

## Examples
( See APPENDIX 1 – Results of task 1 )
<br/>

<p align='justify'>Using displaCy we were able to display the dependency tree for each of the sentences in order to study them[2].</p>
<br/>

<p align='justify'>This sentence has two negative staves, one that begins with the word “no” and ends with a comma and the other begins with “not” and ends with a period.</p>
<br/>

<p align='justify'>This negative stave begins at the beginning of the sequence and ends with a comma.</p>

<br/>
<br/>


## Difficulties encountered

<p align='justify'>Build the negative scope using the dependency tree and not using a list of negative words.</p>
<br>

<p align='justify'>Handle the various special cases that led us to false.</p>
<br>
<br>

<p align='justify'><b>We fixed this</b>:</p><br/>

<p align='justify'>• A negative scope that is not recognized in the dependency tree:<br>
<code>Conversion: I hardly recommend to you Abitazione Pigneto .</code><br/>
<code>Real phrase: I hardly NOT_recommend NOT_to NOT_you NOT_Abitazione NOT_Pigneto .</code><br>
</p><br>


<p align='justify'>• Small details like punctuation marks at the end of a sentence :<br>
<code>Conversion: Should n't NOT_it NOT_be NOT_minor NOT_league NOT_?</code><br/>
<code>Real phrase: Should n't it be NOT_minor NOT_league ?</code><br>
</p><br><br>

<p align='justify'><b>We chose (due to lack of time) not to resolve this</b>:</p><br/>

<p align='justify'>• The application of the _NOT prefix in some cases is not immediately after a negative word.<br/>
<code>Conversion: A bigger difference could hardly NOT_be NOT_imagined .</code><br/>
<code>Real phrase: A bigger difference could hardly be NOT_imagined .</code><br/>
</p><br/>

<p align='justify'>• Spacy tokenization errors:<br/>
<code>Conversion: I have tried for two weeks without NOT_a NOT_returned NOT_e NOT_- NOT_mail and none NOT_have NOT_come NOT_back</code><br/>
<code>Real phrase: I have tried for two weeks without NOT_a NOT_returned NOT_e-mail and none NOT_have NOT_come NOT_back</code><br/>
</p><br/>

<p align='justify'>• A poorly detected end of range:<br/>
<code>Conversion: I am barely NOT_able NOT_to NOT_stay awake while reading it .</code><br/>
<code>Real phrase: I am barely NOT_able NOT_to NOT_stay NOT_awake while reading it .</code><br/>
</p><br/>
<br/>


<p align='justify'><b>We could not solve this</b>:</p><br/>

<p align='justify'>• Adding a space at the beginning::<br/>
<code>Conversion: I can cook all these things without NOT_a NOT_book .</code><br/>
<code>real phrase: I can cook all these things without NOT_a NOT_book .</code><br/>
</p><br/>


<br/>
<br/>


