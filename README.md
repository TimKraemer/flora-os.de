# flora-os.de

Website des Café Flora in Osnabrück. Next.js (App Router), Tailwind CSS 4, Bun.

Die Seite lädt nichts von Drittanbietern. Schrift, Bilder und Instagram-Beiträge
kommen vom eigenen Server, eine Content-Security-Policy in `next.config.ts`
erzwingt das. Deshalb braucht die Seite keinen Cookie-Banner.

## Entwicklung

```bash
bun install
cp .env.example .env   # Werte eintragen
bun run dev
```

`bun run check` führt Biome, TypeScript und die Tests aus. Dasselbe prüft die CI.

## Inhalte pflegen

| Was | Wo |
| --- | --- |
| Adresse, Telefon, E-Mail, FAQ | `src/lib/site.ts` |
| Speisekarte ohne Preise (Seite `/speisekarte`, Startseite, llms-full.txt) | im Google-Unternehmensprofil (Speisekarte bearbeiten). Die Website übernimmt Änderungen innerhalb einer Stunde. Preise zeigt sie bewusst nicht an (Wunsch von Marie) |
| Öffnungszeiten | kommen aus Google Maps (Google-Unternehmensprofil pflegen) |
| Impressum, Datenschutz | `src/app/impressum/page.tsx`, `src/app/datenschutz/page.tsx` |

## Instagram-Feed

Der Server holt alle zwei Stunden das öffentliche Profil von
@cafe_flora_osnabrueck: Profilbild, Followerzahl und die letzten 8 Beiträge. Er
wandelt die Bilder in WebP um und legt sie in `DATA_DIR/instagram` ab. Besucher
bekommen nur diese Kopien zu sehen und verbinden sich nie mit Instagram.

Dafür braucht es keinen Login, kein Token und kein Business-Konto. Der Abruf
nutzt die öffentliche Profilschnittstelle der Instagram-App, so wie Elfsight
und ähnliche Widgets. Sie ist nicht offiziell dokumentiert. Ändert Instagram
etwas, schlägt der Abruf fehl (`docker compose logs` in `/opt/services/flora`
zeigt „Instagram: Abgleich fehlgeschlagen“) und die Seite zeigt den letzten
Stand weiter. Nach Fehlschlägen wartet der Server immer länger (1 h, 2 h, 4 h,
höchstens 6 h), weil Instagram häufiges Nachfragen mit längeren Sperren
(HTTP 429) beantwortet. Den Zeitpunkt des nächsten Versuchs zeigt
`data/instagram/state.json`. Die Anpassung an Änderungen bei Instagram steckt
in `src/lib/instagram/api.ts`.

Weil Instagram den Hetzner-Server immer wieder drosselt, gibt es einen Relay:
`deploy/instagram-relay.sh` läuft auf docker-box (Telekom-Anschluss, per cron
alle zwei Stunden), holt nur die Profildaten und liefert sie per SSH an
`/opt/services/flora/instagram-inbox.sh`. Der Schlüssel `~/.ssh/flora_relay`
darf auf dem Server nur dieses Skript ausführen. Die Website nimmt
`data/instagram/relay.json`, wenn der direkte Abruf scheitert, und lädt die
Bilder weiter selbst.

Stories gibt Instagram nur an eingeloggte Nutzer heraus, deshalb fehlen sie.

## Speisekarte aus Google

Der Server holt die Karte stündlich über die Google Business Profile
API (`getFoodMenus`, Cloud-Projekt „flora-os“ im Konto tiekei22@gmail.com) und
legt sie in `data/google/menu.json` ab. Einträge ohne Preis bleiben drin.
`src/lib/menu-pdf.ts` kann daraus eine Druckfassung im Layout der
InDesign-Vorlage erzeugen, wird seit Oktober 2026 aber nicht mehr
ausgeliefert (`/Speisekarte.pdf` leitet auf `/speisekarte` um). Ohne Zugangsdaten oder vor dem ersten
Abgleich gilt die Karte aus `src/lib/menu.ts`. Welche Gerichte auf der
Startseite stehen, steht ebenfalls dort (`highlightNames`).

Zugangsdaten in `/opt/services/flora/.env.production`: `GOOGLE_BP_CLIENT_ID`,
`GOOGLE_BP_CLIENT_SECRET`, `GOOGLE_BP_REFRESH_TOKEN`. Wird der Token ungültig
(Passwortänderung, Widerruf im Google-Konto), neu holen mit
`bun scripts/google-business-login.ts` und den Wert dort ersetzen.

## Bewertungen aus Google

Mit denselben Zugangsdaten holt der Server alle sechs Stunden die Bewertungen
(`reviews.list`) und legt sie in `data/google/reviews.json` ab, Namen schon auf
Vorname und Initiale gekürzt. Die englische Übersetzung, die Google an
deutsche Texte hängt, schneidet er ab. Die Startseite zeigt bei jedem Aufruf drei
zufällige deutsche oder englische Fünf-Sterne-Bewertungen mit 60 bis 420 Zeichen Text
(`src/lib/google/reviews.ts`). Soll eine Bewertung nicht erscheinen, ihre ID
dort in `hidden` eintragen.

## KI und Suchmaschinen

- `/llms.txt` und `/llm.txt`: Kurzfassung nach llmstxt.org mit aktuellen Öffnungszeiten
- `/llms-full.txt`: Karte als Text, FAQ, neueste Instagram-Texte
- JSON-LD (`CafeOrCoffeeShop`, `FAQPage`, `WebSite`) auf der Startseite
- `robots.txt` lässt Such- und KI-Crawler ausdrücklich zu, `sitemap.xml`,
  generiertes Open-Graph-Bild

## Dateien per SFTP

Vor der Next-Seite steht der nginx-Container `flora-web`
(`deploy/flora-web.conf`). Dateien in `/opt/services/flora-web/html` haben
Vorrang vor der Next-Seite: `speisekarte.html` dort ersetzt `/speisekarte`,
`index.html` die Startseite. Wird die Datei gelöscht, erscheint wieder die
Next-Fassung. Zeigt die Website nach einem Deploy etwas Altes, zuerst dort
nachsehen.

Der SFTP-Benutzer `flora-web` ist per chroot in `/opt/services/flora-web`
eingesperrt (`/etc/ssh/sshd_config.d/20-flora-web.conf` auf scortex-vm). In
`vorlage/` liegt eine schreibgeschützte HTML-Kopie der Seite zum Bearbeiten.

## Deployment

Jeder Push auf `main` läuft durch `.github/workflows/ci.yml`:

1. Lint, Typecheck, Tests
2. Docker-Image bauen und als `ghcr.io/timkraemer/flora-os.de:<sha>` und `:latest`
   in die GitHub Container Registry schieben
3. per SSH auf scortex-vm `deploy <sha>` aufrufen. Der Deploy-Schlüssel darf dort
   nur `/opt/services/flora/deploy.sh` ausführen.
4. `rollout.sh` startet den neuen Container neben dem alten, wartet auf
   `/api/health` und stoppt dann den alten. Die Seite ist dabei durchgehend
   erreichbar.

Die Dateien in `deploy/` liegen auf dem Server in `/opt/services/flora/`. Nach
Änderungen an ihnen von Hand kopieren:

```bash
scp deploy/docker-compose.yaml deploy/flora-web.conf deploy/deploy.sh deploy/rollout.sh scortex-vm:/opt/services/flora/
```

Zurück auf eine ältere Version (die letzten drei Images liegen auf dem Server):

```bash
ssh scortex-vm 'FLORA_TAG=<commit-sha> bash /opt/services/flora/rollout.sh'
```

Benötigte Repository-Secrets: `DEPLOY_SSH_KEY`, `DEPLOY_KNOWN_HOSTS`,
`DEPLOY_HOST`, `DEPLOY_USER`.
