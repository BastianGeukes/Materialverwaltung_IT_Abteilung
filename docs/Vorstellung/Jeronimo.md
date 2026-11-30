# Projektvorstellung – Jeronimo

**Schwerpunkt** – Konsolenführung, Fachregeln und Transaktionen

## 1. Materialverwaltung im IT-Lager

- **Bestand** – 5 Mäuse einlagern, 3 an Anna ausgeben → **2 Mäuse im Lager**.
- **Historie** – Wer hat den Eingang erfasst? Wer hat die Ausgabe erhalten?

### Weg einer Materialausgabe

- **Konsole** erfasst Artikel-ID, Empfänger-ID und Menge.
- **Service** prüft den Bestand und steuert die Transaktion.
- **JDBC-DAOs** speichern Bestand und Bewegung in PostgreSQL. [Architekturbild](../architekturbeschreibung.md)

### Projekt und Start

- **Technik** – Java 25 · Maven · PostgreSQL 17 · Integrationstests mit JUnit 5 und Testcontainers. [pom.xml](../../pom.xml)
- **`main`** – Zugangsdaten lesen → Flyway-Migrationen anwenden → DAOs, Services und Menüs verbinden → Konsole starten. [Main.java](../../src/main/java/materialverwaltung/Main.java)

## 2. Mein Beitrag – Material ausgeben

### Vom Menü zur Buchung

- **Eingabe** – Artikel-ID, Empfänger-ID, Menge. `MaterialUI.ausgeben` akzeptiert positive ganze Zahlen. [MaterialUI.java](../../src/main/java/materialverwaltung/ui/MaterialUI.java)
- **Bestandsprüfung** – `sperreArtikel` sperrt die Artikelzeile bis zum Transaktionsende. Gleichzeitige Ausgaben werden so nacheinander geprüft. [MaterialService.java](../../src/main/java/materialverwaltung/service/MaterialService.java)
- **Buchung** – `speichereBuchung` speichert Bestandsänderung und Bewegung auf derselben Verbindung.
- **Rückmeldung** – Neuer Bestand bei Erfolg, Ablehnungsgrund bei zu geringer Menge.

### Was passiert bei einem Fehler?

- `setAutoCommit(false)` fasst beide Schreibschritte in einer Transaktion zusammen. [Datenbankzugriff.java](../../src/main/java/materialverwaltung/service/Datenbankzugriff.java)
- `commit()` bestätigt Bestandsänderung und Lagerbewegung gemeinsam.
- `rollback()` nimmt auch die Bestandsänderung zurück, wenn der Bewegungseintrag scheitert.

### Zwei gleichzeitige Ausgaben

- **Ausgangslage** – 5 Stück auf Lager · zwei Anfragen über je 4 Stück.
- **Testerwartung** – Genau eine Ausgabe gelingt → **1 Stück übrig**, eine zusätzliche Bewegung. [BuchungskonsistenzIT.java](../../src/test/java/materialverwaltung/integration/BuchungskonsistenzIT.java)

### Rückfrage zur Historie

- `MaterialService.historie` ergänzt Artikel- und Mitarbeiternamen. [MaterialService.java](../../src/main/java/materialverwaltung/service/MaterialService.java)
- `HistorieUI.zeigeEintrag` zeigt beim Eingang den **Erfasser**, beim Ausgang den **Empfänger**. [HistorieUI.java](../../src/main/java/materialverwaltung/ui/HistorieUI.java)

## 3. Beiträge von Bela und Bastian

- **Bela · Datenbank** – Fremdschlüssel zu Artikel und Mitarbeiter. `ConnectionFactory` öffnet die Verbindung zur Datenbank. [V1-Migration](../../src/main/resources/db/migration/V1__schema_anlegen.sql)
- **Bastian · Datenzugriff** – `findeNachIdMitSperre` setzt die Zeilensperre (`FOR UPDATE`) und liefert den aktuellen Bestand im `ArtikelBO`. [JdbcArtikelDAO.java](../../src/main/java/materialverwaltung/dao/jdbc/JdbcArtikelDAO.java)

## 4. Live-Demo in IntelliJ

| Aktion | Ergebnis in der Konsole |
|---|---|
| Anna, Maus und Kabel anlegen | Anna in der IT · beide Artikel mit Bestand **0** |
| 5 Mäuse einlagern | `abc` → erneute Mengenabfrage · `5` → Bestand **5** |
| 3 Mäuse an Anna ausgeben | Anna als Empfängerin · Bestand **2** |
| 4 weitere Mäuse anfordern | **Abgelehnt** · 4 angefordert, nur 2 verfügbar |
| Historie öffnen | Neuester Eintrag zuerst · **−3** an Anna, davor **+5** von Anna erfasst |
| Maus und Kabel löschen | Maus durch Buchungen geschützt · ungebuchtes Kabel gelöscht |
| Artikelliste öffnen | Maus mit Bestand **2** |

<details>
<summary>Vorführung in IntelliJ – Start und Konsoleneingaben</summary>

- **Start** – Lokales PostgreSQL 17 starten. In IntelliJ `DATABASE_URL`, `DATABASE_USERNAME` und `DATABASE_PASSWORD` für die Demo-Datenbank setzen. `Main` starten und die Run-Konsole öffnen. [Startanleitung](../../README.md) · [Main.java](../../src/main/java/materialverwaltung/Main.java)
- **Bedienung** – Jede Zeile im Hauptmenü beginnen. Jede Eingabe mit Enter bestätigen. `0` führt aus dem Untermenü zurück.
- **IDs ersetzen** – `M` = Anna, `A` = Maus, `K` = Kabel. Die angezeigten Zahlen eingeben.
- **Bei Wiederholung** – Für beide Artikel eine freie Endung wählen, z. B. `-02`.

| Aktion | Eingabefolge |
|---|---|
| Anna anlegen | `1 → 1 → Anna → 1 → 0` |
| Maus und Kabel anlegen | `2 → 1 → Demo-Maus-01 → 1 → Demo-Kabel-01 → 0` |
| Einlagern mit Tippfehler | `3 → 1 → A → M → abc → 5 → 0` |
| 3 ausgeben | `3 → 2 → A → M → 3 → 0` |
| 4 anfordern | `3 → 2 → A → M → 4 → 0` |
| Historie öffnen | `4` |
| Löschung beider Artikel versuchen | `2 → 6 → A → j → 6 → K → j → 0` |
| Artikelliste öffnen und beenden | `2 → 2 → 0 → 0` |

**Code in IntelliJ**

- Java-Code unter `src/main/java/materialverwaltung`, SQL unter `src/main/resources/db/migration`, Tests unter `src/test/java`.
- Dateilink in der Vorschau öffnen → Methode mit `Strg+F` suchen → zurück zum Leitfaden.
- Paralleltest in `zweiGleichzeitigeAusgabenEntnehmenZusammenNichtMehrAlsDenBestand`.

</details>

**Ergebnis** – 5 eingelagert, 3 ausgegeben, **2 übrig**. Zwei erfolgreiche Buchungen → zwei Historieneinträge.
