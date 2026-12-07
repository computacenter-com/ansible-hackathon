# Zusatzaufgaben

Solltet ihr bereits erfolgreich mit EDA auf Dynatrace Problem-Events reagieren können und diese automatisiert beheben, könnt ihr euch noch an die folgenden Aufgaben machen. Sie ergänzen den Use-Case und werden im produktiven Alltag Anwendung finden.

## Ziel

* [x] **Alle für den Use-Case notwendigen Objekte in der AAP werden automatisiert erstellt.**  

* [x] **Der AAP Project-Sync verifiziert die Signatur des Quell-Repositories, nur signierter Content darf ausgeführt werden.**  

* [x] **Reaktion auf Probleme in Dynatrace definieren und per AAP beheben lassen**  

Im letzten Szenario/der letzten Zusatzaufgabe wird das Problem nicht durch Event-Driven Ansible erkannt und die passende Reaktion ausgeführt. Erstellt einen Performance Altert und triggert damit einen Dynatrace Workflow welcher ein AAP Job Template ausführt. Das Playbook im AAP-Job soll das Deployment (die Easytrade Applikation läuft in einem Kubernetes-Cluster) von 1 auf 3 Replikas erhöhen, wenn der Traffic zu hoch ist und der Service beeinträchtigt wird. Anschließend soll verifiziert werden dass die Reponse Time und die Fehlerrate sich verbessern.

!!! tip
    Erstellt Schutzmaßnahmen gegen wiederholtes Skalieren, z.B. über eine Cooldown-Periode oder einen maximalen Replica-Count.

Die Prozesskette sieht etwa folgendermaßen aus:

``` mermaid
flowchart LR
   id1["Easytrade"] --> id2["Service Failure"] --> id3["Dynatrace Detects Problem"] --> id4["Dynatrace Workflow"] --> id5["Ansible Automation Platform"] --> id6["Restart / Recovery"] --> id7["Dynatrace Validates Recovery"]
```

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
