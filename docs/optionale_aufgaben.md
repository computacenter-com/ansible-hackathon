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
