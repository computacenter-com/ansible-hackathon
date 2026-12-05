# Dynatrace, AAP and EDA

<p align="center">

    <a target="_blank" href="https://www.dynatrace.com/"><img style="vertical-align: middle" src="../assets/images/dynatrace-logo-simple.png" width="90" alt="Dynatrace Logo"></a>
    <a target="_blank" href="https://www.redhat.com/en/technologies/management/ansible/event-driven-ansible"><img style="vertical-align: middle" src="../assets/images/ansible-eda-logo.png" width="100" alt="Gitlab logo"></a>
    <a target="_blank" href="https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/latest"><img style="vertical-align: middle" src="../assets/images/aap-logo.png" width="100" alt="Red Hat logo"></a>

</p>

## Übersicht

In diesem Use-Case soll mit Event-Driven Ansible auf Events in Dynatrace reagiert werden, bei Fehler soll eine Self-Heal Automation durchlaufen und den Fehler beheben.  
Folgende Tools sollen hier bei zum Einsatz kommen:

* SCM nach Wahl
* Ansible Automation Platform
* Dynatrace
* Event-Driven Ansible
* Ansible Navigator
* Ansible Builder v3
* Decision Environment (default oder custom)

!!! success "Ziel"
    Die Playbooks befinden sich in einem SCM, der Usecase ist vollautomatisiert (auch alle Konfigurationen in der AAP).

## Vorgehen

* [x] **Step 1**
* [x] **Step 2**
* [x] **Step 3**

Event-Driven Automation Rulebook erstellen und auf ein beliebiges Event hören z.B. Prozess oder Änderung des Dynatrace Events. Durch das getriggerte Event wird ein Playbook (lokal, während der Entwicklung) oder ein Job/Workflow-Template in der AAP ausgeführt werden. Alles soll nach den Tests über die AAP funktionieren.

## Hilfreiche Links

Einige hilfreiche Tipps zur Umsetzung des Use-Cases gibt es hier.

### Event-Driven Ansible

* [Ansible-Rulebook Dokumentation](https://docs.ansible.com/projects/rulebook/en/latest/){ target="_blank" }
* [Decision Environemts (Red Hat Dokumentation)](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/get_started-con_gs_execution_env){ target="_blank" }
* [EDA in Dynatrace Dokumentation](https://docs.dynatrace.com/docs/analyze-explore-automate/workflows/default-workflow-actions/actions/red-hat/redhat-even-driven-ansible){ target="_blank" }
