#Installazione OpenCV 3 da sorgenti

La versione di OpenCV contenuta nei repository raspbian è un po' datata (2.2) quindi per poter sfruttare le vesioni più recenti è necessario compilare la libreria dai sorgenti.

Abbiamo compilato con successo opencv-3.3 su raspbian stretch utilizzando queste due guide:
* https://www.pyimagesearch.com/2016/04/18/install-guide-raspberry-pi-3-raspbian-jessie-opencv-3/
* http://pklab.net/?id=392&lang=IT

L'installazione è stata eseguita con virtualenv (come descritto nella prima guida).  

## Note e problemi

### Errori di compilazione 
utilizzando `make -j4` come descritto nella guida ha prodotto continui errori di compilazione (forse per problemi di ram). Compilando invece senza il parametro -j4 tutto è andato liscio.

### Errori di installazione
L'installazione eseguita dall'ambiente virtualenv (`sudo make install`) va a buon fine ma non copia i files nel path della virtualenv, ma solo nel path del filesystem principale (non so se sia un errore o il comportamento standard).

Di conseguenza l'import del modulo cv2 da python restituisce errore

Per ovviare al problema è sufficiente creare un link simbolico tra virtualenv e file system principale:

`cd ~/.virtualenvs/cv/lib/python3.5/site-packages/`

`ln -s /usr/local/lib/python3.5/site-packages/cv2.cpython-35m-arm-linux-gnueabihf.so .`
  
