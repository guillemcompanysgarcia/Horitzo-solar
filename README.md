# ☀️⛰️ Horitzó Solar

Web app per mesurar el **perfil d'horitzó** (ombres d'edificis, arbres i muntanyes) d'una ubicació on vols instal·lar plaques solars, només amb el mòbil. Fa servir la càmera, la brúixola, l'inclinòmetre i el GPS. El perfil s'exporta per a **PVGIS**, **PVsyst**, **SAM** o en **CSV**.

### 👉 [Obrir l'app](https://jambo-mas.github.io/horitzo-solar/)

No cal compte de GitHub ni la Play Store. És gratuïta, funciona sense connexió un cop instal·lada, i les dades es queden al teu mòbil.

---

## 📲 Instal·lació (Android)

1. Obre **https://jambo-mas.github.io/horitzo-solar/** amb **Chrome**.
2. Al menú ⋮, tria **«Afegeix a la pantalla d'inici»** (o «Instal·la l'aplicació»).
3. Obre-la i prem **«Iniciar càmera i sensors»**. Accepta els permisos de càmera, moviment i ubicació.

> ⚠️ Fes servir l'enllaç **github.io**. La pàgina `github.com/jambo-mas/...` és el codi font i no funciona com a app.

## 📐 Com mesurar

1. Situa't on aniran les plaques (o al centre del camp).
2. Calibra la brúixola fent un **«8»** amb el mòbil. Allunya't de metalls, bigues i cotxes.
3. **Recomanat:** prem **☀ Calibrar** i apunta la creu al centre del sol a través de la pantalla. **No miris el sol directament.** Això corregeix la declinació magnètica i l'error de la brúixola del mòbil.
4. Gira lentament. A cada canvi de silueta, apunta la creu a la **part més alta** de l'obstacle i prem **CAPTURA** quan l'indicador estigui 🟢 verd.
5. Dóna prioritat a l'arc **est → sud → oest**, que és per on passa el sol. Els punts es poden capturar en qualsevol ordre.
6. Revisa el resultat a **Gràfic** i corregeix els punts dolents a **Punts**.

## 🖥️ Pantalles

| Pestanya | Què fa |
|---|---|
| 📷 **Mesura** | Càmera amb una creu de punteria. Mostra l'azimut i l'elevació en temps real, l'indicador d'estabilitat i una franja amb el perfil capturat. |
| 📈 **Gràfic** | Perfil d'horitzó amb el recorregut del sol (21 de juny, equinoccis i 21 de desembre) i una estimació de la radiació directa bloquejada. Es pot exportar en PNG. |
| 📋 **Punts** | Llista de punts per editar, esborrar o afegir a mà. |
| ⬇️ **Exporta** | Fitxers per a PVGIS, PVsyst, SAM i CSV, i opcions per desar o obrir el projecte. |
| ⚙️ **Ajustos** | Ubicació, declinació magnètica, calibratge solar, correcció de l'elevació i tractament dels buits. |

## 📤 Formats d'exportació

| Format | Contingut | Ús |
|---|---|---|
| **PVGIS (.txt)** | Alçada de l'horitzó en graus a azimuts equiespaiats (pas de 1° a 10°), començant pel **Nord** i en sentit horari. Un valor per línia. | [PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/) → *Horitzó calculat* → carregar fitxer |
| **PVGIS userhorizon** | Els mateixos valors separats per comes | Paràmetre `userhorizon` de l'API de PVGIS |
| **🌐 Calcular a PVGIS** | Obre directament l'API `PVcalc` (1 kWp, 14 % de pèrdues, angles òptims) amb el teu horitzó | Estimació ràpida de la producció |
| **PVsyst (CSV)** | `Azimuth;Height`, amb azimut **Sud = 0°**, Est negatiu i Oest positiu | Horitzó a PVsyst |
| **SAM (CSV)** | Taula de pèrdues del feix directe (%) per azimut × altitud, cada 10° | SAM → Shading → *Azimuth by altitude* |
| **CSV genèric** | `azimut_deg,elevacio_deg` cada 1°, amb **Nord = 0°** | Excel, scripts, altres programes |
| **CSV de punts** | Punts mesurats: valors corregits i en brut, amb data | Traçabilitat |
| **Projecte (.json)** | Tots els punts i ajustos | Continuar la mesura o compartir-la |

> Convé validar la importació a cada programa la primera vegada que el facis servir.

## 🎯 Precisió

- **Elevació:** ±1° aproximadament, si el mòbil es manté quiet.
- **Azimut:** ±5–10° només amb la brúixola. Calibrant amb el sol queda en **±1–2°**.
- **Declinació magnètica:** a Catalunya és d'uns +1,5° E (2026). Per al valor exacte, consulta la [calculadora de la NOAA](https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml#declination). Amb el calibratge solar no cal.
- Entre punts, el perfil s'interpola linealment. Els buits grans (per defecte, més de 30°) es poden tractar com a horitzó lliure (0°).

## 🔧 Requisits

- Android amb **Chrome** i un mòbil que tingui magnetòmetre (brúixola).
- L'app s'ha de servir per **HTTPS**, com ara GitHub Pages, perquè la càmera i els sensors funcionin.
- iOS té un suport bàsic, però no s'hi ha provat.

## 🍴 Tenir la teva pròpia còpia

1. Inicia la sessió a GitHub, obre aquest repositori i prem **Fork**.
2. A la teva còpia, ves a **Settings → Pages** (al mòbil, *Settings* és dins de **More ▾**).
3. A *Source*, tria **Deploy from a branch**, la branca `main` i la carpeta `/ (root)`, i prem **Save**.
4. En 1 o 2 minuts estarà a `https://EL-TEU-USUARI.github.io/horitzo-solar/`.

## 🗂️ Estructura

```
index.html      App completa (HTML + CSS + JS, sense dependències)
manifest.json   Manifest PWA (instal·lació)
sw.js           Service worker (funcionament sense connexió)
icon-*.png      Icones
```

---

*Eina orientativa per a estudis de viabilitat solar. Per a projectes professionals, contrasta els resultats amb mesures topogràfiques o eines especialitzades.*
