## testerTokenizers

Questo progetto è stato sviluppato durante il periodo di tirocinio persso il [CIMEC](http://web.unitn.it/cimec) dell'[Università degli Studi di Trento](http://www.unitn.it/)

### Lo Scopo del progetto:

Lo scopo di questo progetto è la realizzazione di un progremma software che testi gli strumenti di tokenizzazione presenti nel tools-kit [nltk](http://www.nltk.org/), con particolare attenzione rivolta verso la lingua italiana, al fine di individuare quelli più performanti.

### Le Risorse utilizzate:

Per poter effettuare i test ed altri calcoli di estrazione dei dati si è ricorso all'utilizzo di
* [Paisà](http://www.corpusitaliano.it/)
* [morph It](http://sslmitdev-online.sslmit.unibo.it/linguistics/morph-it.php)

### L'avvio dei test:

L'avvio del programma avviene passando all'interprete python il file _Test.py_.
La prima volta che si avvia il programma, sarà necessario impostare le cartelle di lavoro, i percorsi alle risorse e i parametri di test.

### Impostare le Regular Expression da utilizzare nei test:

Per impostare le Regular Expression avviare l'interprete python con il file _CreatorePatternRE.py_

### Le fasi del programma:

1.  Impostazioni RegularExpression
2.  Impostazioni Parametri
3.  [Estrazione delle frasi dal corpus di Paisà](https://github.com/patriziobellan86/PaisaSentsExtractor)
4.  Avvio Test
5.  Estrazione [_LogLikeLihood_](https://github.com/patriziobellan86/LogLikeLihood)
6.  Estrazione [_Abbreviazioni_](https://github.com/patriziobellan86/Abbreviazioni)
7.  Estrazione [_StopWords_](https://github.com/patriziobellan86/ItalianStopWords)
8.  Analisi dei dati
9.  Creazione grafici
10. Creazione documentazione pdf

### Autore e contatti:

Patrizio Bellan
patrizio.bellan@gmail.com
