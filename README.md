# Quarterdeck · sorgente AltStore

Sorgente [AltStore](https://altstore.io) per **Quarterdeck**, la dashboard per controllare
i Mac con Deckhand da un vecchio iPhone (iOS 15+).

In AltStore › **Sorgenti** › **+** incolla:

```
https://raw.githubusercontent.com/codingspook/quarterdeck-altstore/main/apps.json
```

Ogni build è una [release](https://github.com/codingspook/quarterdeck-altstore/releases) con l'IPA
non firmata, che AltStore firma per il tuo dispositivo. `apps.json` è generato dallo script
`Distribution/build-ipa.sh --publish` del progetto.
