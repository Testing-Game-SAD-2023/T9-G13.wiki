# Comprensione del requisito
## Requisiti Funzionali
La funzionalità deve:
- prendere in ingresso il file di testo che corrisponde al codice della classe da testare
- chiamare il generatore automatico Randoop sulla classe ottenuta
- interrompere la generazione automatica di test al raggiungimento della saturazione della copertura
- memorizzare i test generati raggruppandoli opportunamente in cartelle

## Requisiti non funzionali
Il sistema deve:
- prevedere un opportuna struttura del file system in cui vengono salvati i test generati

# Glossario
 Termine | Descrizione 
-|-
Copertura | Metrica di valutazione che considera il numero di linee di codice della classe testata coperte dal test

# Scenario

Scenario | Descrizione
---|---
**Attore Primario** | Admin
**Attore Secondario** | Randoop
**Descrizione** | Vengono generati ed eseguiti dei casi di test sfruttando Randoop a partire da una classe java
**Pre-Condizioni** | Il sistema conosce il percorso del repository condiviso in cui si trovano le classi di test
**Sequenza di eventi principale** | 1. Il caso d’uso inizia quando l'admin chiama la funzionalità con il nome del file di testo in ingresso                                                                                                                             1.1 il sistema controlla che esista il file.java con il nome indicato nell'opportuna cartella
1.2 Il sistema controlla che la classe corrispondente al file non generi errori di compilazione
\. | 2. Il sistema chiama il robot Randoop                                                                                                          2.1  il sistema genera test fino a saturazione della copertura                                                                            
\. | 3.  il sistema organizza per directory i test generati
\. | 4. Il sistema salva le directory generate in un path predefinito
\. | 5. Il caso d’uso termina
**Post-Condizioni** | Il sistema memorizza i file relativi ai test generati nel repository condiviso
**Casi d’uso correlati**| -
**Sequenza di eventi alternativi** | 1.1.a  se il file .java non esiste, il caso d’uso termina
\.| 1.2.a     Se il file genera errori di compilazione, il caso d’uso termina






