# Kattesimulator

<!-- kilab
publikasjon: https://akademiet-ki-lab.github.io/kattesimulator/
bilde: docs/skjermbilde.jpg
-->

Et 3D-spill i nettleseren der du er en katt: velg alder og pels (også kjempefluffy), slipp ut av buret og utforsk et hus og en hage med andre katter i alle størrelser. Spis så du ikke blir tynn, men ikke for mye, ellers blir du kjempefeit. Laget med HTML, JavaScript og Three.js, uten installasjon.

![Skjermbilde](docs/skjermbilde.jpg)

## Slik bruker du det

Åpne spillet, trykk **Velg Katt**, og velg farge, **pels** (Vanlig, Kjempefluffy eller Ingen hår), **alder** (Baby, Ungdom eller Voksen) og navn. Trykk så **Start Spill**.

| Tast | Handling |
|---|---|
| **W A S D** | Gå |
| **Shift** | Løp |
| **Ctrl** | Snik |
| **Mus** | Snu kameraet rundt katten (360°). Klikk på skjermen først. |
| **Musehjul** | Zoom |
| **Space** | Hold for å hoppe gjentatte ganger ved landing; slipp og trykk igjen i lufta for dobbelthopp |
| **Q** | Spawn en tilfeldig liten katt bak deg hvis vekten er minst 0.6; bruker 0.1 vekt |
| **P** | Legg en bæsjeklump bak katten |
| **B** | Hold for å sprute en vinglete bæsj-stråle fra under halen; den blir større med katten. Treff gjør NPC-katter brune, legger dem stille på ryggen og de respawner etter 8 sekunder |
| **L** | Hold for å skyte rette laserstråler fra øynene; NPC-kattene løper mot treffpunktet uten å endre farge |
| **M** | Mjau (to ulike lyder) |
| **E** (hold) | Spis ved matskålen i kjøkkenet |
| **E** | Lek med ballen / gå gjennom katteluka |
| **T** | Legg deg på ryggen, rull rundt og pur |
| **Y** | Hveis, med sint ansikt og tenner |
| **F** | Gå ut av buret |
| **R** | Bli i buret |
| **H** | Vis eller skjul kontrollene |

## Mat og vekt

Uten mat blir katten tynn: etter ca. ett minutt er den «tynn», og etter ca. to minutter «skinntynn». Hold **E** ved matskålen for å spise; spilleren og NPC-katter legger automatisk en bæsjeklump når måltidet er ferdig. Spiser du mye, blir katten rund, feit og til slutt **kjempefeit**: den fortsetter å vokse uten en øvre vektgrense, også i lengden. Baby blir ungdom ved vekt 1,5, og ungdom blir voksen ved 3. Når katten når vekt 15, eksploderer verden og spillet starter automatisk på nytt.

## Pels og katter

Pelsen er bygd av mange tynne lag og har fysikk: den svaier, henger etter når katten går og faller ned når den ligger på ryggen. Det finnes åtte NPC-katter i ulike størrelser, aldre og pelstyper (kattunger, kjempestore fluffy katter, tynne, feite og hårløse). De går rundt, finner veier forbi hindringer og døråpninger, mjauer og bæsjer. Kollisjonssonene holder normal kattestørrelse selv om katten vokser. Treff med B-strålen gjør NPC-kattene brune før de respawner etter 8 sekunder.

## Slik kjører du det lokalt

Spillet er `index.html` og `sounds.js` (lydene som base64). Begge må ligge i samme mappe. Åpne `index.html` i en nettleser. Du trenger internett, fordi Three.js lastes fra en CDN.

## Laget av

julssqx

Lydene er mjau (Dragon Studio, `dragon-studio-cat-meow-401729`, og `yomecerlm3-meow-460686`), `purring` og `hissing`.
