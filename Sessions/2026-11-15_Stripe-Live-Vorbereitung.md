# 15.11.2026 — Stripe-Live-Konto: Teamzugang, Bestandsaufnahme, erste Einrichtung

Oliver hat Teamzugang zum Stripe-Konto der I²D UG. Das Live-Konto ist
verifiziert (Zahlungen und Auszahlungen frei). **Produktion läuft weiter auf
der Sandbox** — umgeschaltet wird erst, wenn Banküberweisung und
SEPA-Lastschrift im Live-Konto verfügbar sind.

## 1. Stand des Live-Kontos (`acct_1UFBIU3gxzXGCjFv`)

Nicht zu verwechseln mit der Sandbox `acct_1UFBIp3kzuRmE571`.

| Punkt | Stand |
|---|---|
| Zahlungen / Auszahlungen | frei, Abbuchungstext `ROSE ROOM-SERVICE` |
| Stripe Tax | aktiv (Bernd), Hauptsitz Saarbrücken, `txcd_10103001`, exklusiv |
| Steuer-Registrierung DE | **heute angelegt:** `taxreg_1UcBQ03gxzXGCjFv0mxxAQsH` |
| Zahlungsarten (Default `pmc_1UFBJ53gxzXGCjFvyeu5id5v`) | **heute bereinigt:** an sind Karte, Apple Pay, SEPA-Lastschrift (Wunsch gesetzt, noch nicht verfügbar); 13 andere aus (Klarna, Link, Pix, Amazon Pay, BLIK …) |
| Banküberweisung, SEPA-Lastschrift | **gesperrt**, siehe Abschnitt 2 |
| Webhook | keiner — wird erst beim Umschalten angelegt, sonst scheitern Live-Ereignisse in Produktion an der Sandbox-Signatur |
| Support-Mail | leer |
| Rechnungsnummern-Präfix | `AYGX4AHF`, soll `RS` |
| Zeitzone | Europe/Paris, soll Berlin (nur Berichte) |

Live-Schlüssel liegen in `.env.live` (von Git ignoriert), **nicht** in
`.env.local` — der Dev-Server bleibt auf der Sandbox.

## 2. Was Bernd noch tun muss

Mail-Entwurf dazu: [Mail-Bernd-Stripe-Live-2026-11-15.md](Mail-Bernd-Stripe-Live-2026-11-15.md)
(Oliver verschickt sie am 15.11., Antwort frühestens am 16.11.).

1. **Verifizierungsseite** (Einstellungen → Unternehmen → Kontodetails):
   Gründungsdatum der Gesellschaft, seine persönliche Identifikationsnummer,
   Bestätigung der Geschäftsführer. Erst danach lassen sich Banküberweisung
   (`bank_transfer_payments`, `sepa_bank_transfer_payments`) und
   SEPA-Lastschrift freischalten.
2. **Firmenname klären:** Stripe führt „Internetinformationsdienste UG“,
   Impressum und AGB „I²D UG (haftungsbeschränkt)“.
3. **Offene Live-Rechnung** `AYGX4AHF-0001` über 5,00 € an den Kunden
   „Bernd KÖHL“ stornieren (sein Test vom 28.10.).
4. **Nicht bestätigen:** den Leitfaden-Schritt „Integrationsauswahl
   bestätigen“ — er schließt die Connect-Plattformvereinbarung, RoSe ist
   keine Plattform. Abonnements, Checkout, Kundenportal, Identity ebenfalls
   ignorieren; die zwei angelegten Produkte benutzt RoSe nicht.

## 3. Danach (Oliver und Claude)

1. Im Dashboard: Banküberweisung und SEPA-Lastschrift aktivieren,
   Support-Mail, Präfix `RS`, Zeitzone, Kunden-Mails.
2. Per API: Webhook auf `https://rose-roomservice.app/api/stripe/webhook`
   mit den zehn bisherigen Ereignissen **plus** `charge.refunded`,
   `charge.dispute.funds_withdrawn`, `charge.dispute.funds_reinstated`
   (Partnerprogramm).
3. Vercel: `STRIPE_SECRET_KEY`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`,
   `STRIPE_WEBHOOK_SECRET` tauschen, redeployen, Sandbox-Webhook
   deaktivieren.
4. Folge: alle Konten bekommen neue Stripe-Kunden, Zahlungswege neu
   hinterlegen.

## 4. Nachprüfung 17.11.2026

Bernd meldet „alles nachgetragen“. Per API nachgemessen — **noch nicht
vollständig**:

- **Angekommen:** Unterlagen zur Gesellschaft (Adresse, Name, Steuernummer,
  Dokument, Nachweis der wirtschaftlich Berechtigten) stehen bei Stripe auf
  „wird geprüft“. Support-Mail ist gesetzt.
- **Fehlt weiter:** Gründungsdatum der Gesellschaft
  (`company.registration_date`) und Bernds persönliche Identifikationsnummer
  (`person_….id_number`) — beide „überfällig“ für Banküberweisung.
- **Neu:** Weil die Steuernummer geändert wurde, verlangt Stripe die
  **erneute Zustimmung zu den Nutzungsbedingungen** (`tos_acceptance`) —
  das blockiert jetzt auch die SEPA-Lastschrift (`pending`). Das kann nur
  Bernd im Dashboard bestätigen.
- **Tippfehler in der Support-Mail:** `help@internetinformatonsdiense.de`
  statt `…internetinformationsdienste.de` — sie steht auf Rechnungen.
- Unverändert: Rechnung `AYGX4AHF-0001` offen, Firmenname
  „Internetinformationsdienste  UG“, Zeitzone Paris, kein Webhook.

### Stand am Abend des 17.11.

Bernd hat im Lauf des Tages nachgezogen (Dashboard-Screenshots von Oliver,
per API gegengeprüft):

- **Nutzungsbedingungen neu bestätigt**, Aufgabe „Angaben zu einem
  Kontovertreter (Bernd Köhl)“ erledigt und aus der Liste verschwunden.
- Unter Einstellungen → Unternehmen → **Kontostatus** stehen nur noch zwei
  Aufgaben, beide „Wird überprüft“: „Eigentumsrechte an Ihrem Unternehmen
  überprüfen“ und „Firmenadresse angeben“. **Frist 01.12.2026** — sonst
  pausiert Stripe Zahlungen und Auszahlungen.
- **SEPA-Lastschrift:** `pending`, `currently_due` leer — hängt nur noch an
  Stripes Prüfung.
- **Banküberweisung** (`bank_transfer_payments`,
  `sepa_bank_transfer_payments`): weiter `unrequested`. Dafür fehlen
  Gründungsdatum und die persönliche Identifikationsnummer von **zwei**
  Personen (`person_1UFDia…` = Bernd, `person_1UcsTh…` = neu eingetragen,
  vermutlich wirtschaftlich Berechtigter). **Dafür gibt es im Dashboard
  noch keine Aufgabe** — sie erscheint erst, wenn die Banküberweisung
  beantragt ist. Bernd kann das heute nirgends eintragen.
- **Gründungsdatum der Gesellschaft: 28.10.2015** (von Oliver).
- Kontoname im Dashboard: „I²D UG(haftungsbeschränkt)“ — Leerzeichen vor
  der Klammer fehlt. Zeitzone weiter Paris. Beides auf „Kontodetails“.

**Zwei Lehren für die Arbeit am Stripe-Konto:**

- Firmendaten des eigenen Kontos lassen sich **nicht per API** ändern
  (`POST /v1/accounts/<id>`: „only on connected accounts“) — nur im
  Dashboard.
- Die API sagt, *was* fehlt, nicht *wo* es im Dashboard steht. Klickwege
  für Bernd nicht raten, sondern am Screenshot ablesen; Anforderungen
  einer nicht beantragten Zahlungsart haben gar keinen Ort.

## 5. Nachtrag 20.11.2026

**Mail von Stripe an Bernd:** „Wir konnten Ihre Domäne
internetinformationsdienste.de nicht verifizieren“. Kein Fehler an Website
oder Postfach und kein Hindernis für den Live-Start: Unter Einstellungen →
Kunden-E-Mails ist die Domain als **eigene Absender-Domain** eingetragen,
die dafür nötigen DNS-Einträge wurden aber nie angelegt. Nachgemessen
(Nameserver bei united-domains, `ns.udag.*`): im DNS stehen nur SPF und
eine Google-Verifizierung, kein `stripe-verification`-TXT, kein
`bounce`-CNAME. Empfehlung an Bernd (Antwort-Mail von Oliver): Domain bei
Stripe wieder entfernen — Rechnungen kommen dann von einer Stripe-Adresse
mit dem Firmennamen als Absender, wie in der Sandbox. Die eigene
Absender-Domain ist Kosmetik und jederzeit nachholbar.

**Stand des Kontos, per API nachgemessen:**

- **SEPA-Lastschrift ist `active`**, Zahlungen und Auszahlungen frei —
  **aber die Prüfung ist nicht bestanden**, siehe „Korrektur“ unten.
- **Banküberweisung** weiter nicht beantragt (`customer_balance` in der
  Zahlungsmethoden-Konfiguration `off`, nicht verfügbar) — das ist jetzt
  der nächste Schritt.
- Unverändert offen: Tippfehler in der Support-Mail
  (`help@internetinformatonsdiense.de`), Rechnung `AYGX4AHF-0001`,
  Kontoname ohne Leerzeichen, Zeitzone Paris, kein Webhook.

**Banküberweisung per API (20.11.):** In der Zahlungsmethoden-Konfiguration
`pmc_1UFBJ53gxzXGCjFvyeu5id5v` steht `customer_balance` jetzt auf `on` —
verfügbar ist sie damit nicht (`available: false`), und die Capabilities
`bank_transfer_payments`/`sepa_bank_transfer_payments` bleiben
`unrequested`. Beantragen lässt sich eine Capability des eigenen Kontos
**nicht per API** („only on connected accounts“) — nur im Dashboard unter
Einstellungen → Zahlungsmethoden. Fehlend laut API: Gründungsdatum und die
Identifikationsnummern beider Personen (überfällig), dazu Firmenname,
Steuernummer und Dokument der Gesellschaft.

**Korrektur am selben Tag — Stripes Prüfung ist gescheitert, nicht
abgeschlossen.** Ich hatte „keine offenen Anforderungen, keine Frist“
gemeldet; das war falsch gelesen: `GET /v1/accounts/<id>` liefert für das
eigene Konto **gar kein** `requirements`-Feld, leer hieß „nicht geliefert“.
Maßgeblich sind die Capability-Endpunkte
(`…/capabilities/card_payments`) und der Kontostatus im Dashboard. Dort
(Screenshot von Oliver) stehen zwei aktive Aufgaben, **Frist 01.12.2026,
sonst pausieren Zahlungen und Auszahlungen**:

- „Eigentumsrechte an Ihrem Unternehmen überprüfen“ — das hochgeladene
  Dokument zu den wirtschaftlich Berechtigten ist **kein akzeptierter
  Dokumenttyp** (`verification_document_type_not_supported`).
- „Nachweis über Ihr Unternehmen vorlegen“ — zur **Steuernummer** findet
  Stripe nichts (`verification_failed_other`), und das Firmendokument
  **passt nicht zur angegebenen Nummer**
  (`verification_failed_id_number_match`). Fällig: `company.name`,
  `company.tax_id`, `company.verification.document`.

Stripe bietet als Alternative zu Name + Steuernummer an: Name, Adresse und
ein Nachweis der wirtschaftlich Berechtigten. Naheliegende Ursache (nicht
belegt): Firmenname „Internetinformationsdienste  UG“ gegen die
Registerschreibweise, und Steuernummer statt Handelsregisternummer
(HRB 102734, Amtsgericht Saarbrücken) im Feld. Das Formular „Banküberweisungen
aktivieren“ (Zahlungsmethoden → Banküberweisungen → … → Aktivieren) fragt
genau diese Firmendaten ab: Firmenname laut Register, HRB-Nummer,
Amtsgericht, Registrierungsdatum, danach Identitätsprüfung mit Ausweis und
Selfie. Oliver hat es nicht ausgefüllt — Bernds Daten.

Mail an Bernd dazu: [Mail-Bernd-Stripe-Live-2026-11-20.md](Mail-Bernd-Stripe-Live-2026-11-20.md).
Die Antwort an ihn zur Absender-Domain ging getrennt heraus. **Stand: Warten
auf Bernds Rückmeldung.**

## 6. Nachprüfung 24.11.2026

Per API nachgemessen (Capability-Endpunkte):

- **Bernd hat neu eingereicht:** Die Fehler vom 20.11. sind weg (`errors`
  leer, `currently_due` für Karte leer). Firmenname, Steuernummer,
  Firmendokument, Adresse und Nachweis der wirtschaftlich Berechtigten
  stehen auf **„wird geprüft“** — entschieden hat Stripe noch nicht, die
  **Frist 01.12.** steht weiter im Konto.
- **Neu fällig:** Eine dritte Person ist eingetragen
  (`person_1UfNpP…`), für sie fehlt die **Identitätsprüfung mit Selfie**
  (`verification.proof_of_liveness`) — bereits für die SEPA-Lastschrift
  fällig.
- **Erledigt:** Support-Mail ohne Tippfehler
  (`help@internetinformationsdienste.de`), Firmenname „I² D Internet
  Informationsdienste UG (haftungsbeschränkt)“.
- **Banküberweisung weiter nicht beantragt** (`unrequested`). Fehlend:
  Gründungsdatum, Identifikationsnummern von jetzt **drei** Personen,
  Selfie-Prüfung der dritten.
- Unverändert: Rechnung `AYGX4AHF-0001` offen, Zeitzone Paris, kein
  Webhook.

### Am Abend des 24.11. — Personen bereinigt, Banküberweisung beantragt

- Die dritte Person war **Oliver**: Bernd hatte ihn am 24.11. als
  Kontovertreter eingetragen. Zurückgestellt (mit Bernds Okay, von Oliver
  im Dashboard): **Bernd ist Kontovertreter und Inhaber**, sein doppelter
  Inhaber-Eintrag vom 17.11. ist entfernt, das Land seiner Adresse steht
  auf Frankreich (vorher „Sarreguemines DE“). Oliver bleibt als Person
  **ohne Rolle** gelistet — ein Entfernen-Knopf fehlt, Stripe verlangt für
  ihn nichts; er soll die Rolle später übernehmen („Ändern“).
- **Banküberweisung beantragt:** Gründungsdatum von Oliver eingetragen,
  Steuer-ID von Bernd selbst. `sepa_bank_transfer_payments` ist
  `requested`, Status **`pending`**, nichts mehr fällig; `customer_balance`
  in der Zahlungsmethoden-Konfiguration `available: true`.
  `bank_transfer_payments` (ohne SEPA) bleibt `unrequested` — RoSe nutzt
  `eu_bank_transfer`.
- Alles hängt jetzt an **Stripes Prüfung der Firmenunterlagen**
  (`pending_verification`, Frist 01.12.).
- **Testrechnung `AYGX4AHF-0001` storniert** (per API, `void`).
- **Zeitzone auf Europe/Berlin** gestellt (Oliver, im Dashboard).
- **Rechnungspräfix `RS`** (Oliver, Einstellungen → Billing → Rechnungen;
  fortlaufend auf Kontoebene, nächste Live-Nummer 2). Per API nicht
  prüfbar — das Kontoobjekt liefert das Präfix nicht; sichtbar an der
  ersten Live-Rechnung (`RS-0002`).
- **Kontoname im Dashboard** dem Firmennamen angeglichen (Oliver; per API
  bestätigt, `settings.dashboard.display_name`).
- **Banküberweisung ist `active`** (`sepa_bank_transfer_payments`, kurz
  nach dem Antrag). Damit sind Karte, SEPA-Lastschrift und Banküberweisung
  aktiv — die Prüfung der Firmenunterlagen läuft aber weiter
  (`pending_verification` unverändert, Frist 01.12.); scheitert sie,
  pausiert Stripe Zahlungen und Auszahlungen.
- **Lehre:** „Personen“ in der API sind die Personen der Gesellschaft
  (Einstellungen → Unternehmen → Kontodetails → „Management und
  Eigentum“), nicht die Teammitglieder unter „Personal und Sicherheit“.
  Auslesen geht per `GET /v1/accounts/<id>/persons`.

## 7. 01.12.2026 — Prüfung erneut gescheitert, Ursache Zahlendreher

Oliver und Bernd gemeinsam am Dashboard (Screenshots, nicht per API
nachgemessen — auf Olivers zweitem Rechner unter `C:\Coding_Projekte\rose`
fehlten `.env.local` und `.env.live`; dort liegen jetzt leere Vorlagen).

- **Kontostatus am Morgen:** Aufgabe „Nachweis über Ihr Unternehmen
  vorlegen“, Dokumenttyp „Proof of tax id“, Datei `HR_Auszug.pdf`, Meldung
  „Die ID-Nummer konnte nicht bestätigt werden“. Auswirkungen laut Stripe:
  Auszahlungen ab 01.12.2026 pausiert, Zahlungen ab 15.12.2026.
- **Ursache gefunden: Zahlendreher in der eingetragenen Steuernummer.**
  Das erklärt alle bisherigen Meldungen — sie betrafen immer die Nummer
  (`verification_failed_other`: zur Nummer nichts gefunden;
  `verification_failed_id_number_match`: Dokument passt nicht zur Nummer),
  nie den Namen. Dazu kam, dass als Nachweis der Steuernummer ein
  Handelsregisterauszug hochgeladen war, der gar keine Steuernummer
  enthält.
- **Korrigiert und neu eingereicht:** Steuernummer berichtigt; Stripe hat
  jetzt den Handelsregisterauszug (HRB-Nummer) **und** ein Schreiben des
  Finanzamts mit der Steuernummer. Das Dashboard zeigt „Überprüfung läuft
  … 2–3 Tage“.
- **Restrisiko Schreibweise:** Handelsregister und alle Unterlagen der
  Gesellschaft schreiben „I² D Internet Informationsdienste UG
  (haftungsbeschränkt)“, das Finanzamt kann die hochgestellte Ziffer nicht
  darstellen und schreibt „I 2 D …“. Bisher hat Stripe den Namen nie
  beanstandet. Für den Fall, dass es das jetzt tut, liegt eine Mail an den
  Stripe-Support bereit:
  [Mail-Stripe-Support-2026-12-01.md](Mail-Stripe-Support-2026-12-01.md)
  — **nicht verschickt.**
- **Die Frist ist für RoSe folgenlos:** Im Live-Konto finden noch keine
  Zahlungen statt (Guthaben 0,00 €), Produktion läuft auf der Sandbox.
  Die Pause verschiebt nur das Umschalten.

**Zum Zahlungslauf-Test nach dem Umschalten** (Wunsch von Oliver und
Bernd): Im Live-Konto gibt es keine Testkarten — der Test kostet echtes
Geld (eigenes Konto, Mindestbetrag 5 €, danach erstatten; die Erstattung
prüft zugleich den Weg bis ins Provisionsbuch). Der Monatslauf rechnet nur
abgeschlossene Monate ab, und der Freimonat deckt Registrierungsmonat plus
Folgemonat: Ein neu angelegtes Konto bekäme erst im übernächsten Monat
eine Rechnung. Für den Test also ein Konto nehmen, dessen Freimonat vorbei
ist, oder das Registrierungsdatum eines Testkontos zurückdatieren.

### Am Abend des 01.12. — Antwort von Stripe: Dokument nicht zulässig

Stripe hat noch am selben Tag entschieden (Screenshots von Oliver, nicht
per API nachgemessen):

- **Neue Meldung** an der Aufgabe „Nachweis über Ihr Unternehmen
  vorlegen“, Dokumenttyp „Proof of tax id“, Datei `Steuer_Nr.JPG`: „Das
  Dokument ist kein zulässiges Verifizierungsdokument.“ Die **Nummer** wird
  nicht mehr beanstandet, der **Name** weiterhin nicht. Fristen unverändert
  (Auszahlungen ab 01.12., Zahlungen ab 15.12. pausiert).
- **Stripes Liste für Deutschland** (docs.stripe.com/acceptable-verification-documents,
  Reiter „Unternehmensdokumente“): Gesellschaftsvertrag/Satzung,
  Vereinsregisterauszug, Handelsregisterauszug, Teilungserklärung,
  Jahresabschluss, Stiftungsurkunde, Grundbuchauszug, Freistellungsbescheid,
  Bundes-/Landesgesetz, Gewerbeschein, Gewerbeanmeldung,
  **USt-Registrierung**. Ein allgemeines Schreiben des Finanzamts steht
  nicht darauf.
- **Ein Dokument muss drei Dinge tragen:** vollständigen Firmennamen wie
  in den Einstellungen, Steuernummer des Finanzamts, Firmenadresse. Von der
  Liste trägt die Steuernummer nur die „USt-Registrierung“ (Annahme: die
  Mitteilung des Finanzamts über die Erteilung der Steuernummer, notfalls
  ein Umsatzsteuerbescheid), manchmal der Jahresabschluss; der
  Freistellungsbescheid gilt nur für Gemeinnützige.
- **Allgemeine Regeln derselben Seite:** Scans als PDF direkt vom
  Original, JPG/PNG nur als unbearbeitetes Farbfoto des Papiers, keine
  Screenshots, alle Seiten, nichts abgeschnitten.
- **Die Schreibweise wird wichtiger:** Jedes Dokument mit Steuernummer
  kommt vom Finanzamt, also mit „I 2 D“ statt „I² D“ — und die Liste
  verlangt die Übereinstimmung des Namens ausdrücklich.
- **Offen:** Was `Steuer_Nr.JPG` für ein Schreiben war (Typ, Foto oder
  Scan, ganz oder Ausschnitt). Oliver bespricht das am 02.12. mit Bernd.

## 🔖 Wiederaufnahme

**Stand 01.12.2026 abends:** Von unserer Seite ist im Live-Konto alles
erledigt (Abschnitt 6), alle drei Zahlungsarten waren am 24.11. aktiv. Die
Prüfung der Firmenunterlagen ist am 01.12. mit korrigierter Steuernummer
neu eingereicht und **am selben Tag abgelehnt** worden — diesmal wegen des
Dokumenttyps, nicht wegen der Nummer (Abschnitt 7, „Am Abend“).

1. **Nächster Versuch (nach dem Gespräch mit Bernd am 02.12.):** die
   Mitteilung des Finanzamts über die Steuernummer vollständig als
   PDF-Scan hochladen, als Typ „USt-Registrierung“, falls der Dialog
   fragt. **Parallel** die Mail an den Stripe-Support schicken
   ([Mail-Stripe-Support-2026-12-01.md](Mail-Stripe-Support-2026-12-01.md),
   noch umzuschreiben) mit zwei Fragen: welches Dokument bei einer
   deutschen UG als „Proof of tax id“ gilt, und ob „I 2 D“ auf
   Finanzamt-Papieren als Übereinstimmung mit „I² D“ zählt. Jeder
   Fehlversuch kostet Tage.
   Ergebnis ablesen: Einstellungen → Unternehmen → Kontostatus (keine
   Aufgabe mehr = bestanden) oder per API
   (`GET /v1/accounts/<id>/capabilities/<name>` mit dem Schlüssel aus
   `.env.live`: `pending_verification` und `errors` leer).
2. **Dann umschalten** (Abschnitt 3), nicht vorher: Kunden-Mails im
   Dashboard, Webhook per API (zehn Ereignisse plus die drei des
   Partnerprogramms), Schlüssel in Vercel tauschen, redeployen,
   Sandbox-Webhook deaktivieren; Zahlungswege der Konten neu hinterlegen.
3. **Zahlungslauf testen** (Abschnitt 7). Die erste Live-Rechnung muss
   `RS-0002` heißen.

Später: Oliver als Kontovertreter (Kontodetails → „Kontovertreter/in
ändern“; dann Steuer-ID, Ausweis und Selfie von Oliver).
