# KursManager – iOS-App für Kursanbieter

> **Die smarte Kursverwaltung für Trainer, Kursleiter und Kursanbieter im DACH-Raum.**  
> Verfügbar im Apple App Store · Unterstützt Deutsch, Englisch, Französisch und Spanisch

---

## Was ist KursManager?

KursManager ist eine native iOS-App (iPhone & iPad), die Kursanbieter dabei unterstützt, ihre Kurse, Termine und Teilnehmer professionell zu verwalten – ohne Cloud-Zwang, ohne Abonnement, ohne Aufwand.

Die App entstand aus der gleichnamigen Web-App [kurs-manager.com](https://kurs-manager.com) und wurde konsequent für die mobile Nutzung auf Apple-Geräten neu entwickelt.

---

## Für wen ist KursManager?

- Yoga- und Fitness-Trainer
- Musik- und Tanzlehrer
- Sprachkursanbieter
- Sportvereine und Vereinstrainer
- Nachhilfelehrer und Privatdozenten
- Alle, die regelmäßig Kurse mit festen Teilnehmern anbieten

---

## Funktionsübersicht

### 📚 Kursverwaltung
- Kurse anlegen mit Titel, Kategorie, Ort, Kursleiter, Preis und Kapazität
- Zwei Hauptmodi:
  - **Kurs mit Teilnehmerverwaltung** – vollständiges Anwesenheits- und Stempelkarten-Management
  - **Kursplan-Modus** – für reine Stundenplan-Darstellungen ohne Teilnehmerlisten
    - Wochenplan (wiederkehrender Stundenplan)
    - Mehrwochenplan (unterschiedliche Einheiten pro Woche)
    - Einfacher Plan (freie Terminliste)
- Kursstatus: Aktiv · Pausiert · Abgeschlossen
- Farbkodierung und Kategorien für schnellen Überblick

### 👥 Teilnehmerverwaltung
- Import direkt aus dem iOS-Adressbuch (Contacts-Framework)
- Manuelles Anlegen von Teilnehmern
- Erfasste Felder: Name, E-Mail, Telefon, Geburtsdatum (optional), Notfallkontakt (optional), Profilfoto (optional), individuelle Notizen und benutzerdefinierte Felder
- Automatische Verknüpfung kursübergreifend (gleiche E-Mail / Telefonnummer)
- Probe-Teilnehmer für Schnupperstunden
- Pause-Funktion mit vollständiger Wiederherstellung von Stempelkarten-Verlauf

### ✅ Anwesenheitserfassung
- Vier Status pro Teilnehmer und Termin: Anwesend · Verspätet · Entschuldigt · Abwesend
- Sofortige Speicherung ohne Speichern-Taste
- Rückwirkende Erfassung konfigurierbar (Standard: 7 Tage)
- Badge-System: offene Anwesenheiten sichtbar an Kurskachel, Terminliste und App-Icon

### 🎫 Stempelkarten (Stempelhefte)
- Vollautomatisches Stempeln bei Anwesenheitserfassung
- Konfigurierbare Typen: Anzahl Stempel, Gültigkeitsdauer, Stempelregel bei Abwesenheit
- Gutschrift bei rechtzeitiger Entschuldigung (konfigurierbare Frist)
- Hinweis beim letzten Stempel
- Kursübergreifende Stempelkarten-Historie pro Teilnehmer

### 📊 Statistiken & Kalender
- Kursübergreifende Auswertung: Umsatz, Auslastungsquoten, Teilnehmertrends
- Separate Aufschlüsselung von Stempelkarten-Käufen vs. Einzeleinheiten
- Kalenderansicht: Liste und Wochenansicht mit Soll/Ist-Anwesenheit
- Teilnehmer-Statistik: individuelle Anwesenheitsquoten (Anwesend / Verspätet / Entschuldigt / Abwesend)
- **Free:** letzte 30 Tage · **Premium:** vollständige Kurshistorie

### 📄 PDF-Export
- Drei Exportformate: Listenansicht · Wochenansicht · Monatsübersicht
- Angepasste Layouts für Plan-Kurse
- **Free:** App-Signatur in der Fußzeile · **Premium:** ohne Branding

### 🔔 Push-Benachrichtigungen
- **Kurserinnerung** (Free & Premium): X Stunden vor jedem Termin, inkl. Stempel-Hinweis
- **Offene Anwesenheiten** (Premium): tägliche Erinnerung bei ausstehenden Meldungen
- **Auslastungswarnung** (Premium): Warnung bei Unterschreitung eines konfigurierbaren Schwellenwerts

### 💬 Teilnehmer kontaktieren
- Sammel-Nachrichten an alle Kursteilnehmer per SMS/iMessage, E-Mail oder WhatsApp
- Direktkontakt aus dem Teilnehmerprofil (Telefon, E-Mail, WhatsApp)

### ☁️ Datensicherung
- Lokale Speicherung standardmäßig (JSON, iOS Data Protection verschlüsselt)
- **iCloud-Synchronisation (Premium):** end-to-end-verschlüsselt, automatisch zwischen Apple-Geräten
- Export / Import als JSON (Backup, Gerätewechsel)

### 🔐 Sicherheit
- Optionale App-Sperre via Face ID / Touch ID (LocalAuthentication-Framework)
- Biometrische Daten verbleiben ausschließlich im sicheren Enclave des Geräts

---

## Free vs. Premium

| Funktion | Free | Premium |
|---|---|---|
| Aktive Kurse | max. 3 | unbegrenzt |
| Teilnehmer pro Kurs | max. 15 | unbegrenzt |
| Stempelkartentypen | max. 1 | unbegrenzt |
| iCloud-Synchronisation | ❌ | ✅ |
| Statistik-Zeitraum | 30 Tage | vollständig |
| Push: Offene Anwesenheiten | ❌ | ✅ |
| Push: Auslastungswarnung | ❌ | ✅ |
| PDF ohne App-Signatur | ❌ | ✅ |
| Werbung | ✅ (AdMob) | ❌ |
| Preis | kostenlos | einmalig (kein Abo) |

---

## Technischer Überblick

| Eigenschaft | Wert |
|---|---|
| Plattform | iOS / iPadOS |
| Sprachen | SwiftUI (Swift 5) |
| Unterstützte Sprachen | Deutsch, Englisch, Französisch, Spanisch |
| Datenhaltung | Lokal (JSON) + optional iCloud Documents |
| Drittanbieter | Google AdMob (Free), Apple iCloud (Premium), Apple StoreKit (IAP) |
| iOS-Berechtigungen | Kontakte (optional), Mitteilungen (optional), Face ID / Touch ID (optional) |
| Mindest-iOS | iOS 16 |

---

## Datenschutz auf einen Blick

- **Teilnehmerdaten** bleiben ausschließlich auf dem Gerät des Kursanbieters
- Der App-Entwickler hat **keinen Zugriff** auf Kursteilnehmer-Daten
- **iCloud-Sync** (Premium): end-to-end-verschlüsselt, nur über den eigenen Apple-Account
- **Werbung** (Free): Google AdMob verarbeitet anonymisierte Gerätekennungen
- Vollständige Datenschutzerklärung: [Datenschutzerklärung](https://github.com/jaschmi-gm/KursManager/wiki/Datenschutzerkl%C3%A4rung)

---

## Kontakt & Support

- E-Mail: support@kurs-manager.com
- Web: [kurs-manager.com](https://kurs-manager.com)

---

*KursManager – Entwickelt im DACH-Raum, für den DACH-Raum.*
