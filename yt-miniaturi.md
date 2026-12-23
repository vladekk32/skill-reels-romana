---
name: yt-miniaturi
description: >-
  Face trei miniaturi de YouTube diferite, ca imagini PNG gata de încărcat și
  de testat, cu text în română și, dacă vrea omul, cu poza lui. Folosește-l
  pentru „fă-mi miniatura”, „thumbnail”, „trei miniaturi de testat”.
---

# Trei miniaturi de testat

Le desenezi din `model.html`, aflat lângă acest fișier, și le transformi în
imagini cu browserul deja instalat. Nu e nevoie de alte programe.

## 1. Ideea

Pornește de la titlu. Alege **trei idei diferite**, nu trei culori:

- `mare`: două-trei cuvinte uriașe;
- `contrast`: două jumătăți, înainte și după, greșit și corect;
- `obiect`: un simbol sau poza omului, cu puține cuvinte.

Cel mult **patru cuvinte** pe fiecare, altele decât cele din titlu. Dacă omul
vrea să apară, cere calea către o poză de-a lui. Nu folosi poze cu alți oameni
sau de pe internet fără să știi că are voie.

## 2. Fișierele

Fă un folder `miniaturi` în folderul de lucru. Copiază acolo `model.html` de trei
ori: `1.html`, `2.html`, `3.html`. În fiecare schimbă **doar** blocul `DATE` de la
început. Poza se copiază în același folder și se scrie doar numele ei.

## 3. Imaginile

Windows, PowerShell (Edge există pe orice Windows 10 sau 11):

```powershell
$edge = "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe"
$dir = (Resolve-Path .\miniaturi).Path
$temp = Join-Path $env:TEMP "miniaturi-profil"
foreach ($n in 1..3) {
  $url = ([Uri]"$dir\$n.html").AbsoluteUri
  Start-Process $edge -Wait -ArgumentList "--headless=new --disable-gpu --hide-scrollbars --user-data-dir=`"$temp`" --window-size=1280,720 --force-device-scale-factor=2 --virtual-time-budget=3000 --screenshot=`"$dir\$n.png`" `"$url`""
}
```

Pe Mac, aceleași opțiuni cu
`"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"`. Dacă nu găsești
niciun browser, spune-i omului să deschidă fișierele și să facă o captură.

## 4. Te uiți la ele

Deschide fiecare PNG și verifică: textul se citește și când imaginea e mică, nu
e tăiat, diacriticele apar, colțul din dreapta jos e liber (acolo YouTube pune
durata). Repară și refă până sunt bune. Abia apoi le arăți.

Spune ce testează fiecare și că se încarcă din YouTube Studio, la „Test A/B”, dacă
apare la contul lui. Nu le încărca tu fără să ceară.
