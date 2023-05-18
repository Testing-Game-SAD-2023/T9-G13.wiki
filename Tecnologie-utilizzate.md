# Randoop
Randoop è uno strumento automatico che permette di generare test di unità casuali a partire da una classe java. I test restituiti sono in formato JUnit; essi possono essere ripetuti utilizzando l'esito della prima esecuzione come oracolo. Si può eseguire Randoop da linea di comando. Per generare casualmente test è necessario passare allo strumento il file `.class` della classe da testare; vengono restituiti in output dei file che riportano i test, raggruppati in base all'esito. È possibile specificare come parametro il tempo da dedicare alla generazione automatica dei test. Randoop non offre uno strumento dedicato alla valutazione della copertura, pertanto per valutarla è necessario eseguire i test con un tool specifico.

# JaCoCo
JaCoCo è uno strumento per valutare in maniera automatica la copertura delle linee di codice per test Java. Esso viene incluso come plugin e genera automaticamente i report riguardanti la copertura ogni volta che i test vengono eseguiti.
