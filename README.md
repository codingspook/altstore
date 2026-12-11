# App di Manuel · sorgente AltStore

Sorgente [AltStore](https://altstore.io) per le app di Manuel: **Quarterdeck**, **WaveSet** e **WearWhat**.
Lo stesso repo pubblica gli aggiornamenti di **Deckhand**, l'agent sui Mac, tramite Sparkle.

In AltStore › **Sorgenti** › **+** incolla:

```
https://raw.githubusercontent.com/codingspook/altstore/main/apps.json
```

Il vecchio indirizzo `codingspook/quarterdeck-altstore` reindirizza qui.

Ogni build è una [release](https://github.com/codingspook/altstore/releases) con l'IPA
non firmata, che AltStore firma per il tuo dispositivo. `apps.json` di Quarterdeck è generato
dallo script `Distribution/build-ipa.sh --publish` di quel progetto.

GitHub tiene i file raw in cache per circa 5 minuti: un aggiornamento può comparire con un po' di ritardo.

## Deckhand · Sparkle

Deckhand (macOS 13+) si aggiorna da solo con [Sparkle](https://sparkle-project.org).
Ogni ora legge l'appcast e, se c'è una build nuova, scarica `Deckhand.zip`, ne controlla la firma
e si riavvia. L'iPhone si ricollega da solo.

```
https://raw.githubusercontent.com/codingspook/altstore/main/deckhand-appcast.xml
```

Le copie già installate chiedono ancora
`https://raw.githubusercontent.com/codingspook/quarterdeck-altstore/main/deckhand-appcast.xml`
(`SUFeedURL`): è lo stesso file.

Ogni release Deckhand ha il tag `deckhand-<versione>-<build>` e due file:

- `Deckhand.zip` — l'aggiornamento che Sparkle installa. La firma EdDSA sta in `sparkle:edSignature` sull'enclosure dell'appcast.
- `Deckhand.dmg` — per la prima installazione su un Mac.

Queste release non sono *Latest*. Quella resta l'app per iPhone, così AltStore continua a vedere Quarterdeck.

`deckhand-appcast.xml` lo scrive `Distribution/build-deckhand.sh --publish` nel progetto Quarterdeck.
La firma usa la chiave EdDSA `quarterdeck-deckhand` nel Portachiavi del Mac che pubblica.
L'app accetta solo aggiornamenti firmati con la chiave pubblica `SUPublicEDKey`:

```
YuoYAbTz6V0tBY5BTJWllT9Pc2Az18RJyX8neppAFe0=
```
