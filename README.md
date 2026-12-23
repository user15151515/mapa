# El nostre mapa

Els nostres records, cadascun al seu lloc.

## Què hi ha aquí

- `index.html` — l'app sencera (un sol fitxer)
- `manifest.json` — el nom, els colors i les icones quan s'instal·la
- `icons/` — la icona en totes les mides
- `splash/` — les pantalles de benvinguda de l'iPhone

## Com posar-ho en línia

L'app ha d'estar servida per **https** (no val obrir el fitxer a pèl: la ubicació
"On soc ara" i la icona d'app no funcionen amb `file://`).

Amb GitHub Pages:

1. Puja aquests fitxers a un repositori, tal com estan, sense canviar carpetes.
2. Settings → Pages → Branch: `main`, carpeta `/ (root)` → Save.
3. Al cap d'un minut tindràs l'adreça `https://<usuari>.github.io/<repositori>/`.

Qualsevol altre allotjament estàtic (Netlify, Vercel, Cloudflare Pages) també serveix:
només cal que respecti l'estructura de carpetes.

## Posar-la a la pantalla d'inici de l'iPhone

1. Obre l'adreça amb **Safari** (amb Chrome no funciona: iOS només instal·la des de Safari).
2. Botó de compartir → **Afegir a la pantalla d'inici**.
3. Sortirà com a "Mapa" amb la icona del mapa i el cor.

Un cop instal·lada s'obre a pantalla completa, sense barres del navegador, amb la
seva pantalla de benvinguda. A Android, Chrome oferirà instal·lar-la sol.

## Les regles de la base de dades

A la consola de Firebase → Firestore → Rules ha de dir:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Això vol dir: només qui ha entrat amb contrasenya pot llegir i escriure.

## Còpia de seguretat

Dins l'app: **Dades** → *Descarregar una còpia de tot*. Baixa un fitxer amb els
records, els textos, les dates i les fotos. Val la pena fer-ho de tant en tant i
guardar-lo en un altre lloc.

## Com funciona, en curt

Cada **record** és una foto amb la seva data i el seu punt al mapa. Quan poses un
record on ja n'hi ha un altre, l'app et proposa ajuntar-los en un **lloc** i posar-hi
nom. Un lloc és, doncs, un grup de records; si es queda amb un de sol, es desfà.
