# PROJEKT.md — Scoreboard Future Space Kassel

Einstiegsdokument. Wer eine neue Session beginnt, liest diese Datei zuerst,
danach `KONVENTIONEN.md` (Code-Standards) und `SESSIONS.md` (Kurzlog).

Stand: 2026-09-10 · Status: Server und Oberflächen stehen — Board,
Siegerehrung und Control-Panel. Offen sind Feinarbeiten, Einzelheiten in §12.

---

## 1. Zweck

Dynamisches Scoreboard für die Gaming-Events des Future Space Kassel.
Mehrere Disziplinen laufen parallel, die Ergebnisse werden manuell erfasst und
erscheinen ohne Zutun live auf einer Leinwand. Am Ende eines Turniers steht ein
disziplinübergreifender Gesamtsieger fest.

Kernanforderung des Kunden: **Eingabe und Anzeige sind getrennte Geräte.**
Auf einem Tablet werden Punkte eingetragen, auf der Leinwand ist ausschließlich
das Board sichtbar. Zwischen beidem darf kein manueller Refresh liegen.

---

## 2. Ansichten

| Route                              | Gerät                  | Inhalt                                                             |
| ----------------------------------- | ---------------------- | ------------------------------------------------------------------ |
| `/login`, `/register`               | beliebig               | Konto anlegen bzw. anmelden (§9)                                   |
| `/board/:userSlug/:tournamentSlug`  | Leinwand / Beamer      | Gesamtwertung + rotierende Game-Karten, keine Bedienelemente       |
| `/control`                          | Tablet / Laptop        | Anlegen und pflegen, Disziplinen starten, Scores eintragen         |
| `/result/:userSlug/:tournamentSlug` | Leinwand / Nachbericht | Siegerehrung: Gesamtwertung, Punkte je Disziplin, Medaillenspiegel |

`/board` ist bewusst zustandslos und ohne Eingaben: der Rechner an der Leinwand
soll die Seite öffnen und für den Rest des Abends nicht angefasst werden.

Die einzige Ausnahme ist der Rückweg: die kleine Kopfzeile über dem
Turniernamen ist auf `/board` und `/result` ein Link ins Control-Panel. Sie
sieht unverändert aus und bekommt erst beim Überfahren einen Pfeil — auf der
Leinwand steht dadurch kein Zeichen mehr als vorher.

`/control` ist hinter einer Sitzung verborgen (§9): ohne Konto landet man auf
`/login`. `/board` und `/result` bleiben öffentlich, tragen aber jetzt den
Konto-Slug (`userSlug`) in der URL — zwei Konten dürfen denselben
Turnier-Slug vergeben, der `userSlug` trennt ihre Board-Adressen.

---

## 3. Datenmodell

Fünf neue beziehungsweise geänderte Collections. `Player` gehört jetzt einem
Konto, `Game` und `Score` sind umgebaut, `Tournament`, `Team` und `User`
kommen dazu.

### User

Ein Konto — Veranstalter registrieren sich selbst (§9), es gibt genau eine
Sorte Konto, keine Rollen.

```
email               string, unique, kleingeschrieben gespeichert
slug                string, unique, /^[a-z0-9-]+$/  // trägt die Board-URL: /board/<slug>/<turnier>
displayName         string?
passwordHash        string             // scrypt, nie in einer Antwort
sessionsValidFrom   Date               // "überall abmelden"; jedes ältere Token gilt nicht mehr
verifiedAt          Date?              // reserviert, ungenutzt — keine Mail-Verifikation (noch)
```

### Tournament

Klammer um alles. Ein Turnier definiert, **gegen wen** gespielt wird und **wie**
gewertet wird. Gehört einem Konto.

```
ownerId       ObjectId → User, required
slug          string, unique je ownerId, /^[a-z0-9-]+$/
title         string
description   string?
mode          'player' | 'team'        // gilt für ALLE Games des Turniers
status        'draft' | 'live' | 'finished' | 'archived'
startsAt      Date
endsAt        Date?
pointsTable   number[]                 // Index 0 = Platz 1; bestätigt: [10,8,6,5,4,3,2,1]
tieBreak      'olympic'                // Feld existiert für spätere Varianten
bannerUrl     string?
```

`mode` ist die zentrale Entscheidung: entweder treten Spieler gegen Spieler an
oder Teams gegen Teams. Gemischte Turniere gibt es bewusst nicht — das erspart
die Frage, wie eine Einzelleistung in eine Teamwertung überführt wird.

Zwei Konten dürfen denselben `slug` vergeben (E-6) — die öffentliche Board-URL
trennt sie über den Konto-Slug: `/board/:userSlug/:tournamentSlug`.

### Team

Teams gehören zu genau einem Turnier. Dieselbe Person kann beim nächsten Event
in einem anderen Team antreten, ohne dass die Historie falsch wird.

```
tournamentId  ObjectId → Tournament, required
name          string, unique je tournamentId
colorPrimary  string, Hex        // Balkenfarbe, Akzent auf der Karte
colorSecondary string?
bannerUrl     string?            // Upload
avatarSeed    string             // Fallback-Sprite, wenn kein Banner da ist
members       ObjectId[] → Player
```

`members` liegt eingebettet statt in einer eigenen Membership-Collection: der
Kader ist klein und wird immer zusammen mit dem Team gelesen. Weil das Team
ohnehin am Turnier hängt, ist die Zugehörigkeit dadurch automatisch
turnierbezogen.

### Player

Gehört einem Konto, nicht einem Turnier — turnierübergreifend, damit
persönliche Historie über mehrere Events desselben Kontos erhalten bleibt.

```
ownerId       ObjectId → User, required
username      string, unique je ownerId
displayName   string?
avatarUrl     string?            // Upload
avatarSeed    string             // deterministischer Fallback aus dem Namen
countryCode   string?            // bleibt, wird auf dem Board nicht genutzt
```

Zwei Konten dürfen denselben `username` vergeben (E-7).

### Game

Eine Disziplin innerhalb eines Turniers.

```
tournamentId    ObjectId → Tournament, required
slug            string, unique je tournamentId
title           string
genre           'racing' | 'sports' | 'arcade' | 'fps' | 'custom'
coverUrl        string?
primaryMetric   { key, label, sortOrder: 'ASC'|'DESC', formatter, unit? }
secondaryMetrics MetricConfig[]?
weight          number, default 1     // Gewichtungsfaktor, Finale zählt z.B. 2
pinned          boolean               // erscheint auf dem Board
boardOrder      number                // Reihenfolge in der Rotation
status          'upcoming' | 'running' | 'finished'
endsAt          Date?                 // Ziel des Countdowns, solange 'running'
```

Geändert gegenüber dem Ist-Stand: `timeframe` entfällt ersatzlos — der Zeitraum
ist jetzt durchs Turnier definiert. Neu sind `tournamentId`, `weight`,
`boardOrder` und `status`. `pinned` behält seine Bedeutung.

`status` wird von Hand geschaltet, im Control-Panel auf der Game-Karte. Eine
Ableitung aus dem Zustand (»ein Ergebnis liegt vor, also läuft es«) wäre
weniger Bedienung, käme für den Countdown aber zu spät: der soll ab dem
Startschuss laufen, nicht ab der ersten Wertung.

`endsAt` ist der Zielzeitpunkt dieses Countdowns, gesetzt beim Umschalten auf
`running` als *jetzt + Dauer*. Gespeichert wird das Ende, nicht die Dauer —
so braucht die Leinwand keine Sekunde vom Server, sie rechnet gegen einen
festen Zeitpunkt. Das Feld ist **nullable**, nicht nur optional: das
Zurückschalten auf `upcoming` oder `finished` schickt ausdrücklich `null` und
räumt den Countdown damit ab.

### Score

```
tournamentId    ObjectId → Tournament    // denormalisiert, für Turnierabfragen
gameId          ObjectId → Game
entrantType     'player' | 'team'        // gespiegelt vom Turnier
playerId        ObjectId?  ┐ genau eines von beiden ist gesetzt,
teamId          ObjectId?  ┘ erzwungen per Schema-Validator
primaryValue    number
secondaryValues Map<string, number>?
recordedAt      Date
```

`entrantType` ist streng genommen redundant zum Turnier, macht den Score aber
selbsttragend — die Wertungsfunktionen müssen dafür nichts nachladen.

**Indizes**

```
{ gameId: 1, primaryValue: 1 }        // Rangliste je Disziplin
{ tournamentId: 1, recordedAt: -1 }   // Live-Feed und Auswertung
{ playerId: 1, recordedAt: -1 }       // Spielerhistorie
{ teamId: 1, recordedAt: -1 }         // Teamhistorie
```

---

## 4. Wertungslogik

Der Kern des Projekts und der einzige Teil, der strikt testgetrieben entsteht.
Alles hier ist frei von DB-Zugriffen und arbeitet auf einfachen Objekten,
genau wie das bestehende `rank.ts`.

### 4.1 Rangliste je Disziplin

Unverändert zum heutigen Verhalten, nur auf `entrantId` statt `playerId`
verallgemeinert:

- Je Teilnehmer zählt nur der **beste** Wert.
- `sortOrder` entscheidet, was besser heißt (`ASC` = kleiner ist besser).
- Gleiche Werte teilen sich einen Rang, der Folgerang wird übersprungen
  (1, 2, 2, 4).

### 4.2 Platzierungspunkte

Der Rohwert einer Disziplin fließt **nicht** in die Gesamtwertung ein — nur die
Platzierung. Damit sind Rundenzeiten in Millisekunden und Torzahlen ohne
Umrechnung vergleichbar.

```
punkte(rang) = pointsTable[rang - 1] ?? 0
```

Der Wert wird anschließend mit `game.weight` multipliziert.

**Bei geteiltem Rang werden die Punkte der belegten Plätze gemittelt.**
Zwei Teilnehmer auf Rang 2 belegen die Plätze 2 und 3, bekommen also
`(8 + 6) / 2 = 7` Punkte. Die insgesamt ausgeschüttete Punktsumme bleibt
dadurch konstant, egal wie viele Gleichstände auftreten — nur so sind
verschiedene Turniere untereinander vergleichbar. Auf dem Board wird auf eine
Nachkommastelle gerundet dargestellt, gerechnet wird ungerundet.

### 4.3 Gesamtwertung

Summe der Platzierungspunkte über alle Games des Turniers, unabhängig vom
`status` des Spiels — laufende Disziplinen zählen also bereits mit, und die
Wertung ist zu jedem Zeitpunkt live korrekt.

**Nicht-Teilnahme bedeutet 0 Punkte, kein Streichresultat.** Wer eine Disziplin
auslässt, verliert die Punkte. Das ist die vom Kunden gewünschte Regel und
belohnt Teilnahme an allen Stationen.

### 4.4 Gleichstand in der Gesamtwertung

Olympische Zählweise, in dieser Reihenfolge:

1. Höhere Gesamtpunktzahl.
2. Mehr erste Plätze in den Einzeldisziplinen.
3. Mehr zweite Plätze, dann dritte, dann vierte … bis zum höchsten
   vorkommenden Rang.
4. Bleibt es gleich: echter geteilter Rang.

Ein geteilter erster Platz in einer Disziplin zählt für **beide** Teilnehmer als
erster Platz.

### 4.5 Module

| Datei                   | Aufgabe                                                  |
| ----------------------- | -------------------------------------------------------- |
| `services/rank.ts`      | Rangliste je Disziplin (bestehend, verallgemeinert)      |
| `services/points.ts`    | Platzierung → Punkte, inklusive Mittelung und Gewichtung |
| `services/standings.ts` | Gesamtwertung + olympischer Tie-Break                    |
| `services/announce.ts`  | Vergleich zweier Board-Zustände → Ereignisse für Toasts  |

Jedes dieser Module bekommt seine Tests **vor** der Implementierung.

---

## 5. Realtime

Socket.IO zusätzlich zur bestehenden REST-API. REST bleibt die Schreib- und
Leseschnittstelle, der Socket dient ausschließlich der Verteilung.

**Räume:** ein Raum je Turnier, `tournament:<id>`. Board und Control-Panel
treten beim Laden bei.

**Ablauf beim Eintragen eines Scores**

1. Control-Panel schickt `POST /api/scores` (REST, mit Admin-Token).
2. Server schreibt den Score, berechnet den Board-Zustand neu und vergleicht ihn
   per `announce.ts` mit dem vorherigen.
3. Server sendet in den Raum:
    - `board:update` — der **komplette** neu berechnete Board-Zustand
    - `event:announce` — null bis mehrere Ereignisse für die Toasts

Bewusst wird der ganze Zustand geschickt, nicht ein Delta. Der Payload liegt bei
wenigen Kilobyte, dafür kann der Client nicht auseinanderdriften und ein Board,
das kurz offline war, ist mit dem nächsten Ereignis wieder korrekt.

**Weitere Events:** `tournament:status` bei Wechsel von live auf finished
(löst auf dem Board die Siegerehrung aus).

**Ausfallsicherheit:** Socket.IO reconnected selbst. Das Board pollt zusätzlich
alle 30 Sekunden per REST als Sicherheitsnetz und zeigt einen dezenten
Verbindungsindikator in der Ecke.

**Das Board gehört in den Vordergrund.** Chrome drosselt Timer in
Hintergrund-Tabs auf einen Lauf pro Minute; die Toasts blieben dann minutenlang
stehen. Auf dem Beamer-Rechner ist die Seite ohnehin die einzige — wer sie
nebenbei in einem zweiten Tab mitlaufen lässt, sieht Verzögerungen.

---

## 6. Board-Layout

Auflösungsunabhängig gebaut, weil das Zielgerät noch nicht feststeht: ein
Container mit fixem 16:9-Verhältnis, alle Maße relativ zu einer CSS-Variable,
die per `clamp()` an die Viewportgröße gekoppelt ist. Sprites werden nur
ganzzahlig skaliert (`image-rendering: pixelated`), damit die Pixelkanten hart
bleiben.

**Aufteilung**

- Links etwa ein Drittel: **Gesamtwertung**, dauerhaft sichtbar. Eine Zeile je
  Teilnehmer mit Rangnummer, Avatar beziehungsweise Banner, Name, Punktebalken
  und Punktzahl. Platz 1 oben.
- Rechts: **Game-Karten** im 2×2-Raster mit den Top-Plätzen je Disziplin.
- Unten: Laufband oder Statuszeile mit Turniername und Fortschritt.

**Rotation:** passen nicht alle Einträge gleichzeitig hin, wird geblättert —
alle 20 Sekunden, für die Game-Karten wie für die Gesamtwertung, beides über
denselben Hook (`useRotation`). Ein Game, das gerade einen neuen Score bekommen
hat, bleibt für einen Zyklus stehen.

Die Gesamtwertung zeigt fünf Zeilen je Seite. Mehr passen in das Panel nicht,
ohne dass Name und Punktzahl auf zehn Meter unleserlich werden; ab dem sechsten
Teilnehmer wandert also der Ausschnitt, während die Reihenfolge steht. Passt
alles auf eine Seite, teilen sich die Zeilen die Höhe des Panels wie bisher —
erst beim Blättern wird die Zeilenhöhe fest, sonst wäre eine halbvolle letzte
Seite sichtbar anders hoch als die erste.

**Countdown:** eine Disziplin mit `status: 'running'` und gesetztem `endsAt`
trägt ihre Restzeit im Statusfeld der Karte (`LÄUFT · 12:34`). Der Takt läuft
lokal gegen `endsAt`, nicht gegen einen Serverwert — der Zielzeitpunkt steht
fest, also braucht die Sekunde keinen Roundtrip. Bei 0 steht `ZEIT UM`; der
Status bleibt, bis ihn jemand im Control-Panel umschaltet. Absicht: eine Runde,
die eine halbe Minute überzieht, soll nicht hinter dem Rücken des
Veranstalters als beendet gelten.

**Animation:** Motion (Paket `motion`, Import aus `motion/react`), `layout`
plus `AnimatePresence` auf der Liste. Easing bewusst gestuft statt weich, damit
die Bewegung zum Pixel-Look passt. Die Balkenlänge animiert synchron zur
Positionsänderung mit.

Reduzierte Bewegung (`prefers-reduced-motion`) wird respektiert: dann Crossfade
statt Verschieben.

---

## 7. Toasts

Bei jedem relevanten Ereignis erscheint ein Banner auf dem Board.

**Ereignistypen:** `first_score`, `personal_best`, `new_leader`,
`overtake` (Platztausch), `tie_broken`, `game_finished`,
`tournament_finished`.

Die Texte liegen kuratiert in `server/src/content/announcements.de.json`,
je Typ mehrere Varianten mit Platzhaltern (`{entrant}`, `{value}`, `{game}`,
`{rank}`). Gezogen wird zufällig, aber ohne Wiederholung, solange noch
ungenutzte Varianten übrig sind. Die Datei ist ohne Deploy anpassbar — die
Sprüche sollen vor jedem Event ans Publikum angepasst werden können.

Anzeigedauer 6 Sekunden, maximal zwei gleichzeitig, Warteschlange bei mehr.

---

## 8. Avatare und Banner

Upload über `multer` in ein gemountetes Verzeichnis, `sharp` normalisiert auf
128×128 mit Nearest-Neighbour-Skalierung, damit hochgeladene Logos den harten
Pixel-Look bekommen statt weich zu verwaschen.

Wer nichts hochlädt, bekommt einen **deterministisch aus dem Namen erzeugten
Pixel-Avatar**: ein 5×5-Raster, an der Mittelachse gespiegelt, Muster und Farbe
aus einem Hash des Namens. Clientseitig als SVG gerendert, ohne Abhängigkeit und
ohne Netzwerkaufruf.

Grenzen: 2 MB je Datei, nur PNG, JPEG und WebP, Dateiname wird serverseitig neu
vergeben.

---

## 9. Zugriffsschutz und Mandantentrennung

Ein `User`-Modell (§3), `scrypt`-Passwort-Hashing und ein signiertes
Sitzungs-Token, das in einem `httpOnly`-Cookie reist — kein `ADMIN_PIN`, kein
Token im `localStorage` mehr. Die Registrierung ist offen: ein Veranstalter
legt sich sein Konto selbst an, ohne Zutun des Betreibers.

**Jedes Konto sieht ausschließlich seine eigenen Daten.** `Tournament` und
`Player` tragen ein `ownerId`; `Team`, `Game`, `Score` und `Match` erben den
Besitz über ihr Turnier. Ein Zugriff auf ein fremdes Objekt — lesend wie
schreibend — endet mit `404`, nie `403`: eine `403` würde bestätigen, dass die
ID überhaupt existiert.

**Die gesamte Anwendung läuft über den Cloudflare Tunnel**, auch das
Control-Panel. Die Sitzung ist dadurch der einzige Zugriffsschutz; das Cookie
ist für JavaScript unlesbar (`httpOnly`) und wird bei fremdinitiierten
Requests nicht mitgeschickt (`SameSite=Lax`), ein CSRF-Token ist deshalb
verzichtbar.

Daraus folgt die Grenze in `routes/index.ts`:

| Ohne Sitzung                                          | Mit Sitzung                                    |
| ------------------------------------------------------ | ----------------------------------------------- |
| `GET /api/board/:userSlug/:tournamentSlug`, `/health`   | alles andere, **auch lesend**                  |
| `POST /api/auth/register`, `/login`, `/logout`          | `/players`, `/scores`, `/teams`, `/games`, …   |
| `/uploads/*`, Socket-Räume                              | `/leaderboard`, `/tournaments`, `/uploads`     |

Ein Besucher ohne Sitzung sieht das Board eines bekannten Kontos und sonst
nichts — kein Spielerverzeichnis, keine Rohdaten fremder Konten.
`requireUser` hängt einmal zentral in `routes/index.ts`, damit keine neue
Route offen bleiben kann; `GET /api/auth/me` ist die einzige Ausnahme
innerhalb des `/auth`-Routers, weil sie selbst eine Sitzung voraussetzt.

`POST /api/auth/login` zählt Fehlversuche je Absender (20) und über alle
zusammen (200) in einem 10-Minuten-Fenster und antwortet danach mit `429`;
`POST /api/auth/register` führt eine zweite, unabhängige Zählung, damit ein
Registrierungs-Bot nicht die Anmeldung eines echten Veranstalters mitten im
Event sperrt. Ein bereits angemeldetes Gerät bleibt von beidem unberührt.

**Turniere lassen sich über die API löschen** (`DELETE /api/tournaments/:id`,
`204`) — das war vor diesem Umbau gesperrt, weil ein durchprobierter,
geteilter PIN das ganze Event hätte löschen können. Mit einer Sitzung pro
Konto und der Besitzprüfung vor jedem Zugriff ist das Risiko auf das eigene
Konto begrenzt. Die Kaskade räumt Teams, Games, Scores und Matches mit ab.
`npm run tournament:delete` und `npm run user:delete` bleiben zusätzlich als
Werkzeug auf dem Server, für den Fall eines missbräuchlichen Kontos.

**Schadensgrenze je Konto.** Weil die Registrierung im offenen Netz steht,
begrenzt eine Quote je Konto beziehungsweise Turnier die Ressourcen (Turniere,
Spieler, Teams, Disziplinen, Uploads) unabhängig davon, wie viele Konten
entstehen — Einzelheiten in `specs/002-benutzerkonten/architecture.md`
(`services/quota.service.ts`).

**Was der Entwurf ausdrücklich nicht leistet:** Es gibt genau eine Sorte
Konto, keine Rollen, keine Co-Veranstalter und kein Teilen eines Turniers
zwischen Konten. Mail-Verifikation und ein Mail-basiertes
Passwort-Zurücksetzen fehlen bewusst (`verifiedAt` liegt dafür bereit) —
Einzelheiten und die verworfenen Alternativen (JWT, Refresh-Token-Paar,
Einladungscode, Superuser-Rolle) stehen als ADR in
`specs/002-benutzerkonten/architecture.md`.

---

## 10. Design

16-Bit-Neon (SNES/Synthwave): dunkles Violettblau als Grund, Neon-Magenta und
-Cyan als Akzente, gestufte statt weicher Verläufe, Glow-Kanten, harte 1px-Rahmen.
Bewusst nicht die reine 8-Bit-Schiene, weil Press Start 2P auf zehn Meter
Entfernung schlecht lesbar ist — Display-Font pixelig, Fließtext und Zahlen in
einem gut lesbaren Schnitt.

Die Farbpalette wird als Tailwind-Tokens hinterlegt und ist die einzige Quelle
für Farbwerte im Code. Teamfarben sind davon ausgenommen und kommen aus der DB.

Vor der Umsetzung entsteht ein **Design-Canvas** mit Artboards für Board-Screen,
Control-Panel, Team-Karte, Toast-Varianten und Palette. Erst nach Freigabe wird
in Tokens übersetzt.

**Favicon:** `public/favicon.svg` — das C aus CONTROL im selben Pixel-Schnitt
wie die Sprites aus §8, oberer Arm und Rücken in Magenta, unterer Arm in Cyan,
auf dem Board-Grund. Gezeichnet und nicht über `pixelSprite('control')`
erzeugt: der Hash liefert ein spiegelsymmetrisches Muster, das auf Tab-Größe
wie Rauschen aussieht und nichts über die App sagt. Das Raster ist 8×8 statt
5×5, damit der Strich zwei Zellen breit sein kann — bei einer Zelle sind das
im 16-Pixel-Tab drei Pixel, und die verschwimmen.

---

## 11. Deployment

Eigener Ubuntu-Server (Lenovo-Notebook, Dauerbetrieb per SSH, Deckel zu),
Docker über Portainer. GitHub Actions baut das Image, der Server pullt es per Cron.

**Ein Compose-Dienst:** `leaderboard` (Node/Express/Socket.IO). Derselbe
Express liefert das gebaute Vite-Frontend aus `dist/` aus, sobald `CLIENT_DIR`
gesetzt ist — das spart Reverse Proxy und zweiten Container und hält alles
same-origin wie der Dev-Proxy. Die Datenbank liegt bei Atlas, also gibt es
keinen `mongo`-Dienst; gemessene Latenz ~20 ms je Query, für ein Board mit ein
paar hundert Schreibvorgängen pro Abend unerheblich. Der Preis ist, dass das
Board ohne Internet steht — ein lokaler `mongo`-Dienst wäre der Plan B, falls
die Leitung am Venue unsicher ist.

**Named Volume — zwingend**, sonst sind die Bilder nach dem nächsten Rebuild
weg: `uploads` → das Upload-Verzeichnis des Servers.

**Erreichbarkeit:** Cloudflare Tunnel, öffentlich unter
`https://pixelboard.dev`. Der Connector (`cloudflared`) läuft auf demselben
Server als Prozess des Users `claude-agent`
(`/home/claude-agent/.local/bin/cloudflared tunnel run --token …`) und reicht
an 4000 auf localhost weiter — der Port bleibt deshalb an `127.0.0.1`
gebunden, eingehende Verbindungen gibt es keine. TLS und Domain kommen von
Cloudflare.

Der Tunnel ist remote verwaltet: Hostname und Ziel stehen im Zero-Trust-
Dashboard (Networks → Tunnels), nicht in einer Datei auf dem Server; das Token
im Aufruf ist ein Secret und gehört nicht ins Repo. Cloudflare kündigt
Mindestversionen per Mail an — die Version des Connectors zeigt das Dashboard,
aktualisiert wird das Binary unter `~claude-agent/.local/bin`.

Den früheren Tailscale Funnel (Port 8443) nutzt das Board nicht mehr.

API- und Socket-URL sind **nicht** konfigurierbar und müssen es nicht sein:
der Client spricht immer seinen eigenen Origin an. Lokal leitet der Vite-Proxy
`/api` und `/socket.io` weiter, im Betrieb liefert derselbe Express das gebaute
Frontend aus. Derselbe Build läuft damit auch rein lokal im Venue-Netz, falls
die Leitung am Eventabend nicht mitspielt.

---

## 12. Stand der Umsetzung

Die Datenbank enthält ausschließlich Testdaten. Es gibt **keine Migration** —
`npm --prefix server run seed -- --yes` leert alle Collections und legt ein
Beispielturnier an. Das `--yes` ist Absicht: `MONGODB_URI` zeigt auf einen
gehosteten Cluster.

### Fertig

| Bereich         | Wo                                                                                                    |
| --------------- | ----------------------------------------------------------------------------------------------------- |
| Wertungslogik   | `services/rank.ts`, `points.ts`, `standings.ts`, `announce.ts` — alle vier aus §4.5, testgetrieben    |
| Payload-Vertrag | `shared/schemas.ts`: `BoardStateSchema`, `AnnouncementSchema`, Socket-Events aus §5                   |
| Datenmodell     | Tournament, Team, Player, Game, Score — Schemas, Modelle, Indizes                                     |
| REST            | `/api/tournaments`, `/api/teams?tournamentId=…` neu; Games, Players, Scores, Leaderboard umgebaut     |
| Formatierung    | `shared/format.ts` — `formatMetricValue`, von Client und Server genutzt                               |
| Seed            | `server/src/seed.ts`                                                                                  |
| Board-Zustand   | `services/board.service.ts` + `GET /api/board/:slug` — Verkettung der vier Rule-Module                |
| Sprüche         | `content/announcements.de.json` + `createPicker()` (zufällig, wiederholungsfrei)                      |
| Realtime        | `realtime/index.ts` — Räume, `emitBoardUpdate`, `emitTournamentStatus`, verdrahtet in den Controllern |
| Zugriffsschutz  | `services/auth.service.ts`, `middleware/auth.ts`, `POST /api/auth` — HMAC-Token, Anmeldebremse, §9    |
| Upload          | `middleware/upload.ts` + `services/upload.service.ts` — 2 MB, PNG/JPEG/WebP → 128×128 PNG             |
| Disziplin-Lauf  | Statuswechsel auf der Game-Karte in `/control`, Countdown über `endsAt` auf dem Board (§3, §6)        |

`rank.ts` gruppiert über `entrantId` und wertet damit Spieler- wie
Team-Turniere. `points.ts` verlässt sich auf eine monoton fallende
`pointsTable`; erzwungen wird das im Zod-Schema **und** im Mongoose-Validator,
nicht im Rule-Modul.

Gerechnet wird über **alle** Games eines Turniers, auf dem Board stehen nur
die gepinnten. Teilnehmer sind im Team-Modus die gemeldeten Teams (auch ohne
Ergebnis), im Spieler-Modus alle mit mindestens einem Score — Spieler sind
global und haben keine Turniermeldung.

`requireUser` hängt einmal zentral in `routes/index.ts` vor allen Routen außer
`/auth` — **auch vor den lesenden** (§9). Die frühere Fassung ließ GET, HEAD
und OPTIONS durch; das entfiel mit den Benutzerkonten, öffentlich ist seitdem
nur noch `/api/board/:userSlug/:tournamentSlug`. Bildfelder nehmen laut
`ImageUrlSchema` eine externe URL **oder** einen Pfad unter `/uploads/` —
genau das, was der eigene Upload ausgibt.

Die Board-Maße hängen an `--u` — einem Canvas-Pixel des 1600×900-Entwurfs,
per `clamp()` an die kleinere Viewport-Achse gekoppelt. `.board` setzt
zusätzlich Tailwinds `--spacing` darauf, sodass jede Zahlen-Utility
unmittelbar in Canvas-Pixeln rechnet.

Der **Medaillenspiegel** im Spieler-Modal zählt über den Board-Zustand
(`boardById(id, true)`), nicht über `buildCharts`. Der Board-Zustand kennt
beide Ergebnisformen — Scores **und** Matches — und beide Turniermodi; im
Team-Modus wird der Spieler über `Team.members` auf sein Team abgebildet, denn
er selbst steht dort in keiner Wertung. Gezählt wird über alle Disziplinen,
auch die ungepinnten. Die Medaillen sind weiterhin nicht gespeichert, sondern
bei jedem Abruf gerechnet: so kann kein Zähler veralten, wenn ein Score
korrigiert wird, und das Turnierende ist kein eigener Schritt.

### Als Nächstes

Alle drei Oberflächen sind im Browser gesehen und der Durchstich vom
Control-Panel über den Socket aufs Board ist geprüft — inklusive Toasts.

1. **Auf dem Zielgerät ansehen.** Geprüft ist 1440×900 im Chrome; die
   Leinwand des Events hat weder diese Auflösung noch diesen Betrachtungs-
   abstand.
2. **Die Sprüche vor dem Event durchgehen** — `content/announcements.de.json`
   ist genau dafür da.

### Bedienung

| Weg                                         | Wozu                        |
| ------------------------------------------- | --------------------------- |
| `/control`                                  | Wertung eintragen           |
| `/control/games`                            | Disziplin starten           |
| `/board/<slug>`                             | Leinwand                    |
| `/result/<slug>`                            | Siegerehrung                |
| `npm run seed -- --yes`                     | Beispielturnier             |
| `npm run tournament:delete -- <slug> --yes` | Turnier samt Anhang löschen |

### Noch nicht angefasst

- Team-Banner und Avatare sind hochladbar, aber im Seed nicht gesetzt — das
  Board zeichnet überall die Sprites aus dem Namen.

Bestehendes bleibt bestehen: die REST-Struktur, `toJSONOptions`, die
Zod-Schemas als geteilte Wahrheit zwischen Client und Server, React Query als
Cache-Schicht.

---

## 13. Offene Punkte

- Auflösung und Seitenverhältnis der Leinwand sind unbekannt. Bis das geklärt
  ist, wird strikt auflösungsunabhängig gebaut.
- Ob es einen öffentlichen Archivzugang zwischen den Events geben soll, ist
  nicht entschieden.

## 14. Nicht im Scope

- Automatische Score-Erfassung aus den Spielen selbst
- Mehrsprachigkeit (Oberfläche ist deutsch)
- Rollen- und Rechteverwaltung über die eine Kontosorte hinaus (§9) — kein
  Superuser, keine Co-Veranstalter, kein Teilen eines Turniers
- Öffentliche Anmeldung von Teams durch die Teilnehmer selbst
