# Comprensione del requisito
La funzionalità deve:
- prendere in ingresso il file di testo che corrisponde al codice della classe da testare
- chiamare il generatore automatico Randoop sulla classe ottenuta
- interrompere la generazione automatica di test al raggiungimento della saturazione della copertura
- memorizzare i test generati raggruppandoli opportunamente in cartelle

# Glossario
 Termine | Descrizione 
-|-
Copertura | Metrica di valutazione che considera il numero di linee di codice della classe testata coperte dal test

# Scenario

Scenario | Descrizione
---|---
**Attore Primario** | Task Manager
**Attore Secondario** | Randoop
**Descrizione** | Vengono generati ed eseguiti dei casi di test sfruttando Randoop a partire da una classe java
**Pre-Condizioni** | -
**Sequenza di eventi principale** | 1. Il caso d’uso inizia quando viene inserito il file .java in un opportuna cartella                                                                                                                                    1.1 il sistema controlla che il file di testo abbia estensione .java
\. | 2. Il sistema compila il file .java ottenendo un file .class
\. | 3. Il sistema chiama il robot Randoop                                                                                                                                                                                                         3.1  il sistema genera test fino a saturazione della copertura                                                                                                                                                      3.2  il sistema organizza per directory i test generati
\. | 4. Il sistema salva le directory generate in un path predefinito
\. | 5. Il caso d’uso termina
**Post-Condizioni** | Il sistema memorizza i file relativi ai test generati localmente
**Casi d’uso correlati**| -
**Sequenza di eventi alternativi** | 1.1.a  se il file non ha estensione .java il caso d’uso termina
\.| 2.a     se ci sono errori di compilazione il caso d’uso termina






