# PDF & Foto → Markdown

Web app mobile-first installabile su iPhone tramite Safari e pubblicabile su GitHub Pages.

## Funzioni
- PDF testuali: estrazione testo con PDF.js
- PDF scansionati: render pagina e OCR con Tesseract.js
- Foto: OCR su immagini supportate dal browser
- Più file in un'unica elaborazione
- Output Markdown modificabile, copia e condivisione/salvataggio `.md`
- Elaborazione nel browser; nessun upload applicativo a un backend

## Pubblicazione su GitHub Pages
1. Crea un repository GitHub (es. `pdf-markdown-ocr`).
2. Carica `index.html`, `manifest.json` e `icon.svg` nella root.
3. Vai in **Settings → Pages**.
4. In **Build and deployment**, seleziona `Deploy from a branch`.
5. Seleziona branch `main` e cartella `/ (root)`, quindi salva.
6. Apri l'URL Pages su iPhone con Safari → Condividi → **Aggiungi alla schermata Home**.

## Librerie
- PDF.js 4.10.38 (CDN jsDelivr)
- Tesseract.js 5 (CDN jsDelivr)

## Limiti
- La prima apertura richiede connessione per scaricare librerie e modelli OCR.
- Il riconoscimento dipende dalla qualità della scansione e dalla lingua; OCR configurato per italiano e inglese.
- HEIC funziona solo se il browser riesce a decodificarlo.
- Il Markdown è una conversione testuale di base: layout complessi, tabelle e colonne possono richiedere revisione.
- GitHub Pages serve i file dell'app; i documenti scelti restano nel browser e non vengono inviati al repository.
