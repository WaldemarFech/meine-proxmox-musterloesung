# Handover / To-do

Stand: 08.12.2026. Die grundlegende Topologie und ausgewählte DNAT-Regeln wurden am 10. November 2026 lesend an der Beispielanlage geprüft; die Drop-Portzuordnung kam am 08.12.2026 dazu. Eine vollständige End-to-End-Anleitung bleibt offen.

- [x] **Drop-Dienst als Teilprojekt dokumentiert (08.12.2026):** Portzuordnung 8080/8081 (CT 100029) und 8082 (CT 100031) am 08.12.2026 im Container gelesen; Abschnitt „Drop (Teilprojekt onetime-drop)" in `docs/06-dienste-im-detail.md` plus Verweis auf das öffentliche Repository [onetime-drop](https://github.com/WaldemarFech/onetime-drop). README-Tabelle, Netzplan, `docs/01` und `docs/03` ergänzt; Review-Nachbesserungen (Datumsgrundlage, Begründung der Route ohne Anmeldung, Bauteilnamen) eingearbeitet.
- [ ] Vorhandene, freigegebene Infrastrukturquellen gezielt auswerten und auf den tatsächlichen Stand prüfen; keine vollständige private Wissensdatenbank veröffentlichen.
- [ ] Verständliche Markdown-Anleitungen für Proxmox, Bridges, Routing, NAT/DNAT, Firewall, Debian-13-LXC, DNS, Traefik und HTTPS ergänzen und mit einer unabhängigen Testinstallation verifizieren.
- [ ] Geeignete Screenshots von Proxmox, LXC-Übersicht, Netzwerk, relevanten Traefik-DNAT-Regeln und gegebenenfalls 2FA erstellen. Öffentliche WAN-IP und sensible Angaben vor Veröffentlichung unkenntlich machen; keine echten Schlüssel, Tokens, Codes oder Personen verwenden. Der Owner erlaubt interne IPs und LXC-IDs als Beispiele.
- [ ] Authelia-Onboarding erst nach dessen eigener Sicherheits- und Installationsfreigabe als einsatzbereit beschreiben; aktueller Entwicklungsstand: https://github.com/WaldemarFech/authelia-onboarding.
- [ ] Vor jedem öffentlichen Commit Text, Bilder, Metadaten und veröffentlichte Git-Historie auf Geheimnisse und unbeabsichtigt private Informationen prüfen.

Es gibt inzwischen zwei reale, datenschutzgeprüfte Aufnahmen (Authelia-Kontoseite und Tiny Page); eine Aufnahme der Proxmox-Oberfläche fehlt, weil sie im Headless-Test HTTP 403 lieferte. Der vollständige Neuaufbau ist noch nicht durchgetestet. Bestehende Infrastruktur nicht ungefragt ändern.
