<p align="center">
  <img src="docs/banner.png" alt="Reel-to-Trip: vom Reel zur buchbaren Reise" width="100%">
</p>

<p align="center">
  <a href="https://reel-to-trip.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-reel--to--trip.vercel.app-FFC72C?style=for-the-badge&logo=vercel&logoColor=black&labelColor=063773" alt="Live Demo"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/React_19-149ECA?style=flat-square&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/Claude_API-multimodal-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API">
  <img src="https://img.shields.io/badge/Structured_Outputs-JSON_Schema-6E56CF?style=flat-square" alt="Structured Outputs">
  <img src="https://img.shields.io/badge/Status-Konzept_%26_Prototyp-FFC72C?style=flat-square" alt="Status">
</p>

<h3 align="center">„Boah, da will ich auch mal hin!“</h3>

<p align="center">
Viele Reisewünsche entstehen beim Scrollen, lange bevor jemand eine Reise sucht.<br>
<b>Reel-to-Trip</b> holt diesen Moment ab: Reel teilen, KI erkennt das Ziel, Preis sehen, auf die Bucket List.<br>
Sobald es ins Budget passt, kommt der Push. Und gebucht wird bei CHECK24.
</p>

---

## 💡 Die Idee

Vergleichsportale setzen heute dort an, wo jemand schon weiß, was er will: beim Stöbern, Suchen und Buchen. Der eigentliche Wunsch entsteht aber oft viel früher, nämlich im Feed. Ein Reel über Shanghai bei Nacht, eine Bucht in Albanien, ein Strand in Rio. In dem Moment ist die Emotion maximal, und dann geht sie im nächsten Swipe verloren.

Reel-to-Trip macht aus diesem Moment einen Einstieg in den Funnel:

```
Heute:             Inspiration → Wunsch → Sparen → [ Stöbern → Suche → Buchung ]
Mit Reel-to-Trip: [ Inspiration → Wunsch → Sparen ] → [ Stöbern → Suche → Buchung ]
                    └─ neu: CHECK24 ist schon hier dabei
```

Die Nutzer:innen müssen dafür nichts Neues lernen. Teilen per DM kennt jede:r, und der Bot antwortet dort, wo das Reel ohnehin gerade läuft.

<p align="center">
  <img src="docs/flow.png" alt="Ablauf in vier Schritten: Scrollen, Teilen, KI erkennt, Merken und warten" width="100%">
</p>

## 🎬 So sieht’s aus

<table>
  <tr>
    <td width="300" valign="top">
      <img src="docs/demo.gif" alt="Demo: Reel teilen, KI erkennt Shanghai, Bucket List, Push" width="280">
    </td>
    <td valign="top">

**Ein Durchlauf in 27 Sekunden**

1. 🎬 Im Reels-Feed taucht Shanghai bei Nacht auf.
2. 📤 Teilen, **check24** auswählen, senden.
3. 🧠 Der Bot zieht 8 Bilder aus dem Video und schickt sie an Claude. Heraus kommen Ort, Region, Zielflughafen, erkannte Spots und eine Sicherheit.
4. 💶 Daraus wird ein Pauschalreise-Preis (im Prototyp ein Demo-Preis).
5. ⭐ Auf die Bucket List, Konto verbinden, Budget festlegen.
6. 🔔 Sobald ein Angebot ins Budget passt: Push, ein Tipp, vorausgefüllte Suche.

Alles, was im GIF passiert, ist echt geklickt, und die Erkennung kommt live von der Claude API.

👉 **Selbst ausprobieren:** [reel-to-trip.vercel.app](https://reel-to-trip.vercel.app)

    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/features.png" alt="Budget-Alarm, Angebote und ähnliche Reisen, Rückfrage bei Unsicherheit" width="100%">
</p>

| | Feature | Was passiert |
| :-: | --- | --- |
| 💰 | **Budget-Alarm** | Der Bot rechnet aus, wie weit das Ziel über dem Budget liegt, und bietet passende Schwellen an. |
| ✈️ | **Angebote & ähnliche Reisen** | Hotels am erkannten Ziel plus drei vergleichbare Ziele, die vielleicht schon jetzt ins Budget passen. |
| 🤔 | **Rückfrage statt Raten** | Zeigt ein Reel Orte aus England, Wales und Schottland, fragt der Bot nach, statt einfach eins auszuwählen. |
| ⭐ | **Bucket List im Konto** | Gemerkte Ziele mit Preisverlauf und Fortschritt zum Budget. |
| 🔗 | **Deep Link** | Der Push öffnet die Suche mit Ziel, Abflughafen und Reisemonat bereits ausgefüllt. |

## 🧠 Die KI dahinter

Das Herzstück ist kein Chatbot, sondern eine **multimodale Erkennung mit festem Ausgabeformat**. Claude bekommt Einzelbilder aus dem Video und die Bildunterschrift und liefert strukturierte Daten zurück, mit denen sich direkt weiterarbeiten lässt.

<p align="center">
  <img src="docs/k_live.png" alt="Was die KI gesehen hat: 8 Bilder, Begründung, Ergebnis Shanghai mit 97 % Sicherheit" width="90%">
</p>

```
Reel ──▶ 8 Einzelbilder (im Browser per <canvas>) ─┐
         Bildunterschrift                          ├─▶ /api/analyze ──▶ Claude (Vision)
         Antwort auf eine Rückfrage                ─┘                    │ JSON-Schema
                                                                         ▼
          Ort · Region · Land · Flughafen · Spots · Sicherheit · Rückfrage · ähnliche Ziele
                                                                         │
               Bucket List · Preisalarm · Push · Deep Link ◀── Preis ◀───┘
```

**Was dabei wichtig war**

- **Bilder schlagen Text.** Bildunterschriften sind oft Stimmung („Living in Rio“), manchmal falsch. Der Prompt lässt Claude Texteinblendungen lesen, Wahrzeichen und Landschaften erkennen und alles gegen die Caption abgleichen.
- **Strukturierte Ausgabe.** Über Structured Outputs ist das Antwortformat per JSON-Schema fest vorgegeben. Kein Parsen von Freitext, keine kaputten Antworten.
- **Ehrliche Unsicherheit.** Statt immer ein Ziel zu liefern, gibt es einen eigenen Status für Rückfragen mit konkreten Kandidaten.
- **Erklärbar.** Die Begründung („Oriental Pearl Tower in mehreren Bildern“) wird mitgeliefert und im Panel angezeigt.
- **Robust.** Ohne API-Key oder bei Fehlern greifen vorbereitete Antworten für die Demo-Reels, damit die Demo nie ins Leere läuft.

## 🖥️ Desktop-Ansicht

Auf dem Desktop läuft links das Handy, rechts erklärt ein Panel die Idee, zeigt live, was die KI gesehen hat, und simuliert das CHECK24-Konto mit Bucket List, Budget und KI-Log.

<p align="center">
  <img src="docs/desktop.png" alt="Desktop-Ansicht mit Handy-Demo und Erklär-Panel" width="100%">
</p>

## 🛠️ Technik

| Bereich | Umsetzung |
| --- | --- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript, eigenes CSS ohne UI-Framework |
| KI | Anthropic SDK, Claude mit Bildeingabe, Structured Outputs (`output_config.format`) |
| Frames | `lib/frames.ts` zieht 8 Bilder gleichmäßig über das Video, direkt im Browser |
| API | `app/api/analyze/route.ts`: Key nur serverseitig, Anfragelimit pro IP, Fallback |
| Hosting | Vercel, `noindex` |

```
app/
  api/analyze/route.ts   Claude-Aufruf, Anfragelimit, Offline-Antwort
components/
  ReelsFeed.tsx          Endloser Reels-Feed mit Swipe, Ton und Teilen
  Demo.tsx               Chat, Ergebnis-Karte, Bucket List, Preisalarm, Push
  AccountPanel.tsx       Idee & KI, Konto, KI-Log
  DeepLinkScreen.tsx     Angebote und ähnliche Reisen
lib/
  claude.ts              Prompt und JSON-Schema
  frames.ts              Frame-Extraktion per <canvas>
  fallback.ts            Vorbereitete Antworten
  pricing.ts             Demo-Preise
```

### Lokal starten

```bash
git clone https://github.com/janhh011/check24-dm.git
cd check24-dm
npm install
cp .env.example .env.local   # ANTHROPIC_API_KEY eintragen
npm run dev                  # http://localhost:3000
```

Oder einfach `./start.sh`. Ohne API-Key läuft alles im **Offline-Modus** mit vorbereiteten Antworten. Welcher Modus aktiv ist, steht oben rechts in der Leiste.

Eigene Videos lassen sich mit `scripts/prepare-reels.sh` fürs Web vorbereiten.

## ✅ Echt vs. simuliert

| Echt | Simuliert |
| --- | --- |
| Frame-Extraktion aus dem Video | Social-App, Feed und DM-Oberfläche |
| Zielerkennung per Claude (live) | Login und CHECK24-Konto |
| Rückfragen bei Unsicherheit | Preise, Hotels und Preisverlauf |
| Ähnliche Ziele | Push-Benachrichtigung |

## 🚀 Vom Prototyp zum Produkt

- **Kanal:** Instagram erlaubt Business-Accounts automatisierte Antworten auf DMs über die Messaging API. Geteilte Reels kommen dort als Anhang an. Das Video selbst müsste ein Worker serverseitig laden und auswerten.
- **Pipeline:** ffmpeg mit Szenenwechsel-Erkennung statt fester Abstände, dazu Transkription des Tons.
- **Inventar:** Zuordnung gegen echte Pauschalreisen, Flughäfen und Preise statt Demo-Daten.
- **Bindung:** Bucket List und Preisalarm leben im Kundenkonto, der Push führt direkt in die Suche.

---

<sub>
<b>Hinweis:</b> Reel-to-Trip ist ein unabhängiges, inoffizielles Konzept und steht in keiner Verbindung zur CHECK24 GmbH. Markennamen dienen nur der Veranschaulichung. Preise, Hotels und Konten im Prototyp sind frei erfunden. Die Videos sind eigene Aufnahmen.<br>
<b>Konzept & Umsetzung:</b> Jan-Hendrik Höltkemeier
</sub>
