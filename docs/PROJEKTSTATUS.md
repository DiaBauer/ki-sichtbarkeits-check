# Vertriebsübergabe 28.11.2026

- Basis: `fix/p1-p2-sicherheit-bewertung-einwilligung` @ `e6efe233c574229fcf9b250518b1a86d9a6045f2`. Bestehender PR #1 und main bleiben unverändert.
- Agenticweb-CTA verweist vor Domainfreigabe auf das bestehende KI.services-Kontaktformular statt auf die noch nicht freigegebene Studio-Domain mit falschem Anker. Kein personenbezogener URL-Parameter. Später nach Freigabe kann die Studio-Kontaktseite `/kontakt` verwendet werden.
- Code-Commit: `e45474fe8a2f675e2ddd512d1be69f8918eae447`. Keine Änderung der Bewertung, Sicherheit, Datenbank, Einwilligungen, Abrechnung oder Markenfarben.
- Bestehender PR #1 dokumentiert frühere Tests und unabhängigen Review; diese sind nicht als neue eigene Abnahme zu werten. README ist gegenüber diesem PR teilweise veraltet.
- Offen: echter CTA-/Browser-/Smartphone-Test, Resend-Konfiguration und Versandnachweis, Rechtsfreigabe, vollständiger Commit-bezogener Review, keine automatische Freigabe oder DB-Migration.
