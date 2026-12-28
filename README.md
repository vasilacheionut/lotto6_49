# Lotto 6 din 49 - Generator

O aplicație web simplă în limba română pentru generarea unor combinații aleatorii 6 din 49.

## Funcționalități

- Generează 6 numere distincte între 1 și 49
- Sortează numerele generate în ordine crescătoare
- Formatează numerele sub 10 cu două cifre
- Afișează ultimele 10 variante generate
- Permite copierea combinației curente
- Folosește Web Crypto API pentru aleatorizare, atunci când este disponibil
- Nu necesită dependințe externe sau un proces de build

## Utilizare

Deschide `index.html` direct într-un browser sau pornește un server static:

```bash
python3 -m http.server 8000
```

Apoi accesează `http://localhost:8000`.

Apasă **Generează** pentru o variantă nouă. Apasă **Copiază** pentru a copia cele șase numere în clipboard.

## Implementare

Toate elementele aplicației — marcaj HTML, stiluri CSS și JavaScript — sunt incluse în `index.html`.

Pentru numere aleatorii, aplicația utilizează `window.crypto.getRandomValues()` dacă este disponibil. În caz contrar, folosește `Math.random()`.

## Mențiune

Generatorul creează doar combinații aleatorii și nu poate prezice rezultatele extragerilor sau garanta câștiguri.
