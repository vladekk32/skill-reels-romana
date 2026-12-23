---
name: reel-profil
description: >-
  Creează sau actualizează profilul creatorului (nișă, public, stil, limite),
  pe care îl citesc toate celelalte skilluri reel-. Folosește-l la prima
  utilizare a pachetului sau când omul spune „fă-mi profilul”, „schimbă-mi
  stilul”, „m-am mutat pe altă nișă”.
---

# Profilul creatorului

Profilul stă într-un singur fișier: `~/.claude/reels/profil.md`. Celelalte
skilluri îl citesc ca să scrie în vocea omului, nu în vocea unui robot.

## Dacă fișierul există

Citește-l, arată-l pe scurt și întreabă ce se schimbă. Modifică doar acele
rânduri.

## Dacă nu există

1. Pune întrebările de mai jos, toate într-un singur mesaj. Spune că poate
   răspunde scurt și că poate sări peste orice.
   - Despre ce faci clipuri, într-o propoziție?
   - Cine se uită și ce problemă are?
   - Cum vorbești: calm, energic, cu umor, direct?
   - Ce cuvinte folosești des și ce cuvinte nu ai spune niciodată?
   - Unde postezi și cât durează de obicei un clip?
   - Ce vrei să facă omul după clip: să urmărească, să comenteze, să intre pe
     link?
   - Ce nu ai voie sau nu vrei să promiți?
2. Cere unul sau două texte scrise chiar de el: o descriere veche, un mesaj
   lung, transcrierea unui clip. Dacă nu are, mergi mai departe fără ele.
3. Scrie profilul după modelul de mai jos și arată-l **înainte** de salvare.
4. După ce omul spune că e bine, salvează-l.

## Modelul

```markdown
# Profil

- Nișa:
- Publicul și problema lui:
- Tonul:
- Cuvinte pe care le folosesc:
- Cuvinte pe care nu le folosesc:
- Platforme și durată:
- Ce vreau să facă omul la final:
- Ce nu promit:

## Fraze scrise de mine

-
```

## Reguli

- Nu inventa răspunsuri. Ce lipsește rămâne scris „de completat”.
- Nu salva parole, adrese, numere de telefon sau date despre alți oameni.
- Exemplele omului arată *cum* vorbește. Nu copia din ele informații în clipuri
  fără să întrebi.
