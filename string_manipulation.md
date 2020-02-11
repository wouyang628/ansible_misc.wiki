strip the routing engine tail charaters re0/re1 in the returned hostname , and compare with expected result
```
---
- name: test when condition and re handle
  hosts:
    - server_kek
  connection: local
  gather_facts: no

  tasks:
  - name: test with re
    command: "echo hostname1_re0"
    register: hostname

  - set_fact:
      stripped: "{{ hostname.stdout_lines | regex_replace('_re.') }}"

  - debug:
      var: stripped

  - debug:
      msg: "{{stripped[0]}}  matched hostname1 "
    when: stripped[0] == "hostname1"
```