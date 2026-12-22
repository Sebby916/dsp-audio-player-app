# DSP Audio Player

A music player for Android, made for listening with a USB DAC. It plays the music files on your phone with a
parametric equalizer and a few effects and, with a USB DAC, it can send the sound **bit-perfect**, without Android
touching it.

Free, no ads, no account, and it can't connect to the internet. Works from Android 7.0, also on DAPs.

*Italiano più sotto · [Versione italiana](#italiano)*

👉 **[Download the latest version](../../releases/latest)** (the `.apk` file)

## Install

1. Download the `.apk` on your phone and open it.
2. If Android asks, allow installing apps from that source (browser or file manager).
3. Press **Install**. If Play Protect says the app is unknown: *More details* → *Install anyway*. It happens with
   every app that doesn't come from the Play Store.

To update, install the new version over the old one: library, playlists and settings stay.

## First steps

- **Add your music:** *Settings → Music folders → + Add folder* (or *+ Single files*). The app only reads those
  folders, it never changes them. *Refresh* reads them again after you add new files.
- **Home:** *Albums*, *Tracks* and *Playlists*, and the albums you played lately. The gear opens the settings.
- **Library:** *Albums*, *Tracks* and *Playlists*, with search and album sorting (artist, title, year). Playlists
  (`.m3u`, `.m3u8`, `.pls`) in your folders show up by themselves. You can change them in the app (the file on the
  phone stays as it is) or make new ones. A folder of single songs from many albums, or without album tags that
  doesn't look like an album (numbered tracks with a cover, one artist or a name like «Artist - Album»), becomes a
  playlist named after the folder, with its cover (*From folders*). Folders named after a format (*FLAC*, *MP3 320*,
  *DSD64*...) take the name of the folder around them.
- **Play a track:** tap it. ⋮ beside it adds it to the queue or to a playlist.
- **Formats:** FLAC, ALAC, WAV, AIFF, WavPack, DSD (DSF/DFF), MP3, AAC, Ogg, Opus. Dolby files (Atmos, Digital Plus)
  play only if the phone has a Dolby decoder. They play in 2 channels, with your EQ and effects like any
  other track. If the phone has its own Dolby, it turns on by itself
  with these tracks and your EQ keeps working.
- **Player:** tap the bar at the bottom. Under the controls: the queue (what's coming next), *EQ and effects*, and (i)
  *Signal and output* (just the details of the track, the engine and the DAC). The full *Signal and output*, with the
  volume, the peak and the DAC mode, is at the top of the EQ page: a tap opens and closes it. The background takes the cover's colours; you can turn this
  off in *Settings → Interface*.

## With a USB DAC

Plug the DAC in (USB-C, or an OTG adapter) and the app asks how to use it:

- **Normal (Android mixer):** like any other app, and the EQ and effects work. Android may change the sample rate.
  By default the app does the conversion itself with a high-quality converter; *Settings → Playback → Resampling*
  lets you leave it to Android.
- **Pure bit-perfect:** the file reaches the DAC exactly as it is, at its own sample rate. EQ and effects are off.
  DSD files go as native DSD if your DAC supports it, otherwise as DoP. If the DAC takes neither (for example
  DSD256 on a DAC that does DoP only up to DSD128), the app converts to PCM and tells you so.
- **Bit-perfect + Equalizer:** the app's own USB driver with your EQ and effects, and nothing else in between.

Going back to *Normal* after bit-perfect, the app asks first: some phones don't notice that the DAC came back to
Android and stay silent. Then unplug the DAC and plug it in again (the app stays in *Normal* without asking).

In *Bit-perfect + Equalizer* there's also the **20 kHz filter** switch, under the menu (off at first). After your EQ it
cuts cleanly everything above 20 kHz and raises the sample rate up to 8 times (352.8 or 384 kHz, as far as your DAC
goes), so the DAC's own filters have almost nothing left to do. It also lowers the level by a fixed 3.5 dB: the wave
between the samples can go over full scale, and many DACs clip it. It uses a bit more battery, and the sound is no
longer bit-perfect (the *Engine* line says so).

The same switch works in *Normal* too, in the same place: phone speaker, headphone jack, USB DAC in *Normal*
(without a DAC it sits under *Signal and output*, on the EQ page). There the rate can only go as high as Android's output allows (often 48 kHz on phones, higher on many
music players). On Bluetooth it switches itself off: the headphones re-compress the sound anyway.

In the two bit-perfect modes the phone's volume keys move the DAC's own volume. **It starts low every time you plug
the DAC in** (−50 dB, or the DAC's minimum): raise it with the keys.

The *Engine* line under the cover tells you if the sound is really bit-perfect and, if not, why. For example, if the
DAC doesn't take a track's sample rate, the app converts it and says so.

You can change the mode at any time with the *USB DAC mode* menu in *Signal and output* (at the top of the EQ page), while
the DAC is connected.

## Equalizer

It's in *EQ and effects*, opened from the player as a page of its own.

- *DSP mode*: *Bypass* (off) or *Parametric equalizer*.
- 10 bands for both channels, plus 5 for the left only and 5 for the right only (*Channel* menu), if one side needs
  its own correction.
- On the graph: tap a dot to see its values, hold it to select it and, without lifting the finger, drag it. Keep two fingers
  on the graph and pinch to change the Q (how wide the band is). The knobs under the graph set Hz, dB and Q step by step:
  turn them moving sideways (or hold one a moment first); a quick swipe up or down just scrolls the page.
  ↶ undoes the last change.
- ↺ next to the band's filter resets that band (hold it). ↺ next to *Channel*, held for 3 seconds, resets the whole
  equalizer: all the bands and the preamp. The effects stay as they are.
- *Preamp*: lowers the level before the EQ so nothing clips. *Auto* does it by itself and learns from the real peaks
  of your music.
- *A/B*: switches between with and without EQ at the same loudness, so you hear the EQ and not just "louder".
- Presets: save, load and delete your settings.
- *AutoEq / Equalizer APO*: paste the profile of your headphones (the `ParametricEQ.txt` file from AutoEq) and press
  *Import*. *Export current settings* gives you yours as text.

## Effects

Three knobs. At 0 they are off and the sound is untouched. They are off in pure bit-perfect.

- **Bass:** more bass in 3 steps (+4, +7, +10 dB), shaped like the Harman 2025 bass shelf (80 Hz). It lowers the rest instead of raising the bass, so nothing clips.
- **Tube:** the soft harmonics of a single-ended valve amplifier, in 3 steps.
- **Stage:** below 0 it's a crossfeed (each ear also hears a bit of the other channel: nice with headphones and with
  old records that put instruments hard left and right). Above 0 the stage gets wider.

The app never normalizes the volume: you hear the record as it is. The only exception is bedtime mode, which fades
out.

## Other settings

- *Bedtime mode*: the music fades out and stops after 30 to 120 minutes.
- At the end of an album or a playlist, go on with the next one.
- Language (*ITA · ENG · 中文*), theme (dark, light, automatic), player in the cover's colours, animations, touch
  vibration, how sensitive the EQ graph is.

## Privacy

- The app can't connect to the internet and doesn't send anything to anyone.
- It only reads the music folders you choose, and the USB DAC after you allow it. No access to contacts, photos,
  location, microphone and so on.
- Library, covers and settings stay on the phone. They aren't backed up and go away when you uninstall the app.
- It keeps a small technical log on the phone (connected DAC, errors), only for the diagnostics. Sometimes it holds
  the name of a track that didn't start or of a folder it couldn't read. *Clear event log* deletes it.
- *Check for updates* opens the releases page in your browser. The browser visits GitHub, not the app.

## Something wrong?

*Settings → Diagnostics → Copy / send diagnostics* puts in a text what happened (phone, Android version, DAC, audio
settings, log). You can read it first, then attach it to an [issue](../../issues), in English or Italian.

## Is it the original?

On the [release page](../../releases/latest), next to the APK, GitHub shows its fingerprint (`sha256:…`). On a PC,
in PowerShell, `Get-FileHash .\DSP-Audio-Player-*.apk` must give the same value. Every official version is signed
with the same certificate (SHA-256
`48:AD:EC:9B:4B:B3:EA:E4:C1:CA:04:CC:10:51:4A:86:A4:EB:93:31:EB:F0:0C:60:8F:EA:81:DD:1D:8A:8F:DC`) and the app
checks it when it starts: a modified copy doesn't open.

## License

Free: you can download it, use it and share it as it is. It can't be sold, modified or shared under another name.
The source code isn't public. Full text: [LICENSE.txt](LICENSE.txt). The open-source parts it uses (Apache 2.0,
SIL Open Font License 1.1, MIT) are listed in the app: *Settings → About → Licenses*.

---

<a name="italiano"></a>
# Italiano

Un lettore musicale per Android, pensato per ascoltare con un DAC USB. Suona i file musicali del telefono con un
equalizzatore parametrico e qualche effetto e, con un DAC USB, può mandare il suono **bit-perfect**, senza che
Android lo tocchi.

Gratis, senza pubblicità, senza account, e non può collegarsi a internet. Funziona da Android 7.0, anche sui DAP.

👉 **[Scarica l'ultima versione](../../releases/latest)** (il file `.apk`)

## Installazione

1. Scarica l'`.apk` sul telefono e aprilo.
2. Se Android lo chiede, consenti l'installazione da quella fonte (browser o gestore file).
3. Premi **Installa**. Se Play Protect dice che l'app è sconosciuta: *Altri dettagli* → *Installa comunque*. Capita
   con tutte le app che non arrivano dal Play Store.

Per aggiornare, installa la nuova versione sopra la vecchia: libreria, playlist e impostazioni restano.

## Primi passi

- **Aggiungi la musica:** *Impostazioni → Cartelle della musica → + Aggiungi cartella* (oppure *+ File singoli*).
  L'app legge soltanto quelle cartelle, non le modifica mai. *Aggiorna* le rilegge dopo che hai aggiunto file nuovi.
- **Schermata iniziale:** *Album*, *Brani* e *Playlist*, e gli album ascoltati di recente. L'ingranaggio
  apre le impostazioni.
- **Libreria:** *Album*, *Brani* e *Playlist*, con la ricerca e l'ordine degli album (artista, titolo, anno). Le
  playlist (`.m3u`, `.m3u8`, `.pls`) che hai nelle cartelle compaiono da sole. Puoi modificarle nell'app (il file sul
  telefono resta com'è) o crearne di nuove. Una cartella fatta di brani sparsi di tanti album, o senza tag dell'album e che
  non sembra un album (brani numerati con una copertina, un solo artista o un nome tipo «Artista - Album»), diventa una
  playlist col nome e la copertina della cartella (*Dalle cartelle*). Le cartelle col nome di un formato (*FLAC*,
  *MP3 320*, *DSD64*...) prendono il nome della cartella che le contiene.
- **Ascoltare un brano:** toccalo. I ⋮ accanto lo aggiungono alla coda o a una playlist.
- **Formati:** FLAC, ALAC, WAV, AIFF, WavPack, DSD (DSF/DFF), MP3, AAC, Ogg, Opus. I file Dolby (Atmos, Digital Plus)
  suonano solo se il telefono ha il decoder Dolby. Suonano a 2 canali, con il tuo EQ e i tuoi effetti come gli altri
  brani. Se il telefono ha il suo Dolby, si accende da solo con
  questi brani e il tuo EQ continua a funzionare.
- **Lettore:** tocca la barra in basso. Sotto i comandi: la coda (cosa viene dopo), *EQ ed effetti* e (i) *Segnale e
  uscita* (solo i dati di brano, motore e DAC). *Segnale e uscita* completo, con volume, picco e modalità del DAC, sta
  in cima alla pagina dell'EQ: un tocco lo apre e lo chiude. Lo sfondo prende i colori della copertina; si può spegnere in
  *Impostazioni → Interfaccia*.

## Con un DAC USB

Collega il DAC (USB-C, o con un adattatore OTG) e l'app ti chiede come usarlo:

- **Normale (mixer di Android):** come qualsiasi altra app; equalizzatore ed effetti funzionano. Android può cambiare
  la frequenza di campionamento. Di base la conversione la fa l'app, con un convertitore di alta qualità;
  in *Impostazioni → Riproduzione → Ricampionamento* puoi lasciarla ad Android.
- **Bit-perfect puro:** il file arriva al DAC identico, alla sua frequenza. Equalizzatore ed effetti sono spenti.
  I file DSD passano in DSD nativo se il tuo DAC lo supporta, altrimenti come DoP. Se il DAC non accetta né l'uno
  né l'altro (per esempio il DSD256 su un DAC che in DoP arriva solo al DSD128), l'app lo converte in PCM e te lo dice.
- **Bit-perfect + Equalizzatore:** il driver USB dell'app, con il tuo equalizzatore e i tuoi effetti, e niente altro
  in mezzo.

Tornando in *Normale* dopo il bit-perfect, l'app prima chiede conferma: alcuni telefoni non si accorgono che il DAC è
tornato ad Android e restano muti. In quel caso stacca e ricollega il DAC (l'app resta in *Normale* senza chiedere).

In *Bit-perfect + Equalizzatore* c'è anche il tasto **Filtro 20 kHz**, sotto il menu (all'inizio spento). Dopo il tuo
equalizzatore taglia di netto tutto quello che sta sopra i 20 kHz e alza la frequenza fino a 8 volte (352,8 o 384 kHz,
fin dove arriva il tuo DAC), così ai filtri del DAC non resta quasi niente da fare. Abbassa anche il livello di 3,5 dB
fissi: l'onda tra un campione e l'altro può superare il massimo, e molti DAC la tagliano. Consuma un po' più di
batteria e il suono non è più bit-perfect (la riga *Motore* lo dice).

Lo stesso interruttore funziona anche in *Normale*, nello stesso posto: altoparlante, jack cuffie, DAC USB in
*Normale* (senza DAC sta sotto *Segnale e uscita*, nella pagina EQ). Lì la frequenza sale solo fin dove lo permette l'uscita di Android (spesso 48 kHz sui
telefoni, di più su molti lettori musicali). Col Bluetooth si spegne da solo: le cuffie ricomprimono comunque il suono.

Nelle due modalità bit-perfect i tasti del volume del telefono muovono il volume del DAC. **A ogni collegamento parte
basso** (−50 dB, o il minimo del DAC): alzalo con i tasti.

La riga *Motore* sotto la copertina ti dice se il suono è davvero bit-perfect e, se no, perché. Per esempio, se il
DAC non accetta la frequenza di un brano, l'app la converte e lo scrive.

Puoi cambiare modalità quando vuoi dal menu *Modalità DAC USB* in *Segnale e uscita* (in cima alla pagina dell'EQ), con
il DAC collegato.

## Equalizzatore

È in *EQ ed effetti*, che si apre dal lettore come pagina a sé.

- *Modalità DSP*: *Bypass* (spento) o *Equalizzatore parametrico*.
- 10 bande per entrambi i canali, più 5 solo per il sinistro e 5 solo per il destro (menu *Canale*), se un lato ha
  bisogno di una correzione sua.
- Sul grafico: tocca un pallino per vederne i valori, tienilo premuto per selezionarlo e, senza staccare il dito,
  trascinalo. Con due dita ferme sul grafico, allarga o stringi per cambiare il Q (quanto è larga la banda). Le manopole
  sotto il grafico regolano Hz, dB e Q a scatti: girale muovendo il dito di lato (o tienile premute un attimo); un
  movimento veloce in su o in giù fa solo scorrere la pagina. ↶ annulla l'ultima modifica.
- ↺ accanto al filtro azzera quella banda (tienilo premuto). ↺ accanto a *Canale*, tenuto premuto 3 secondi, azzera
  tutto l'equalizzatore: tutte le bande e il preamp. Gli effetti restano come sono.
- *Preamplificazione*: abbassa il livello prima dell'equalizzatore, così niente satura. *Auto* lo fa da sola e
  impara dai picchi veri della tua musica.
- *A/B*: passa da con a senza equalizzatore allo stesso volume percepito, così senti l'equalizzazione e non solo
  "più forte".
- Preset: salva, carica ed elimina le tue impostazioni.
- *AutoEq / Equalizer APO*: incolla il profilo delle tue cuffie (il file `ParametricEQ.txt` di AutoEq) e premi
  *Importa*. *Esporta impostazioni attuali* ti dà le tue come testo.

## Effetti

Tre manopole. A 0 sono spente e il suono resta intatto. In bit-perfect puro sono spente.

- **Bass:** più bassi in 3 scatti (+4, +7, +10 dB), con la forma dei bassi Harman 2025 (80 Hz). Abbassa il resto invece di alzare i bassi, così niente satura.
- **Tube:** le armoniche morbide di un amplificatore a valvole single-ended, in 3 scatti.
- **Stage:** sotto lo 0 è un crossfeed (ogni orecchio sente anche un po' dell'altro canale: utile in cuffia e con i
  dischi vecchi che mettono gli strumenti tutti a destra o tutti a sinistra). Sopra lo 0 la scena si allarga.

L'app non normalizza mai il volume: senti il disco com'è. L'unica eccezione è la modalità nanna, che sfuma.

## Altre impostazioni

- *Modalità nanna*: la musica sfuma e si ferma dopo 30–120 minuti.
- Alla fine di un album o di una playlist, continua con il successivo.
- Lingua (*ITA · ENG · 中文*), tema (scuro, chiaro, automatico), lettore con i colori della copertina, animazioni,
  vibrazione al tocco, sensibilità del grafico dell'equalizzatore.

## Privacy

- L'app non può collegarsi a internet e non manda niente a nessuno.
- Legge solo le cartelle di musica che scegli tu, e il DAC USB dopo il tuo consenso. Nessun accesso a contatti, foto,
  posizione, microfono e simili.
- Libreria, copertine e impostazioni restano sul telefono, non finiscono nei backup e spariscono disinstallando
  l'app.
- Tiene sul telefono un piccolo registro tecnico (DAC collegato, errori), solo per la diagnostica. A volte contiene
  il nome di un brano che non è partito o di una cartella che non si è letta. *Svuota registro eventi* lo cancella.
- *Cerca aggiornamenti* apre la pagina delle versioni nel tuo browser: è il browser a visitare GitHub, non l'app.

## Qualcosa non va?

*Impostazioni → Diagnostica → Copia / invia diagnostica* mette in un testo cosa è successo (telefono, versione di
Android, DAC, impostazioni audio, registro). Puoi leggerlo prima, poi allegalo a una segnalazione in
[Issues](../../issues), anche in italiano.

## È l'originale?

Nella [pagina della release](../../releases/latest), accanto all'APK, GitHub mostra l'impronta (`sha256:…`). Su un
PC, in PowerShell, `Get-FileHash .\DSP-Audio-Player-*.apk` deve dare lo stesso valore. Ogni versione ufficiale è
firmata con lo stesso certificato (SHA-256 `48:AD:EC:9B:…:8A:8F:DC`) e l'app lo controlla all'avvio: una copia
modificata non si apre.

## Licenza

Gratis: puoi scaricarla, usarla e condividerla così com'è. Non può essere venduta, modificata o diffusa con un altro
nome. Il codice sorgente non è pubblico. Testo completo: [LICENSE.txt](LICENSE.txt). Le parti open source che usa
(Apache 2.0, SIL Open Font License 1.1, MIT) sono elencate nell'app: *Impostazioni → Informazioni → Licenze*.
