
[root@ip-172-31-94-129 ansible]# vi user2.yml
---

- hosts: syn

  tasks:
    - name: Create User
      user: name=aditya state=present

    - name: Create Second User
      user:
        name: TTL
        state: present
    - name: Installing GIT
      yum: name=git state=present

- name: Creating file and directory
  hosts: syn

  tasks:

    - name: create file
      file: path=/tmp/test mode=0777 state=touch

    - name: create directory
      file: path=/tmp/test mode=0777 state=directory
