[root@ip-172-31-94-129 ansible]# cat user.yml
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
