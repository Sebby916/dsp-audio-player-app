# DSP Audio Player

**A hi-fi music player for Android, made for USB DACs.**
It plays your music files with a parametric equalizer and, with a USB DAC, can send the sound **bit-perfect**, without Android touching it.

**No internet:** the app doesn't have the permission to connect to the internet. No account, no ads, no data collected.

*Versione italiana più sotto · [Italian version below](#italiano)*

## Download

👉 **[Download the latest version](../../releases/latest)** (`.apk` file)

## What it does

- **Bit-perfect USB output** with its own USB Audio driver: the file reaches the DAC exactly as it is, at its own sample rate. **Native DSD** (DoP).
- **DAC hardware volume** controlled with the phone's volume keys.
- **Parametric equalizer** with 64-bit processing: 10 bands for both channels plus 5 for each channel on its own,
  an interactive graph (move the bands with your finger) and knobs for Hz, dB and Q; import of **AutoEq** profiles.
  The graph always shows the real curve of the engine, checked by automatic tests at every build.
- **Effects**: **Bass** (low shelf), **Tube** (the harmonics of a single-ended valve amplifier) and **Stage**
  (crossfeed for headphones, or a wider stage). Automatic preamp so nothing clips. No loudness normalization.
- **Library** by albums, tracks and folders, with covers; playlists (`.m3u`, `.m3u8`, `.pls`) that can be edited in the app.
- **Bedtime mode**: the music fades out gently and stops at the time you choose. Background playback, on-screen volume bar.
- **Diagnostics** to understand what your phone and DAC support.
- Interface in **English**, **Italian** and **Simplified Chinese**; **dark**, **light** or **automatic** theme.
- Works on old devices too: **Android 7.0 or newer**, also on DAPs (digital audio players).

## How to install

1. Download the `.apk` file on your phone.
2. Open it. Android asks to **allow installation from this source** (browser or file manager): allow it.
3. Press **Install**.

> **Play Protect warns about an unknown app?** Press *More details* → *Install anyway*.
> This happens with apps installed outside the Play Store.

**Updates:** install the new version over the old one. Library, playlists and settings are kept.

## Check that the app is the original

- **The file:** on the [release page](../../releases/latest), next to the APK, GitHub shows its fingerprint (`sha256:…`).
  On a PC, in PowerShell: `Get-FileHash .\DSP-Audio-Player-*.apk` must give the same value. If it's different, don't install it.
- **The signature:** every official version is signed with the same certificate, SHA-256
  `48:AD:EC:9B:4B:B3:EA:E4:C1:CA:04:CC:10:51:4A:86:A4:EB:93:31:EB:F0:0C:60:8F:EA:81:DD:1D:8A:8F:DC`.
  The app checks it by itself at startup: a modified copy refuses to start.

## Requirements

| | |
|---|---|
| System | Android 7.0 or newer |
| Bit-perfect | a USB DAC (USB-C or OTG adapter) |
| Internet | not used |

## Issues and suggestions

Found a problem or have an idea? Open an issue in the **[Issues](../../issues)** section (English or Italian).
If it's about a DAC, attach the diagnostics copied from the app (*Settings → Diagnostics*).

## License

DSP Audio Player is **free**: you can download, use and share it unmodified. It may not be sold, modified or
redistributed under another name. The source code is not public. Full text: [LICENSE.txt](LICENSE.txt).

The app includes open-source components (Apache License 2.0, SIL Open Font License 1.1, MIT), listed with their
licenses in the app: *Settings → About → Licenses*.

---

<a name="italiano"></a>
## Italiano

**Un lettore musicale hi-fi per Android, pensato per i DAC USB.** Riproduce i tuoi file musicali con un equalizzatore parametrico e, con un DAC USB, può mandare il suono **bit-perfect**, senza che Android lo modifichi.

**Niente internet:** l'app non ha il permesso di collegarsi a internet. Niente account, niente pubblicità, nessun dato raccolto.

**Cosa fa:** uscita USB bit-perfect con un driver USB proprio, DSD nativo (DoP); volume hardware del DAC con i tasti del telefono; equalizzatore parametrico a 64 bit (10 bande comuni + 5 per canale, grafico da toccare e manopole) con import dei profili **AutoEq**; effetti **Bass**, **Tube** (le armoniche di un amplificatore a valvole) e **Stage** (crossfeed o scena più ampia), senza normalizzazione del volume; libreria per album, brani e cartelle con copertine; playlist modificabili; modalità nanna (la musica sfuma e si spegne all'ora scelta); diagnostica; interfaccia in italiano, inglese e cinese semplificato, tema scuro, chiaro o automatico. Funziona da **Android 7.0** in su, anche sui DAP.

**Come si installa:** scarica l'`.apk` da **[Releases](../../releases/latest)** sul telefono, aprilo, consenti l'installazione da questa fonte e premi **Installa**. Se Play Protect avvisa che l'app è sconosciuta: *Altri dettagli* → *Installa comunque*.
Per aggiornare, installa la nuova versione sopra la vecchia: libreria, playlist e impostazioni restano.

**Per controllare che sia l'originale:** nella pagina della release, accanto all'APK, GitHub mostra l'impronta (`sha256:…`); su un PC, in PowerShell, `Get-FileHash .\DSP-Audio-Player-*.apk` deve dare lo stesso valore. Ogni versione ufficiale è firmata con lo stesso certificato (SHA-256 `48:AD:EC:9B:…:8A:8F:DC`) e l'app lo controlla da sola all'avvio: una copia modificata non parte.

L'app è **gratuita**: puoi scaricarla, usarla e condividerla senza modificarla. Non può essere venduta, modificata o ridistribuita con un altro nome. Il codice sorgente non è pubblico.
Per segnalazioni e suggerimenti: **[Issues](../../issues)**, anche in italiano.
