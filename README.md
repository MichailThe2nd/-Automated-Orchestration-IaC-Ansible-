# 🤖-Automated-Orchestration-IaC-Ansible-
Dieses Repository enthält die vollautomatische Steuerung und Konfiguration des zuvor manuell gehärteten Linux-Servers aus -> https://github.com/MichailThe2nd/linux-server-hardening

Ziel dieses Teilprojekts war es, die Brücke zwischen maximaler Systemsicherheit (2FA, Custom Ports, Root-Sperre) und skalierbarer Automatisierung (Infrastructure as Code) zu schlagen.

⚡ Das Problem: Das "MFA- & Sudo-Dilemma"

Durch die Härtung in Phase 1 fordert der Ziel-Server bei administrativen Aktionen (sudo) über PAM standardmäßig ein Passwort sowie einen interaktiven Zwei-Faktor-Authentifizierungscode (MFA/Google Authenticator) an.

Da Ansible-Playbooks jedoch nicht-interaktiv im Hintergrund laufen, führt diese Sicherheitsbarriere unweigerlich zu Timeouts und blockiert die Automatisierung.

🛠️ Die Architektur-Lösung

Um dieses Problem auf Enterprise-Niveau zu lösen, wurde eine sichere und berührungslose Automatisierungs-Brücke etabliert:

1. Dedizierter Sudoers-Tunnel (NOPASSWD)

In der /etc/sudoers-Datei des Servers wurde dem Automatisierungs-User eine präzise Ausnahme zugewiesen. Die Regel wurde ans Ende der Datei gesetzt, um Standardgruppen-Berechtigungen sicher zu überschreiben:

mike ALL=(ALL) NOPASSWD:ALL

Sicherheits-Aspekt: Der Zugriff ist weiterhin absolut geschützt, da der Login ausschließlich über das kryptografisch sichere SSH-Schlüsselpaar des Admins erfolgen kann.

2. Custom Port SSH-Key-Kopplung

Der ED25519-Schlüssel wurde gezielt über den gehärteten Custom-Port des SSH-Sockets übertragen:

ssh-copy-id -p 54321 mike@192.168.56.20

3. SSH-Pipelining via Ansible-Config

Um interaktive TTY-Abfragen des gehärteten SSH-Dienstes zu umgehen, wurde das Pipelining in der ansible.cfg aktiviert. Dies beschleunigt die Ausführung massiv, da Befehle direkt getunnelt werden:

[ssh_connection]
pipelining = True

📋 Das Playbook & Ergebnisse

Das Playbook führt im isolierten Netzwerk eine berührungslose Offline-Validierung durch und erzwingt den gewünschten Sicherheitszustand:

---
- name: Offline System-Check und Konfiguration
  hosts: webservers
  become: true

  tasks:
    - name: Erstelle Testdatei als Proof-of-Concept für Sudo-Rechte                                                                     copy:                                                                                                                             content: "Ansible-Login erfolgreich am {{ ansible_date_time.date }} um {{ ansible_date_time.time }}\n"                          dest: /tmp/ansible_erfolg.txt                                                                                                   mode: '0644'

    - name: Erzwinge aktiven Zustand der UFW-Firewall                                                                                   systemd:                                                                                                                          name: ufw                                                                                                                       state: started                                                                                                                  enabled: yes
---
Execution Result (PLAY RECAP)

Der fehlerfreie Durchlauf beweist die perfekte Funktion der passwortlosen Privilege Escalation trotz restriktiver Server-Härtung:

🧠 Angewandte Core-Prinzipien

  -Infrastructure as Code (IaC): Vollständige Abkehr von manueller "Turnschuh-Administration". Die gesamte Server-Konfiguration    ist als Code versionierbar.

  -Idempotenz: Das Playbook beschädigt oder verändert keine bestehenden Dienste bei mehrfacher Ausführung, sondern gleicht         lediglich den Ist-Zustand mit dem Soll-Zustand ab.

  -Skalierbarkeit: Durch die Definition in der hosts.ini kann dieses Sicherheits-Template ohne Mehraufwand von einem auf           tausende Server gleichzeitig ausgerollt werden.

