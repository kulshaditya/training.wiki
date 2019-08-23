[root@ip-172-31-94-129 ansible]# cat install_docker.yml
---

- hosts: syn

  tasks:
    - name: Installing Dependencies
      yum:
        name:
          - yum-utils
          - device-mapper-persistent-data
          - lvm2
        state: present
    - name: Copying repo
      get_url: url=https://download.docker.com/linux/centos/docker-ce.repo dest=/etc/yum.repos.d/docker-ce.repo
    - name: Installing Docker
      yum:
        name:
          - docker-ce
          - docker-ce-cli
          - containerd.io
        state: present
    - name: Starting Docker
      service: name=docker state=started
    - name: Copying jenkins container start up script
      copy:
        src: start-jenkins.sh
        dest: /opt
        mode: 755
    - name: Strating Jenkins Container
      command: /opt/start-jenkins.sh
