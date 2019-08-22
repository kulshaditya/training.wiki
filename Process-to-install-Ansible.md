sudo yum install -y wget
sudo wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum install -y ansible
ansible --version

----Step to generate public key---
sudo su -
ssh-keygen
cd /root/.ssh
# copy id_rsa.pub (ssh.rsa....internal)
#go to node 
cd /root/.ssh
vi authorized_keys #paste (ssh.rsa....internal)
#keyless connection is established now.
