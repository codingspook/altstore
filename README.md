# App di Manuel · sorgente AltStore

Sorgente [AltStore](https://altstore.io) per le app di Manuel: **Quarterdeck**, **WaveSet** e **WearWhat**.

In AltStore › **Sorgenti** › **+** incolla:

```
https://raw.githubusercontent.com/codingspook/altstore/main/apps.json
```

Il vecchio indirizzo `codingspook/quarterdeck-altstore` reindirizza qui.

Ogni build è una [release](https://github.com/codingspook/altstore/releases) con l'IPA
non firmata, che AltStore firma per il tuo dispositivo. `apps.json` di Quarterdeck è generato
dallo script `Distribution/build-ipa.sh --publish` di quel progetto.
