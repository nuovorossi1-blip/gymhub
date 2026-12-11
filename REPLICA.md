# REPLICA - istruzioni per l'LLM che attiva "GymHub (app allenamento, web + Android)" su un PC nuovo

Sei un assistente (Claude, Codex, agy...) e l'utente ti ha chiesto di rendere attivo questo
progetto su una postazione nuova. Segui i passi in ordine. Dove c'è **CHIEDI**, fermati e chiedi
all'utente; non inventare valori. Rispondi in italiano, passo passo, in parole semplici.

Regole:
- Mai leggere, stampare o scrivere nei file valori di chiavi o token: controlla solo se una variabile
  esiste (`[string]::IsNullOrEmpty([Environment]::GetEnvironmentVariable("NOME","User"))`).
- Non chiedere mai di incollare una chiave in chat: l'utente la salva come variabile utente di Windows
  (icona "Collega account" se c'è, altrimenti `[Environment]::SetEnvironmentVariable("NOME","valore","User")`
  scritto da lui in PowerShell).
- Prima di costi o cambi su servizi esterni chiedi conferma.
- Codice: `gh auth login -h github.com --web` se serve (il codice si conferma su
  https://github.com/login/device, anche dal telefono), poi
  `git clone https://github.com/nuovorossi1-blip/gymhub` dentro `C:\Users\<utente>\Remoto\progetti`.

## Cosa fa
App web statica (Vite) pubblicata su **GitHub Pages** con dominio `gymhub.redapp.dev` (CNAME con proxy
Cloudflare), più APK Android costruito da GitHub Actions. Nessun server sul PC e nessuna chiave.
"Rendere attivo" su un PC nuovo vuol dire poterlo sviluppare, provare e pubblicare da lì.

## Passi
1. **Programmi**: Node.js 22, Git, GitHub CLI. Per i test nel browser: `npx playwright install chromium`.
   Per l'APK in locale (facoltativo): JDK 21 e Android SDK.
2. `npm ci`, poi `npm run dev` → `http://127.0.0.1:3187`.
3. **Prove**: `npm test`, `npm run test:e2e`, `npm run build`.
4. **Pubblicazione web**: un push su `main` pubblica da solo su GitHub Pages (workflow `pages.yml`;
   i file `.md` non fanno partire niente). **CHIEDI** l'ok prima di pubblicare.
5. **APK**: si costruisce su GitHub con un tag `v*` o da Actions → Android → Run workflow (non serve il PC).
6. **Dominio**: già configurato su GitHub Pages e Cloudflare, non dipende dal PC. Da controllare solo se
   l'utente cambia dominio (record CNAME in Cloudflare verso l'indirizzo GitHub Pages dell'account, `<account>.github.io`).
7. I dati degli utenti stanno nel loro browser/telefono: non c'è niente da copiare dal PC vecchio.
