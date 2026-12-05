# 🎬 Sottotitoli Facili

> Parte di **[FreeShelf](https://freeshelf-it.github.io)**: programmi gratis per tutti.

**Usalo subito: [freeshelf-it.github.io/sottotitoli-facili](https://freeshelf-it.github.io/sottotitoli-facili/)**

Sottotitoli automatici **gratis e privati**: carichi un video o un audio, l'intelligenza artificiale lo trascrive e crea i sottotitoli **direttamente nel tuo browser**. Il file non viene caricato su nessun server.

## Cosa fa

- Trascrive **italiano e altre lingue** (le principali nel menu, più il riconoscimento automatico), oppure **traduce in inglese**.
- Due livelli: **Veloce** (Whisper base, circa 80 MB) e **Precisa** (Whisper small, circa 250 MB, meno errori). Il modello si scarica una sola volta e resta nel browser.
- **Righe brevi** per i video dei social: le frasi lunghe vengono divise in sottotitoli più corti.
- **Editor**: vedi i sottotitoli sul video mentre lo guardi, correggi le parole, elimini quelli inutili, clicchi sull'orario per sentire quel punto.
- Esporta in **SRT** (YouTube, CapCut, Premiere, VLC…), **VTT** o **testo semplice**, oppure copia il testo.

## Come funziona dentro

- [Whisper](https://github.com/openai/whisper) di OpenAI (licenza MIT), nella versione convertita da [onnx-community](https://huggingface.co/onnx-community) su Hugging Face.
- [Transformers.js](https://github.com/huggingface/transformers.js) di Hugging Face (licenza Apache 2.0) lo fa girare nel browser, tramite ONNX Runtime Web (licenza MIT). Il calcolo avviene in un worker separato, così la pagina resta reattiva.
- [coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker) (licenza MIT) abilita l'uso di più processori, così la trascrizione è più veloce.

ONNX Runtime è incluso nella cartella `vendor/` (licenze in `vendor/LICENZE.txt`); Transformers.js si carica in versione fissa (4.3.2) dal CDN jsDelivr e il modello Whisper si scarica la prima volta da Hugging Face. **Il tuo video o audio invece non viene mai inviato**: resta sul tuo dispositivo.

## Tempi indicativi

Con "Veloce", un computer recente impiega di solito meno della durata del video. "Precisa" è circa 3 volte più lenta. Su un computer di prova molto lento, una clip di 11 secondi è stata trascritta in circa 7 secondi con il modello veloce.

## Limiti

- File fino a circa **30–45 minuti** per volta: oltre, il browser può esaurire la memoria. I file lunghi vanno divisi in parti.
- La trascrizione automatica **può sbagliare**, soprattutto con rumore, musica alta, dialetti o più persone che parlano insieme: rileggi sempre i sottotitoli.
- Per ora i sottotitoli non vengono "stampati" dentro il video: si scarica il file SRT da caricare su YouTube o nell'app di montaggio.

## Licenza

[MIT](LICENSE): libero da usare, modificare e condividere. Fornito "così com'è", senza garanzie.
