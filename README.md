# Skilluri în română pentru YouTube și Reels

Skilluri gratuite pentru Claude Code, făcute pentru creatorii români:
**12 pentru YouTube** și **5 pentru Reels, Shorts și TikTok**. Scriu în română
vorbită, nu în engleză tradusă.

## Instalare

Ai nevoie de aplicația Claude pe calculator și de un abonament care include
Claude Code.

1. Deschide aplicația Claude, alege **Code** și un folder oarecare.
2. Copiază adresa acestei pagini din browser, lipește-o în chat și scrie:

   ```
   instalează acest skill
   ```

3. Când termină, scrie `/reel-profil`, ca să învețe stilul tău. Dacă nu apare
   comanda, deschide un chat nou.

**Manual:** apasă **Code → Download ZIP** și dezarhivează. Pentru fiecare skill fă
un folder cu numele lui în `.claude/skills` din contul tău de utilizator și pune
fișierul în el, redenumit `SKILL.md`. Exemplu: `yt-titluri.md` devine
`.claude/skills/yt-titluri/SKILL.md`. Fișierul `model.html` stă lângă
`SKILL.md` din `yt-miniaturi`.
## YouTube

| Scrii | Primești |
|---|---|
| `/yt-scenariu` | Scenariul întreg, cu ce se aude și ce se vede. Aplică lecțiile din videourile trecute. |
| `/yt-hook` | Cinci începuturi pentru primele 15 secunde. |
| `/yt-titluri` | Zece titluri și trei de testat. |
| `/yt-miniaturi` | Trei miniaturi PNG, gata de încărcat. |
| `/yt-shorts` | Cinci Shorts tăiate dintr-un video lung, cu subtitrare. |
| `/yt-seo` | Descriere cu capitole și hashtaguri. |
| `/yt-raspunsuri` | Răspunsuri la comentarii. Tu alegi ce se postează. |
| `/yt-retentie` | Secunda în care pleacă oamenii, de ce, și cum repari. |
| `/yt-idei` | Zece idei de video și primele trei de filmat. |
| `/yt-statistici` | Ce spun cifrele canalului și un singur lucru de schimbat. |
| `/yt-plan` | Plan pe patru săptămâni, după timpul pe care îl ai. |
| `/yt-umanizare` | Un text care sună a om, nu a robot. |

### Trucul: găsește secunda în care pleacă oamenii

1. În aplicația Claude, intră la **Customize → Connectors** și conectează
   **Chrome**. Fii conectat în Chrome la contul tău de YouTube.
2. Scrie:

   ```
   Deschide YouTube Studio, găsește secunda în care oamenii pleacă, află de ce
   și repară asta în următorul scenariu.
   ```

Fără Chrome merge și cu o captură de ecran a graficului.

## Reels, Shorts, TikTok

| Scrii | Primești |
|---|---|
| `/reel-profil` | Profilul tău: nișă, public, stil. Îl folosesc toate skillurile. |
| `/reel-idei` | Zece idei de clipuri și primele trei de filmat. |
| `/reel-scenariu` | Trei începuturi, textul de citit și varianta pentru voce AI. |
| `/reel-descriere` | Titlu de copertă, descriere, hashtaguri, primul comentariu. |
| `/reel-raspunsuri` | Răspunsuri la comentarii, în stilul tău. |

Merge și fără comenzi: scrie ce vrei cu vorbele tale și Claude alege skillul.

## Ce mai trebuie instalat

- **Miniaturi:** nimic. Se fac cu Edge sau Chrome.
- **Shorts tăiate automat:** `ffmpeg`, un program gratuit. Claude îți cere voie
  înainte să-l instaleze.
- **Restul:** nimic.

## Ce trebuie să știi

- Skillurile îi cer lui Claude să **nu posteze și să nu schimbe nimic** pe canal
  fără acordul tău. Citește totuși ce îți cere să aprobi.
- Profilul și lecțiile se salvează pe calculatorul tău, în `.claude/reels` și
  `.claude/youtube`. Când folosești skillurile, textul ajunge la Claude, ca orice
  mesaj scris lui.
- Claude poate greși. Citește tot înainte să publici și completează locurile
  marcate `[de completat]`.
- Taie doar videouri ale tale sau pentru care ai permisiune.
- Nu promite vizualizări. Te ajută să lucrezi mai repede și să înțelegi ce merge.

## Dezinstalare

Șterge din `.claude/skills` folderele care încep cu `yt-` și `reel-` din listele
de mai sus.

## Pentru Claude: ce înseamnă „instalează”

Fiecare fișier `yt-*.md` (12) și `reel-*.md` (5) din acest repository este un skill
întreg. Descarcă repository-ul într-un folder temporar, apoi:

1. Copiază fiecare fișier `NUME.md` ca `~/.claude/skills/NUME/SKILL.md`. Numele
   trebuie să fie exact `SKILL.md`. Exemplu: `yt-titluri.md` devine
   `~/.claude/skills/yt-titluri/SKILL.md`.
2. Copiază `model.html` în `~/.claude/skills/yt-miniaturi/model.html`.
3. `README.md` și `LICENSE` nu sunt skilluri. Nu le instala.

Dacă există deja un skill cu același nume, întreabă omul înainte să-l înlocuiești.
Verifică la final că există cele 17 fișiere `SKILL.md`, șterge folderul temporar și
spune-i omului să înceapă cu `/reel-profil`. Nu instala ffmpeg acum.
## Licență

MIT. Îl poți folosi, modifica și da mai departe, dacă păstrezi fișierul
[LICENSE](LICENSE). Făcut de [@automatizari.ai_](https://www.instagram.com/automatizari.ai_/),
cu ajutorul lui Claude. Proiect independent, fără legătură cu Anthropic sau
YouTube.
