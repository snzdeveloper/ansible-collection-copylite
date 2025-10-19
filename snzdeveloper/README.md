# Ansible Collection - snzdeveloper.base

Collection contains custom ansible module - copylite, creates file with specified content
Also it has sample role to test this module

```yml

---
- name: Test copylite
  hosts: localhost
  roles:
    - snzdeveloper.base.copylite
  vars: 
    file: /tmp/ttt.txt
    content: "content"

```
