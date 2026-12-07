# Zusatzaufgaben

Solltet ihr bereits erfolgreich mit EDA auf Dynatrace Problem-Events reagieren können und diese automatisiert beheben, könnt ihr euch noch an die folgenden Aufgaben machen. Sie ergänzen den Use-Case und werden im produktiven Alltag Anwendung finden.

## Übersicht

## Ziel

* [x] **Alle für den Use-Case notwendigen Objekte in der AAP werden automatisiert erstellt.**  

* [x] **Der AAP Project-Sync verifiziert die Signatur des Quell-Repositories, nur signierter Content darf ausgeführt werden.**  

* [x] **Step 3**  

## Hilfreiche Links

Einige hilfreiche Tipps zur Umsetzung des Use-Cases gibt es hier.

### AAP Automatisierung

Zur Automatisierung der Ansible Automation Platform (Controller, EDA, Automation Hub) sind die folgenden Links hilfreich:

* [infra.aap_configuration auf Galaxy](https://galaxy.ansible.com/ui/repo/published/infra/aap_configuration/){ target=_blank }
* [Github Repository für infra.aap_configuration Collection](https://github.com/redhat-cop/infra.aap_configuration){ target=_blank }
* [Beispiel Template für AAP Configuration as Code](https://github.com/redhat-cop/aap_configuration_template){ target=_blank }

!!! tip
    Verwendet die *Certified Collection* aus dem Red Hat Automation Hub!

### Ansible Content signieren

* [Ansible-Sign Dokumentation](https://docs.ansible.com/projects/sign/en/latest/){ target="_blank" }
* [Project Signing und Verifikation in der AAP](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/latest/develop-assembly_controller_project_signing){ target="_blank" }

### Dynatrace Fehler ermitteln und Ansible ausführen
Schwierigkeitsgrad: Herausfordernd | Zeit: 45–60 Minuten

Astroshop's recommendation service läuft instabil, was zu zeitweiligen Ausfällen führt.

Aufgabe: 

Teil A: Dynatrace

* Den fehlerhaften Dienst identifizieren.
* Die Fehlerquote und die betroffenen Anfragen untersuchen.
* Eine Dynatrace-Warnmeldung für den Dienst erstellen.
* Einen Dynatrace-Workflow konfigurieren, der die Fehlerbehebung auslöst.

Teil B: Ansible

* Erstellen Sie ein Ansible-Playbook, das:
    * den betroffenen Dienst oder die betroffene Bereitstellung neu startet.
    * überprüft, ob der Dienst wieder einwandfrei funktioniert.
    * den Dynatrace-Workflow mit einer Jobvorlage der Ansible Automation Platform verknüpft.

**Gewünschtes Resultat**
Ein funktionierender automatisierter Behebungsprozess.

Prozesskette:

```
Astroshop
   |
   v
Service Failure
   |
   v
Dynatrace Detects Problem
   |
   v
Dynatrace Workflow
   |
   v
Ansible Automation Platform
   |
   v
Restart / Recovery
   |
   v
Dynatrace Validates Recovery
```

**Bonus**: Fügen Sie einen Überprüfungsschritt hinzu, der prüft, ob die Fehlerquote unter den festgelegten Schwellenwert fällt.
