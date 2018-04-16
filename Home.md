# Introduzione 
Progetto sviluppato da **Federico Ferri** e **Marco Pietrangeli**.

## Storia del progetto
Questo progetto nasce dalla voglia di studiare una possibile applicazione dell'intelligenza artificiale e del machine learning nel campo di organizzazioni di intelligence e sicurezza.

Si è partiti dallo studio di progetti esistenti sulla *face recognition*, in particolare **Facenet e** **OpenFace**.
**FaceNet**: *A Unified Embedding for Face Recognition and Clustering*
https://arxiv.org/pdf/1503.03832.pdf

e la sua implementazione su **Tensorflow**:
https://github.com/davidsandberg/facenet

**OpenFace**: 
https://cmusatyalab.github.io/openface/#openface

Giungendo poi all'utilizzo di face_recognition di *ageitgey*, che riprende Facenet aggiungendo alcune interessanti funzioni di OpenFace
https://github.com/ageitgey/face_recognition

dopo aver implementato un progetto di face recognition funzionante utilizzando le **API** fornite dalla libreria di ageitgey ci si è scontrati con il riconoscimento delle emozioni. Non essendo questa rete neurale predisposta a tale task si è provato ad affiancarla ad altre reti piu specifiche per quel compito.

Dopo svariati tentativi e vari reti provate si è giunti alla versione **1.0 (alfa-recognizer)** in cui il riconoscimento dei volti era affidato alle api di ageitgey e il riconoscimento del sentiment tramite OpenCV riprendendo gli studi effettuati da rionaldichandraseta con **facifier**:
https://github.com/rionaldichandraseta/facifier 

Questa prima versione del progetto presentava però forti rallentamenti dovuti all'utilizzo di due differenti *reti neurali* per cui si è cercato un modo per snellire l'intero sistema. 

Inizialmente si è provato a collegare l'ultimo strato di una rete con l'altra per creare un unica grande rete neurale, poichè l'accesso ad entrambe le reti è data da API non è stato possibile accedere direttamente alla rete per modificarle e quindi questa strada è stata abbandonata.

Si sono quindi provate due strade per utilizzare la stessa rete per riconoscere sia i volti che le emozioni:

La prima strada è stata provare ad utilizzare la rete di **Face_recognition** per riconoscere anche le emozioni. Si è provato ad addestrare la rete per il riconoscimento di quest'ultime ma i risultati sono stati molto deludenti, la rete pur essendo addestrata sulle emozioni è creata per matchare l'identita, di conseguenza i risultati che forniva in output non erano corretti. Si è quindi provato ad estrarre i valori delle singole componenti del volto e siamo riusciti ad ottenere un array con le coordinate delle *features facciali* (sopracciglia, lineamenti, taglio degli occhi, forma delle labbra, ecc..), a cui è necessario però affiancare un classificatore per associarle alle emozioni. Poichè però la seconda strada dava risutati più promettenti si è abbandonato questa in favore dell'altra.

La seconda strada provata è stata quella di utilizzare OpenCV per entrambi i task, i risultati ottenuti sono stati piuttosto soddisfacenti e la reattività del sistema è migliorata di molto.