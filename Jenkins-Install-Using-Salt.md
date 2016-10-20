## Salt/Jenkins Installation

(Ubuntu 14.04 Cloud Ready)
 
Create a cloud VM with a public IP

```sh

sudo add-apt-repository ppa:saltstack/salt

sudo apt-get update

apt-get install -y salt-api salt-cloud salt-master salt-minion salt-ssh salt-syndic 

MASTER_IP= <MASTER IP>
USERNAME= <USERNAME>
PASSWORD= <PASSWORD>
TENANT= <TENANT NAME>

cat <<EOF | tee -a /etc/salt/cloud.providers.d/chameleon.conf
chameleon-config:
  # Set the location of the salt-master
  #
  minion:
    master: $MASTER_IP

  # Configure the OpenStack driver
  #
  identity_url: https://openstack.tacc.chameleoncloud.org:5000/v2.0/tokens
  compute_name: nova
  protocol: ipv4

  compute_region: RegionOne

  # Configure Openstack authentication credentials
  #
  user: $USERNAME
  password: $PASSWORD
  # tenant is the project name
  tenant: $TENANT

  driver: nova
  provider: openstack

  # skip SSL certificate validation (default false)
  insecure: false

  networks:
    - fixed:
      - a89ad160-c3ac-4c42-b9a9-2ba910442fb3
    - floating:
      - ext-net

cat <<EOF | tee -a /etc/salt/cloud.profiles.d/elgg_profile.conf
standard_profile:
  provider: chameleon-config
  size: m1.large
  image: Ubuntu 14.04 Cloud Ready
  ssh_key_file: /var/lib/jenkins/.ssh/id_rsa
  ssh_key_name: jenkins_key
  ssh_interface: private_ips
  ssh_username: ubuntu
EOF

mkdir -p /srv/salt
mkdir -p /srv/pillar

cd /srv/salt
git clone https://github.com/ml6973/jenkins-formula.git
git clone https://github.com/ml6973/elgg-formula.git

SMTP_USERNAME= <SMTP EMAIL ADDR>
SMTP_PASSWORD= <SMTP PASSWORD>
MYSQL_PASSWORD= <PASSWORD>
JENKINS_IP= <IP>
JENKINS_ENDPOINT='http://$JENKINS_IP:8080'
 


cat <<EOF | tee -a /srv/salt/top.sls
base:
  '*jenkins*':
    - jenkins-formula.jenkins
  '*elgg*':
    - elgg-formula.elgg
    - jenkins-formula.jenkins.slave
EOF

cat <<EOF | tee -a /srv/pillar/top.sls
base:
  '*jenkins*':
    - jenkins
  '*elgg*':
    - elgg
    - jenkins
EOF


cat <<EOF | tee -a /srv/pillar/elgg.sls
mysql:
  server:
    root_password: $MYSQL_PASSWORD
smtp:
  server: ssl://smtp.gmail.com
  port: 465
  username: $SMTP_USERNAME
  password: $SMTP_PASSWORD
EOF

cat <<EOF | tee -a /srv/pillar/jenkins.sls
jenkins:
  lookup:
    port: 80
    home: /var/lib/jenkins
    user: jenkins
    group: jenkins
    master_url: JENKINS_ENDPOINT
    slave:
      user: slave
      password: slavepass
EOF

sed -i 's/#master: salt/master: localhost/' /etc/salt/minion

sed -i 's/#user: root/user: jenkins/' /etc/salt/master

cat <<EOF | tee -a /etc/salt/cloud
query.selection:
  - private_ips
EOF

chown -R jenkins: /etc/salt /var/cache/salt /var/log/salt /var/run/salt

service salt-master restart
service salt-minion restart

salt-key -y -A

```

On the Jenkins Master Node

```sh

su jenkins
cd ~/.ssh
ssh-keygen

cat ~/.ssh/id_rsa.pub

```

## Jenkins Configuration

Afterthe Salt/Jenkins Installation, follow Install Wizard from Browser at :

\<Floating IP\>:8080

Jenkins Plugins needed:

- Pipeline
- Node/Label
- Xvnc
- Thin Backup
- Swarm
