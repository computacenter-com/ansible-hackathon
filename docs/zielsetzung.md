# Dynatrace, AAP and EDA

<p align="center">
    <a target="_blank" href="https://www.redhat.com/en"><img style="vertical-align: middle" src="../assets/images/aap-logo.png" width="100" alt="Red Hat logo"></a>
    <a target="_blank" href="https://www.dynatrace.com/"><img style="vertical-align: middle" src="../assets/images/dynatrace-emblem.png" width="200" alt="Dynatrace Logo"></a>
    <a target="_blank" href="https://www.gitlab.com"><img style="vertical-align: middle" src="../assets/images/ansible-eda-logo.png" width="100" alt="Gitlab logo"></a>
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

Event-Driven Automation Rulebook erstellen und auf ein beliebiges Event hören z.B. Prozess oder Änderung des Dynatrace Events. Durch das getriggerte Event wird ein Playbook (lokal) oder ein Job/Workflow-Template in der AAP ausgeführt werden. Alles soll nach den Tests über die AAP 2.6 funktionieren.

## Hilfreiche Links

Einige hilfreiche Tipps findet ihr hier:

* [Ansible-Rulebook Dokumentation](https://docs.ansible.com/projects/rulebook/en/latest/){ target="_blank" }
* Link2
