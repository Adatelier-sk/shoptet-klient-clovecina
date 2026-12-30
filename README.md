# Človečina · Shoptet frontend

Projekt Adatelier pre `clovecinahra.sk`. Zmeny rob v [src/](src/) a zachovaj pôvodné poradie HEAD, BODY a existujúcich doplnkov.

## Build a vydanie

- Lokálny build je `node scripts/build.mjs`. [Build CDN assets](.github/workflows/build.yml) je samostatná Action pre build. Pri úprave zachovaj členenie súborov `clv-head.js`, `clv-body.css`, `clv-body-before.js` a `clv-body-after.js`.
- Ručný [Deploy Shoptet assets](.github/workflows/deploy-shoptet.yml) pre projekt `373805` číta jednotlivé `dist` súbory z presných SHA v zozname `assets`. Pre nové vydanie najprv over, ktoré vygenerované súbory sa zmenili, a aktualizuj ich položky na commity obsahujúce nový `dist`. Samotný push tento zoznam neprepína.
- Po úspešnom deployi použi v HEAD/BODY len overené URL zodpovedajúce uloženým cestám `<SHA>/dist/<súbor>`. Zachovaj poradie značiek a okolité integrácie. Pre návrat ulož a použi pôvodný HEAD/BODY.

Prístupy klientky a ostatných spolupracovníkov spravujeme cez existujúce nastavenia repozitára. Podklady ako Coverage exporty, tajné kľúče ani zákaznícke údaje do commitu nepatria.

[Pokyny pre AI](AGENTS.md) · [Spoločný Shoptet pracovný postup](https://github.com/Adatelier-sk/shoptet-scripts/blob/main/README.md)
