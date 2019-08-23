
    1  cd /etc/ansible/hosts
    2  cat /etc/ansible/hosts
    3  cd /etc/
    4  ls -lrt
    5  cat host
    6  cat hosts
    7  cd ansible/
    8  ls -lrt
    9  ssh-keygen
   10  cd /root/.ssh/
   11  ls -lrt
   12  cat id_rsa.pub
   13  ssh 54.205.101.123
   14  ssh root@54.205.101.123
   15  ansible 54.205.101.123 -m ping
   16  vi /etc/ansible/hosts
   17  ansible 54.205.101.123 -m ping
   18  vi /root/.ssh/
   19  cd /root/.ssh/
   20  ls -lrt
   21  cat known_hosts
   22  vi authorized_keys
   23  pwd
   24  cat id_rsa.pub
   25  pwd
   26  vi authorized_keys
   27  cat /etc/ansible/hosts
   28  pwd
   29  ansible syn -m ping
   30  ansible-doc-l
   31  ansible --version
   32  cat /etc/redhat-release
   33  pwd
   34  cat /etc/ansible/hosts
   35  ansible syn -m command -a "/sbin/reboot -t now"
   36  ansible syn -m command -a "/sbin/reboot"
   37  ansible syn -m ping
   38  ansible syn -m command -a "/sbin/reboot"
   39  ansible syn -m ping
   40  ansible syn -m command -a "/sbin/reboot"
   41  vi /etc/ansible/ansible.cfg
   42  ansible --version
   43  bash
   44  pwd
   45  cd /home/centos/
   46  pwd
   47  ls -lrt
   48  mkdir ansible
   49  vi user.yml
   50  ls -lrt
   51  cat user.yml
   52  ls -lrt
   53  ansible-playbook user.yml --syntax-check
   54  ls -lrt
   55  mv user.yml ansible/
   56  ls -lrt
   57  cd ansible/
   58  ls- lrt
   59  ls -lrt
   60  cat user.yml
   61  ansible-playbook user.yml --syntax-check
   62  cat /etc/ansible/hosts
   63  cat user.yml
   64  ansible-playbook user.yml --check
   65  ansible-playbook user.yml --list-hosts
   66  ansible-playbook user.yml
   67  vi user.yml
   68  ansible-playbook user.yml
   69  vi user.yml
   70  ansible-playbook user.yml
   71  cat user.yml
   72  ansible-doc
   73  ansible-doc --help
   74  ansible-doc -h
   75  ansible-doc -M
   76  ansible-doc -l
   77  vi user1.yml
   78  ansible-playbook user1.yml --check
   79  vi user1.yml
   80  ansible-playbook user1.yml --check
   81  vi user1.yml [B
   82  ansible-playbook user1.yml --check
   83  ls -lrt
   84  cat user.yml user1.yml > user2.yml
   85  cat user2.yml
   86  vi user2.yml
   87  ansible-playbook user2.yml --check
   88  vi user2.yml
   89  ansible-playbook user2.yml --check
   90  vi user2.yml
   91  ls -lrt
   92  ansible-doc -l
   93  ansible-doc add_host
   94  ansible-doc file
   95  ansible-doc yum
   96  ansible-doc -l
   97  sudo yum install -y yum-utils device-mapper-persistent-data lvm2
   98  sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
   99  sudo yum install docker-ce docker-ce-cli containerd.io
  100  sudo systemctl start docker
  101  docker --version
  102  ls -lrt
  103  vi user3.yml
  104  ansible-doc get
  105  vi user1.yml
  106  cat user1.retry
  107  rm user1.retry
  108  ls -lrt
  109  cat user.yml
  110  vi install_docker.yml
  111  ansible-playbook install_docker.yml --check
  112  vi install_docker.yml
  113  ansible-playbook install_docker.yml --check
  114  vi install_docker.yml
  115  cat /etc/yum.repos.d/docker-ce.repo
  116  vi install_docker.yml
  117  ansible-playbook install_docker.yml --check
  118  vi install_docker.yml
  119  ansible-playbook install_docker.yml --check
  120  vi install_docker.yml
  121  ansible-playbook install_docker.yml --check
  122  vi install_docker.yml
  123  ansible-playbook install_docker.yml --check
  124  vi install_docker.yml
  125  ansible-playbook install_docker.yml --check
  126  ansible-playbook install_docker.yml
  127  vi install_docker.
  128  vi install_docker.yml
  129  ls -lrt
  130  cd /home/centos/ansible/
  131  ls -lrt
  132  vi start_jenkins.sh
  133  ls -lrt
  134  cat start_jenkins.sh
  135  docker --version
  136  docker ps
  137  pwd
  138  vi install_docker.yml
  139  ls -lrt
  140  cat install_docker.yml
  141  ansible-playbook install_docker.yml
  142  ansible-playbook install_docker.yml --chek
  143  ansible-playbook install_docker.yml --check
  144  ansible 34.207.84.10 -m ping
  145  cd /root/.ssh/
  146  ls -lrt
  147  cat authorized_keys
  148  ansible 34.207.84.10 -m ping
  149  cat /etc/ansible/hosts
  150  vi /etc/ansible/hosts
  151  ansible 34.207.84.10 -m ping
  152  ansible-playbook install_docker.yml --check
  153  cd -
  154  ansible-playbook install_docker.yml --check
  155  ansible-playbook install_docker.yml
  156  ls -lrt
  157  cat install_docker.yml
  158  ansible-playbook install_docker.yml
  159  cat install_docker.yml
  160  ls -lrt
  161  chmod 777 start_jenkins.sh
  162  ansible-playbook install_docker.yml
  163  cat install_docker.yml
  164  ls -lrt
  165  mv start_jenkins.sh start-jenkins.sh
  166  ansible-playbook install_docker.yml
  167  cat install_docker.yml
