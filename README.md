# PaceBeep Web / PWA

MVP web pentru pacing pe traseu marcat din 100 în 100 m.

## Utilizare rapidă

Deschide `index.html` în Chrome pe Android. Aplicația este self-contained și nu folosește internet după încărcare.

Limitări pentru fișier HTML local:
- poate funcționa ca pagină web simplă;
- instalarea ca PWA și service worker-ul offline cer de regulă HTTPS sau localhost;
- Screen Wake Lock poate să nu fie disponibil când pagina este deschisă direct din fișier.

## Utilizare ca PWA instalabilă

Publică folderul pe un hosting HTTPS, de exemplu GitHub Pages, Netlify sau un server propriu. Deschide URL-ul în Chrome pe Android, apoi folosește "Add to Home screen" / "Install app".

După instalare, service worker-ul cachează fișierele și aplicația funcționează offline.

## Funcții incluse

- pace min:sec/km;
- distanță buclă editabilă, implicit 1016 m;
- mod reset manual;
- mod buclă automată;
- beep normal la 100, 200, ..., 900 m;
- beep special la 1000 m;
- beep de start tur nou la distanța completă;
- vibrație, dacă browserul o suportă;
- keep screen on, dacă browserul suportă Screen Wake Lock;
- reset prin apăsare lungă 1,2 secunde;
- ajustare pace -10, -5, +5, +10 sec/km de la următorul beep;
- afișare ultim tur și diferență față de target.
