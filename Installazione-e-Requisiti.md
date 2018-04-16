# Requisiti ed Installazione
Il progetto è interamente sviluppato utilizzando **Python3** e alcune utili librerie di tale linguaggio.

É stato creato uno script per bash linux per creare correttamente ed automaticamente l'ambiente, installare le librerie necessarie e le cartelle mancanti necessarie al funzionamento del progetto, tale script è presente all'interno della cartella di root del progetto il quale funzionerà esclusivamente dopo aver collocato nella stessa cartella il file environment.yml di cui parleremo nelle righe sottostanti, sarà comunque necessario ricordarsi di attivare l'env creato per l'utilizzo del programma quando si desidera utilizzarlo.

Per semplificare la portabilità del programma infatti, si è creato un ambiente Conda contenente tutte le librerie necessarie al funzionamento di ognuna delle tre versioni del progetto.

È possibile scaricare l'environment **QUI (da inserire link)** e, nel caso si avesse una scheda grafica nvidia con supporto a Cuda **QUI(da inserire link)** è presente una variante dell'enviroment con la versione GPU di Tensorflow.

Per importare tale ambiente è necessario avere installato Anaconda sulla propria macchina (https://conda.io/docs/user-guide/install/index.html). Il progetto è stato testato su un sistema **Ubuntu 17.10** e dovrebbe esser compatibile senza problemi per tutti si sistemi **Linux/Macintosh**, __non__ è invece assicurata la piena compatibilità con sistemi **Microsoft Windows** in quanto alcune delle librerie utilizzate non forniscono un supporto ufficiale per tale sistema operativo.

Scaricato il file appropriato per la generazione dell'ambiente è necessario creare un nuovo *env* su **Anaconda** tramite il seguente comando (Saltare questo step se si preferisce un ambiente CUDA compatibile):
```
conda env create -f environment.yml 
```
Da questo momento le librerie necessarie al funzionamento del progetto saranno tutte presenti nel nostro env Conda che dovra essere avviato tramite il relativo comando (a seconda della versione che si sceglie di utilizzare) 
```
source activate tensorflow 
```
**oppure**, nel caso si avesse una scheda grafica nvidia con supporto a Cuda **QUI(da inserire link)** è presente una variante dell'enviroment con la versione GPU di Tensorflow, lanciare i seguenti comandi:

```
conda env create -f environment_gpu.yml 
source activate tensorflowgpu
```

Per semplificare il processo è consigliabile aggiungere al file `.bash_aliases` un alias per lanciare rapidamente l'enviroment, ad esempio:

```
alias tf='source activate tensorflow'
``` 
in questo modo sarà sufficiente il comando tf per attivare l'enviroment.

Questo progetto condivide le stesse librerie dei progetti da cui trae ispirazione:

**Facifier:** https://github.com/rionaldichandraseta/facifier

**face_recognition di Ageitgey:** https://github.com/ageitgey/face_recognition