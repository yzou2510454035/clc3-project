# Exportkontroll- und Zolldeklarations-Pipeline (Cloud SQL vs. Firestore)

**Typ B: Wissenschaftliche Analyse**

In diesem Projekt wird eine serverlose Exportkontroll- und Zolldeklarations-Pipeline in Java auf Google Cloud Run entwickelt. Das System wird in zwei identischen Varianten implementiert, um eine **relationale Datenbank (Cloud SQL / PostgreSQL)** systematisch mit einer **NoSQL-Datenbank (Firestore)** unter gleicher Last zu vergleichen.

---

## Ablauf der Pipeline

1. **Empfang & Speicherung:** Eine Warensendung (HS-Tarifnummer, Materialcharakteristika, Empfängerdaten) wird über einen REST-Endpoint empfangen und zunächst in der jeweiligen Datenbank persistiert.
2. **Pre-Screening (Bloom Filter):** Ein In-Memory Bloom Filter prüft die Sendung auf mögliche Treffer in Kontrolllisten (z. B. sanktionierte Empfänger, Exportregulierungen).
   - **Kein Treffer:** Die Sendung wird als `not relevant` markiert. Ein automatischer Function-Trigger erstellt eine XML-Exportdeklaration, sendet sie an einen konfigurierbaren Endpoint und sperrt den Datensatz für weitere Änderungen.
   - **Möglicher Treffer (Analyse-Service):** Ein Analyse-Service lädt weitere relevante Daten per Datenbank-Query und ermittelt bzw. speichert passende Export-Control-Nummern für die Warensendung. Der Datensatz bleibt über REST-Endpoints editierbar und wird erst nach manueller Freigabe als XML versendet und gesperrt.

---

## Evaluierung & Vergleichskriterien

Mithilfe automatisierter Last- und Abfrageskripte werden beide Systemvarianten unter identischer Last anhand folgender Metriken verglichen:

- **Leselatenz:** REST-Endpoints für Abfragen sowie Datenbank-Queries des Analyse-Service
- **Schreiblatenz (Write Latency):** REST-Endpoints für das Anlegen neuer Warensendungen und Updates
- **Effizienz des Bloom Filters:** Anzahl der eingesparten Datenbank-Zugriffe
- **Skalierungsverhalten:** Performance und Verhalten unter hoher Last
- **Betriebskosten:** Kostenvergleich zwischen Cloud SQL (PostgreSQL) und Firestore

---

## Wissenschaftliche Schwerpunkte & Konzepte

- Serverless Compute (Google Cloud Run, Cloud Run Functions)
- NoSQL-Konzepte (In-Memory Bloom Filter als Cache, Dokumentenmodell vs. relationales Modell)
- CAP-Theorem & Konsistenzmodelle (Cloud SQL vs. Firestore)
- Skalierbarkeit und Ausfallssicherheit (Connection-Limits bei Cloud SQL vs. automatische Skalierung bei Firestore)
- Automated Infrastructure Provisioning (Infrastructure as Code mit Terraform)
- Cloud-Kostenmodelle

---

## Tech Stack

- **Backend:** Java (Quarkus)
- **Cloud Compute:** Google Cloud Run, Cloud Run Functions
- **Datenbanken & Cache:** Google Cloud SQL (PostgreSQL), Google Cloud Firestore, In-Memory Bloom Filter
- **Infrastructure as Code (IaC):** Terraform
- **Containerisierung:** Docker
- **Testing & Lasttests:** JMeter, k6, HTTP-Mock-Endpoint
