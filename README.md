# Szemed a pályán, játsszunk vasutat!

Stratégiai vasutas társasjáték Magyarország vasúttérképén, 2–6 játékosnak.
Ötlet és szabályok: Sebestyénné Fehérvári Márta.

- Egyszerű és összetett (gazdasági) nehézségi fokozat
- Gépi ellenfelek, egy gépen felváltva is játszható
- Többjátékos mód kóddal (a hiányzó helyekre botok kerülnek)
- Nagyítható térkép, valósághű magyar mozdonyikonok
- Beállítások: téma, térképstílus, ikonok, színek, tempó

Az egész játék egyetlen fájl (`index.html`), nem kell hozzá szerver vagy telepítés.

## Futtatás a saját gépen

Kattints duplán az `index.html` fájlra, és megnyílik a böngészőben.

## Többjátékos mód

A házigazda a **Többjátékos → Szoba létrehozása** gombbal kap egy 5 betűs kódot.
A többiek ugyanezt az oldalt nyitják meg, és a **Csatlakozás kóddal** mezőbe beírják a kódot.

A gépek közvetlenül kapcsolódnak egymáshoz (WebRTC, [PeerJS](https://peerjs.com)). Ehhez a PeerJS ingyenes nyilvános közvetítő szerverét használja a játék, ezért:
- internetkapcsolat kell hozzá;
- néhány céges vagy iskolai wifi tiltja az ilyen kapcsolatot – ilyenkor mobilnettel általában megy;
- a játék a házigazda böngészőjében fut: ha ő bezárja az oldalt, a parti véget ér.
