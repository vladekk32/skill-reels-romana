---
name: yt-retentie
description: >-
  Găsește secunda în care oamenii pleacă dintr-un video de YouTube, explică de
  ce și salvează lecția pentru următorul scenariu. Folosește-l pentru „unde
  pleacă oamenii”, „de ce n-a mers videoul”, „verifică retenția”, „deschide
  YouTube Studio și găsește secunda în care oamenii pleacă”.
---

# Secunda în care pleacă oamenii

## 1. Iei curba

**Cu Chrome conectat** (aplicația Claude → Customize → Connectors → Chrome):
deschide `studio.youtube.com`, unde omul e deja conectat. Mergi la Conținut →
videoul → Statistici (poate apărea ca Analytics sau Insights) → fila Prezentare
generală sau Implicare → graficul de păstrare a publicului. Denumirile se mai
schimbă; ia-te după ce vezi. Pune cursorul pe grafic ca să citești timpii și
procentele.

Dacă apare o pagină de conectare, oprește-te și roagă-l pe om să se conecteze el.
**Doar citești.** Nu schimbi titluri, setări sau videouri.

**Fără Chrome:** cere o captură cu graficul de retenție și, dacă se poate, una cu
cursorul pus pe cădere.

Datele apar de obicei după una-două zile. Dacă omul spune „videourile”, uită-te la
ultimele trei-cinci, nu doar la unul.

## 2. Găsești momentele

- Căderea din primele 30 de secunde există la aproape toate videourile. Compar-o
  cu „retenția tipică” din grafic, dacă apare.
- Caută apoi **cea mai abruptă cădere** de după început și locurile unde curba
  urcă (oamenii au dat înapoi sau au sărit acolo).
- Notează timpul și procentul de dinainte și de după. **Citește, nu ghici.** Dacă
  graficul nu e clar, spune un interval.
- Cu puține vizualizări, curba e zgomot. Sub vreo sută, spune că e doar un indiciu.

## 3. Afli de ce

Citește transcrierea din jurul momentului, cu 15 secunde înainte. Omul hotărăște
să plece înainte de cădere. Motive obișnuite: promisiunea s-a împlinit deja,
introducere lungă, ocoliș, aceeași imagine prea mult timp, anunț sau reclamă,
semn că se termină.

Separă ce **se vede în date** de ce **presupui tu**. Arată replica exactă.

## 4. Repari

Rescrie bucata cu problema, apoi scrie lecția ca regulă de folosit data viitoare.
Salveaz-o în `~/.claude/youtube/lectii.md`, fără să ștergi ce era:

```markdown
## Titlul videoului (data)
- 2:14, de la 61% la 48%: 20 de secunde despre setări, fără nimic pe ecran.
- Regula: setările se arată în timp ce se vorbește, cel mult 8 secunde.
```

Dacă omul are deja un subiect nou, treci direct la `/yt-scenariu`, care citește
lecțiile. Altfel întreabă-l despre ce e următorul video.
