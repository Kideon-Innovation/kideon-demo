# Kapazitäts-Cockpit für die Partnerrunde — Vorbereitung Live-Coding-Seminar

Wir bauen live ein **Kapazitäts-Cockpit für die Partnerrunde** — eine neue View im bestehenden „Kanzlei Cockpit" (`index.html`), die einer Steuerkanzlei in der wöchentlichen Partnerrunde zeigt, wer überlastet ist, wo Luft ist und ob eingestellt werden muss. Zielgruppe sind die anwesenden Kanzleien — Partner:innen und Berufsträger:innen, die genau diese Frage real jede Woche stellen. Der Use Case ist stark, weil er ein echtes, wiederkehrendes Entscheidungsproblem trifft und dabei **keine Mandantendaten-Inhalte** berührt — nur Stunden- und Kapazitätszahlen. Präsentation: **Justus Weweler** und **Jörg Bartnick**, organisiert von Ole.

**Datenbasis (durchgängig):** Kanzlei Dr. Keller, Partnerrunde, KW 26, 18 Mitarbeitende, 4 Teams.

---

## Warum dieser Use Case sitzt

Die Partnerrunde stellt sich Woche für Woche dieselbe Frage: **„Wer ist überlastet, wo haben wir Luft, müssen wir einstellen?"** Beantwortet wird das heute meist aus dem Bauch heraus oder mit einer Excel-Tabelle, die niemand wirklich pflegt — und die das Gesamtbild zeigt, aber nie die Team-Realität. Ein Cockpit macht aus dieser Bauchentscheidung eine **datengetriebene** Entscheidung: derselbe Blick, jede Woche, mit Zahlen statt Gefühl.

Das passt exakt zu Kideons Positionierung:

- **Augmentation statt Rip-and-Replace.** Wir bauen *in die Welt der Kanzlei* — die View setzt auf vorhandene Daten (Zeiterfassung, DATEV) auf, sie ersetzt nichts, sie macht Vorhandenes sichtbar.
- **„Wir bauen in deine Welt."** Das Cockpit ist Teil des bestehenden Kanzlei-Cockpits, nicht ein weiteres fremdes Tool.
- **„KI fasst Mandantendaten nie an."** Kapazitäts- und Auslastungsdaten sind *aggregierte Stundenzahlen* — keine Inhalte aus Mandantenakten. Das ist eine **saubere §203-Story**: Wir reden über „Team B hat 145 Soll-Stunden und liegt bei 104 %", nie über *was* in einem Mandat steht.
- **Proof over Promise.** Wir versprechen das nicht — wir bauen es in 30 Minuten live vor den Augen der Kanzleien. Das ist der Beweis.

---

## Die Daten-Story (ein roter Faden)

Die ganze Präsentation folgt einer einzigen Erzählung — das Cockpit deckt Schritt für Schritt etwas auf, das aggregierte Zahlen verstecken:

1. **Das Gesamtbild wirkt gesund.** Gesamt-Auslastung **89 %** (Soll 635 h/Woche, Ist 565 h). Klingt nach „alles im grünen Bereich, kein Handlungsbedarf".
2. **Aber das Aggregat verschleiert.** Schaut man auf die Teams, kippt das Bild: **Team Weber (Einkommensteuer) brennt bei 104 %** (−6 h, überlastet), während **Team Hofmann (Beratung) sich bei 68 % langweilt** (+32 h frei). Der Durchschnitt von 89 % ist nur deshalb so „gesund", weil Überlastung und Leerlauf sich wegmitteln.
3. **Der eigentliche Hebel ist Umverteilung, nicht Einstellung.** Insgesamt **102 h/Woche freie Kapazität** (v. a. Beratung +70 h). Bevor man teuer einstellt, kann man umverteilen.
4. **Aber es gibt ein akutes Fristen-Risiko.** **12 ESt-Mandate** sind nicht im Plan — die ESt-Erklärungen mit Frist **31.07.2026** brauchen ~190 h, verfügbar sind ~150 h. Das löst Umverteilung allein nicht; hier braucht es kurzfristig zusätzliche Kapazität.
5. **Ende: drei konkrete Entscheidungen für die Partnerrunde** — sofort, kurzfristig, mittelfristig (siehe unten).

Weitere Eckzahlen am roten Faden: **2 Teams im Engpass**, **abrechenbare Quote 74 %** (Ziel 78 %). Engpass nach Leistungsart über 8 Wochen ist klar: **ESt −60 h** und **JA −30 h** fehlen, **Beratung +70 h** ist über. Genau diese Schieflage erzählt die Geschichte.

---

## Ablauf 11:00–11:30 — Use Case + Live-Build-Start

**~11:00–11:05 — Use Case framing (5 Min).** Die Frage der Partnerrunde stellen („Wer ist überlastet, wo ist Luft, müssen wir einstellen?"), heutige Antwort (Bauchgefühl/Excel) gegenüberstellen, Kideon-Positionierung kurz andeuten (in deine Welt, keine Mandantendaten). Dann: „Schauen wir's uns an — wir bauen das jetzt."

**~11:05–11:30 — Live-Build.** Build-Reihenfolge bewusst dramaturgisch und entrisikiert:

| # | Schritt | Warum hier |
|---|---------|-----------|
| a | **Sidebar-Navigation + leere View „Partnerrunde"** (`switchView`) | Sofortiger sichtbarer Erfolg: ein Klick, die View erscheint. Funktioniert garantiert, gibt Sicherheit. |
| b | **Header + KPI-Kacheln** (Gesamt-Auslastung 89 %, Engpässe, Freie Kapazität, Fristen-Risiko, Abrechenbar) | Das „gesunde" Gesamtbild — Setup für den Aha. |
| c | **Team-Auslastungs-Balken** | **Der Aha-Moment:** Aggregat vs. Team-Realität. Weber 104 %, Hofmann 68 %. Kommt bewusst früh. |
| d | **Engpass-Heatmap nach Leistungsart** | Untermauert: ESt −60 h, Beratung +70 h. |
| e | **Fristen-Risiko** | Das Akute: 12 ESt-Mandate nicht im Plan, Frist 31.07. |
| f | **Einzel-Auslastung** | Die Treiber konkret: Julia Brenner 112 %, Weber 108 %. |
| g | **Entscheidungsvorlagen** | Der Payoff: 3 Entscheidungen für die Partnerrunde. |

**Warum diese Reihenfolge:** Jeder Schritt ist für sich vorzeigbar — falls die Zeit knapp wird, kann man nach jedem Block sauber abbrechen und hat trotzdem etwas Fertiges. Der erste Schritt (a) ist der sicherste und liefert sofort sichtbaren Erfolg. Das **stärkste Aha — Weber überlastet, während das Gesamtbild gesund aussieht — kommt früh (c)**, bevor die Aufmerksamkeit nachlässt. Die Schritte d–g vertiefen und führen zum Payoff, sind aber nicht nötig, um den Punkt zu landen.

---

## Was bei welchem Schritt gesagt wird (Narration)

Pro Build-Schritt ein Satz, der Code mit Wert verbindet:

- **(a) Sidebar + leere View:** „Erstmal die Navigation — ein neuer Menüpunkt ‚Partnerrunde'. Klick — und schon haben wir unsere eigene Seite. Hier wächst gleich das Cockpit."
- **(b) KPI-Kacheln:** „Oben das Gesamtbild der Kanzlei: 89 % Auslastung. Sieht erstmal entspannt aus, oder? Merken Sie sich die Zahl."
- **(c) Team-Balken:** „Und jetzt wird's interessant: derselbe Durchschnitt, aufgeteilt nach Teams. Team Weber bei 104 % — die brennen. Team Beratung bei 68 % — da ist Luft. Die 89 % haben das versteckt."
- **(d) Engpass-Heatmap:** „Nach Leistungsart wird's eindeutig: bei der Einkommensteuer fehlen 60 Stunden, bei der Beratung sind 70 übrig. Das ist kein Personalproblem, das ist ein Verteilungsproblem."
- **(e) Fristen-Risiko:** „Aber es gibt etwas Dringendes: 12 ESt-Mandate passen nicht mehr in den Plan bis zum 31.07. Das sehen Sie hier sofort — nicht erst im Juli."
- **(f) Einzel-Auslastung:** „Und namentlich: Frau Brenner bei 112 %, Frau Weber bei 108 %. So konkret kann die Partnerrunde reden, ohne in irgendeine Mandantenakte zu schauen."
- **(g) Entscheidungsvorlagen:** „Und am Ende keine Diagramme zum Selbstinterpretieren, sondern drei fertige Entscheidungen: sofort umverteilen, kurzfristig Aushilfe, mittelfristig einstellen. Genau das, was die Partnerrunde beschließen muss."

---

## Rollen-Split Justus / Jörg

Vorschlag (nicht in Stein gemeißelt):

- **Driver (tippt & treibt den Build):** schreibt den Code, kommentiert kurz was er tut, hält das Tempo.
- **Narrator (moderiert & erzählt die Story):** hält den roten Faden, übersetzt jeden Schritt in Kanzlei-Wert (Narration oben), beobachtet die Reaktionen im Raum und greift Fragen/Reaktionen auf.

**Sinnvolle Wechselschnitte:** nach Schritt (b) tauschen (Setup ist gelegt, ab (c) wird's inhaltlich spannend) und ggf. vor (g) noch einmal, damit beide einmal „den Aha" und einmal „den Payoff" tragen. Wer was macht, gern nach Tagesform — wichtig ist nur, dass durchgehend **einer tippt und einer erzählt**, nie beide gleichzeitig still am Code.

---

## 12:30–13:00 — Fertigen Prototyp zeigen & Fragen

Hier zeigen wir die **fertige Referenz-View „Partnerrunde"**, die bereits im Repo (`index.html`) liegt — als polierter Endzustand dessen, was wir um 11:00 angefangen haben. Walk-through von oben nach unten:

1. **Header & KPIs** — Kanzlei Dr. Keller, KW 26, 89 % Gesamt, 2 Engpässe, 102 h frei, 12 Mandate Fristen-Risiko, 74 % abrechenbar.
2. **Team-Auslastung** — Weber 104 % überlastet, Hofmann 68 % frei (die Tabelle unten).
3. **Engpass nach Leistungsart** — ESt −60 h, JA −30 h, Beratung +70 h.
4. **Fristen-Risiko** — ESt 47 offen, ~190 h nötig, ~150 h da → 12 nicht im Plan; JA 23 offen, im Plan.
5. **Einzel-Auslastung** — Brenner 112 %, Weber 108 % als Treiber.
6. **Entscheidungsvorlagen — der Payoff:** die drei Entscheidungen klar landen (siehe Tabelle). Botschaft: „Das ist, was in 30 Minuten entsteht — und es ist Ihr Cockpit, mit Ihren Zahlen."

### Teams (KW 26)

| Team | Leitung | Bereich | Pers. | Soll h | Auslastung | Abrechenbar | Saldo | Status |
|------|---------|---------|------:|------:|-----------:|------------:|------:|--------|
| A | Dr. Martin Keller | Jahresabschluss | 5 | 180 | 92 % | 78 % | — | Optimal |
| B | Dr. Sabine Weber | Einkommensteuer | 4 | 145 | **104 %** | 81 % | −6 h | **ÜBERLASTET** |
| C | Thomas Brandt | FiBu/Lohn | 6 | 210 | 86 % | 71 % | +29 h | Optimal |
| D | Dr. Petra Hofmann | Beratung/Sonderprojekte | 3 | 100 | 68 % | 64 % | +32 h | Freie Kapazität |

### Engpass nach Leistungsart (Bedarf vs. Kapazität, 8 Wochen)

| Leistungsart | Bedarf | Kapazität | Saldo |
|--------------|------:|---------:|------:|
| Jahresabschluss (JA) | 320 | 290 | −30 h |
| Einkommensteuer (ESt) | 410 | 350 | **−60 h** |
| Finanzbuchhaltung (FiBu) | 240 | 280 | +40 h |
| Lohn | 130 | 140 | +10 h |
| Beratung | 90 | 160 | **+70 h** |

### Einzel-Auslastung (Engpass-Treiber)

| Mitarbeiter:in | Bereich | Auslastung |
|----------------|---------|-----------:|
| Julia Brenner | ESt | **112 %** |
| Dr. Sabine Weber | ESt | 108 % |
| Michael Stark | JA | 98 % |
| Dr. Martin Keller | JA | 94 % |
| Thomas Brandt | FiBu | 88 % |
| Lena Vogt | FiBu | 82 % |
| Dr. Petra Hofmann | Beratung | 66 % |
| Sandra Klein (Teilzeit) | Beratung | 61 % |

### Entscheidungsvorlagen (der Payoff)

| # | Entscheidung | Wirkung | Horizont |
|---|--------------|---------|----------|
| 1 | **Umverteilung:** 2 ESt-Mandate Weber → Hofmann | Weber 104 % → ~96 % | **sofort** |
| 2 | **Temporäre ESt-Aushilfe** 20 h/Woche bis 31.07. | schließt Fristen-Lücke (12 Mandate) | **kurzfristig** |
| 3 | **Strukturelle Einstellung** 1 VZ-Berufsträger:in ESt/JA ab Q4 | schließt −90 h/Woche über JA + ESt | **mittelfristig / Partner-Entscheid** |

---

## Q&A — wahrscheinliche Fragen & Antworten

**„Woher kommen die Auslastungsdaten?"**
Aus eurer Zeiterfassung bzw. DATEV — *aggregiert* zu Stunden je Team und Person. Es sind reine Kapazitäts- und Stundendaten, keine Inhalte aus Mandantenakten.

**„Ist das DSGVO- und §203-konform?"**
Ja. Das Cockpit verarbeitet nur Kapazitäts- und Stundenzahlen — die KI fasst Mandantendaten nie an. Wir reden über „Team B bei 104 %", nie über *was* in einem Mandat steht. Genau das macht den Use Case so sauber.

**„Können wir unsere echten Teams und Zahlen sehen?"**
Was Sie heute sehen, ist ein Mockup mit Beispieldaten (Kanzlei Dr. Keller). Im echten Build kommen *eure* Teams, eure Bereiche und eure Stunden rein — Struktur und Logik bleiben gleich.

**„Aktualisiert sich das live?"**
Im echten Einsatz ja — eine Anbindung an die Zeiterfassung ist möglich, sodass die Zahlen z. B. jede Woche zur Partnerrunde aktuell sind. Im heutigen Mockup sind die Daten fest hinterlegt.

**„Wie lange dauert so ein echtes Cockpit?"**
Sie haben den Grundbau gerade in ~30 Minuten live gesehen — das ist Proof over Promise. Ein produktives Cockpit mit Datenanbindung und euren echten Zahlen ist eine Frage von Tagen bis wenigen Wochen, nicht von Monaten.

**„Wie grenzt sich das von einer Plattform / einem Standardtool ab?"**
Wir bauen *in eure Welt* hinein, statt euch in ein fremdes System zu zwingen. Es wird Teil eures bestehenden Cockpits, an eure Bereiche und Begriffe angepasst — Augmentation, kein Rip-and-Replace.

**„Was kostet das?"**
Hängt vom Umfang ab (Datenanbindung, Anzahl Views, Integrationen). Sinnvoll ist ein kleiner, klar umrissener erster Use Case wie dieses Cockpit — Wert zeigen, dann ausbauen. Konkrete Zahlen klären wir individuell.

**„Was, wenn unsere Teams ganz anders geschnitten sind?"**
Kein Problem — Teams, Leistungsarten und KPIs sind frei definierbar. Die hier gezeigte Struktur (Teams, Engpass nach Leistungsart, Fristen, Entscheidungsvorlagen) ist die Vorlage, die wir auf eure Kanzlei zuschneiden.

---

## Technische Spickzettel-Notizen

- **Statisches HTML, kein Build-Step.** Die ganze App ist `index.html` — einfach im Browser öffnen. Kein Server, kein npm, läuft offline.
- **Neue View anlegen** (Muster aus dem bestehenden Code):
  - Sidebar-Item: `<li class="sidebar-nav-item" data-view="kapazitaet">…Partnerrunde…</li>` (existiert bereits).
  - View-Container: `<div class="main-scroll" id="view-kapazitaet"> … </div>`.
  - Umschalten: `switchView('kapazitaet')` — die Funktion liegt im Skript-Block (um Zeile ~3941) und schaltet `view-<name>` aktiv; `'kapazitaet'` ist bereits in `allViews` (Zeile ~3928) registriert.
- **Design wiederverwenden:** shadcn-Tokens in oklch sind als CSS-Variablen vorhanden. Vorhandene Klassen nutzen — `.dash-card` (+ `.dash-card-label` / `.dash-card-value` / `.dash-card-sub`) für KPI-Kacheln, die Balken-/Badge-Klassen (`.badge`) für Auslastung und Status. Nicht neu erfinden — kopieren und anpassen.
- **Daten inline.** Alle Zahlen direkt ins HTML (wie im restlichen Cockpit), kein Fetch.
- **Fallback, wenn der Live-Build hakt:** Die fertige Referenz-View „Partnerrunde" ist bereits im Repo. Im Zweifel jederzeit per Sidebar-Klick / `switchView('kapazitaet')` auf den Endzustand umschalten und von dort weitererzählen. Niemand merkt den Schnitt, die Story bleibt intakt.

---

## Checkliste vor dem Seminar

- [ ] **`index.html` lokal offen & getestet** — im Browser geöffnet, alle Views klicken durch.
- [ ] **Referenz-View „Partnerrunde" geprüft** — ist da, sieht poliert aus, Zahlen stimmen (89 %, Weber 104 %, 12 Mandate …).
- [ ] **Sichtbarkeit:** Zoom-Level / Schriftgröße im Browser so groß, dass die hintere Reihe alles liest; Editor-Schrift ebenfalls groß.
- [ ] **Backup-Screenshot** der fertigen View auf dem Desktop (Notfall, falls der Browser zickt).
- [ ] **Rollen geklärt** — wer Driver, wer Narrator, Wechselschnitte abgesprochen.
- [ ] **Netz/Proxy egal** — alles läuft offline, kein Internet nötig. Trotzdem WLAN-Stress vermeiden.
- [ ] **Beispieldaten-Disclaimer parat** — „Das sind Beispieldaten (Kanzlei Dr. Keller); im echten Build kommen eure Zahlen rein."
- [ ] **Build-Reihenfolge im Kopf** — a→g, und das Wissen: nach jedem Block kann man sauber landen.
