# Dynatrace, AAP and EDA

<p align="center">

    <a target="_blank" href="https://www.dynatrace.com/"><img style="vertical-align: middle" src="../assets/images/dynatrace-logo-simple.png" width="90" alt="Dynatrace Logo"></a>
    <a target="_blank" href="https://www.redhat.com/en/technologies/management/ansible/event-driven-ansible"><img style="vertical-align: middle" src="../assets/images/ansible-eda-logo.png" width="100" alt="Gitlab logo"></a>
    <a target="_blank" href="https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/latest"><img style="vertical-align: middle" src="../assets/images/aap-logo.png" width="100" alt="Red Hat logo"></a>

</p>

## Übersicht

In diesem Use-Case soll mit Event-Driven Ansible auf Events (Problems) in Dynatrace reagiert werden, bei Fehler soll eine Self-Heal Automation durchlaufen und den Fehler beheben.  
Folgende Tools sollen hier bei zum Einsatz kommen:

* SCM nach Wahl (für das Rulebook, Decision Environment Definition & Playbooks)
* Ansible Automation Platform
* Dynatrace
* Event-Driven Ansible
* Ansible Builder
* Decision Environment (default oder custom)

!!! success "Ziel"
    **Probleme in der Easytrade Applikation (z.B. hohe CPU-Last) werden durch Event-Driven Ansible erkannt, ein AAP Job Template behebt das Problem.**

## Vorgehen

Event-Driven Automation Rulebook erstellen und auf ein beliebiges Event hören z.B. Prozess oder Änderung des Dynatrace Events. Durch das getriggerte Event wird ein Playbook (lokal, während der Entwicklung) oder ein Job/Workflow-Template in der AAP ausgeführt werden. Alles soll nach den Tests über die AAP funktionieren.

* [x] **Rulebook erstellen, welches auf Probleme reagiert**
* [x] **Decision Environment erstellen welches das Dynatrace EDA-Plugin enthält**
* [x] **Playbook(s) erstellen, welches den Fehler behebt (Zurücksetzen des Problem-Triggers per API Call)**
* [x] **Job/Workflow-Template in der AAP erstellen, welches zuvor erstelltes Playbook ausführt**
* [X] ***Problem* generieren (z.B. hohe CPU-Last), im Easytrade UI über :material-wrench-outline:**
![Dynatrace Problems](assets/images/dynatrace-easytrade-problems-feature.png){ width="400", loading=lazy }
![Dynatrace Problems](assets/images/dynatrace-problems.png){ width="600", loading=lazy }

## Hilfreiche Links

Einige hilfreiche Tipps zur Umsetzung des Use-Cases gibt es hier, ansonsten hilft natürlich auch die Suchmaschine eurer Wahl.

### Event-Driven Ansible

* [Ansible-Rulebook Dokumentation](https://docs.ansible.com/projects/rulebook/en/latest/){ target="_blank" }
* [Decision Environemts (Red Hat Dokumentation)](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/get_started-con_gs_execution_env){ target="_blank" }
* [AAP 2.7 Supported Decision Environment](https://catalog.redhat.com/en/software/containers/ansible-automation-platform-27/de-supported-rhel9/69fb1e40334895d2d9c40cf2){ target="_blank" }
* [EDA in Dynatrace Dokumentation](https://docs.dynatrace.com/docs/analyze-explore-automate/workflows/default-workflow-actions/actions/red-hat/redhat-even-driven-ansible){ target="_blank" }

### Dynatrace

* [Dynatrace API Overview](https://docs.dynatrace.com/docs/dynatrace-api){ target="_blank" }
* [Dynatrace Problem API](https://docs.dynatrace.com/docs/dynatrace-api/environment-api/problems-v2){ target="_blank" }
* [Dynatrace EDA Collection Source](https://github.com/Dynatrace/Dynatrace-EventDrivenAnsible){ target="_blank" }
