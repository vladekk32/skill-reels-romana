---
name: yt-shorts
description: >-
  Alege cinci momente bune dintr-un video lung și le taie în cinci Shorts
  verticale, cu subtitrare. Folosește-l pentru „fă-mi Shorts din videoul
  ăsta”, „taie videoul”, „clipuri scurte din podcast”.
---

# Cinci Shorts dintr-un video lung

## De ce ai nevoie

- **Fișierul video**, de pe calculator. Doar materiale ale omului sau pentru care
  are permisiune. Nu descărca videourile altora.
- **Transcrierea cu timpi** (`.srt` sau `.vtt`). Se poate descărca din YouTube
  Studio, la Subtitrări, pentru videourile proprii.
- **ffmpeg**, un program gratuit. Verifică cu `ffmpeg -version`. Dacă lipsește,
  explică-i omului ce e și **cere-i voie** înainte să instalezi. Pe Windows:
  `winget install --id Gyan.FFmpeg -e`, pe Mac: `brew install ffmpeg`. După
  instalare poate fi nevoie de un chat nou.

Dacă omul nu vrea ffmpeg, faci doar pașii 1 și 2, iar el taie în orice editor.

## 1. Alegi momentele

Citește toată transcrierea. Un moment bun se înțelege fără restul videoului,
începe direct și se termină cu o concluzie. Ținta e 20–50 de secunde; YouTube
acceptă până la trei minute. Dacă nu sunt cinci momente bune, dă mai puține și
spune asta.

## 2. Arăți lista înainte de tăiat

Tabel: numărul, de la–până la, prima propoziție, titlul, de ce merge singur.
Așteaptă acordul omului.

## 3. Tai

Lucrează într-un folder nou, `shorts`. Nu modifica fișierul original.

Pentru fiecare moment scrie `shorts/1.srt` cu replicile din interval, cu **timpii
mutați** ca să înceapă de la zero, cel mult cinci cuvinte pe rând, UTF-8. Apoi,
**din interiorul folderului `shorts`** (altfel calea subtitrării dă eroare pe
Windows):

```
ffmpeg -y -ss 00:01:20 -t 35 -i "../video.mp4" -vf "crop='min(iw,ih*9/16)':ih,scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1,subtitles=1.srt:force_style='FontName=Arial,Bold=1,FontSize=15,Outline=2,Alignment=2,MarginV=70'" -c:v libx264 -crf 20 -pix_fmt yuv420p -c:a aac -b:a 160k -movflags +faststart 1.mp4
```

Decupajul ia mijlocul imaginii. Dacă omul stă în lateral, adaugă poziția la primul
`crop`: `crop='min(iw,ih*9/16)':ih:X:0`, unde X e distanța din stânga, în pixeli.
Pentru capturi de ecran, unde nu se poate tăia nimic, pune imaginea întreagă la
mijloc, pe fundal neclar:

```
-filter_complex "[0:v]split[a][b];[a]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,gblur=sigma=30[bg];[b]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2,setsar=1,subtitles=1.srt:force_style='FontName=Arial,Bold=1,FontSize=15,Outline=2,Alignment=2,MarginV=50'[v]" -map "[v]" -map 0:a?
```

(înlocuiește partea `-vf "…"`).

## 4. Verifici

Scoate câte un cadru din fiecare și uită-te la el:
`ffmpeg -y -ss 5 -i 1.mp4 -frames:v 1 1.png`. Fața sau subiectul e în cadru,
subtitrarea se citește, propoziția nu e tăiată la capete. Repară, apoi șterge
cadrele făcute de tine.

Dă lista fișierelor cu titlu și descriere pentru fiecare. Nu publica nimic.
