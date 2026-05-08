# FC Manager

Jalkapallojoukkueen hallintasovellus — PWA + Firebase Realtime Database.

## GitHub Pages -käyttöönotto

### Tiedostorakenne
Laita nämä tiedostot GitHub-repositoryn juureen:
```
index.html
manifest.json
service-worker.js
fc_manager_icons/   (kansio kaikilla kuvakkeilla)
```

### Vaiheet
1. Luo GitHub-tili: https://github.com
2. Luo uusi repository (Public)
3. Lataa kaikki tiedostot: Add file → Upload files
4. Settings → Pages → Branch: main → Save
5. Osoite: https://KÄYTTÄJÄNIMI.github.io/REPON-NIMI

### Firebase Rules
Firebase Console → Realtime Database → Rules:
```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```
Paina Publish.

### Mobiiliin asentaminen
**iPhone:** Avaa Safari → osoitepalkki → Jaa → Lisää kotinäyttöön
**Android:** Avaa Chrome → kolme pistettä → Lisää aloitusnäyttöön

## Ominaisuudet
- Pelaajien hallinta joukkueittain
- Osallistumisseuranta
- Kokoonpanosuunnittelu (11v11, 8v8, 5v5)
- Kalenteri (harjoitukset ja ottelut)
- Tilastot
- Firebase-synkronointi (reaaliaikainen)
- Offline-tuki (localStorage)
- Suomi / English
