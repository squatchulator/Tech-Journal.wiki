# Project 3: Application Redundancy

https://www.linuxbabe.com/mariadb/galera-cluster-ubuntu

## Configuring Database Servers
- On u1 u2 and u3, change he network adapters to LAN and boot. Create a new named user, elevate it to sudo group, rename server, delete old user on all 3.
- Edit the netplan configuration located in `/etc/netplan/00-installer-config.yaml`. The addresses for this box will be .201, .202, and .203 respectively. 
```
network:
  ethernets:
    ens160:
      dhcp4: false
      addresses: [10.0.5.201(2,3)/24]
      gateway4: 10.0.5.1
      nameservers:
        addresses: [10.0.5.1]
  version: 2
```
## Installing MariaDB
- Enter the following to import the MariaDB repo key:
```
sudo apt-get -y install apt-transport-https curl
sudo mkdir -p /etc/apt/keyrings
sudo curl -o /etc/apt/keyrings/mariadb-keyring.pgp 'https://mariadb.org/mariadb_release_signing_key.pgp'
```
- Create a new file called `/etc/apt/sources.list.d/mariadb.sources` and add the following:
```
# MariaDB 11.3 repository list - created 2024-02-20 15:14 UTC
# https://mariadb.org/download/
X-Repolib-Name: MariaDB
Types: deb
# deb.mariadb.org is a dynamic mirror if your preferred mirror goes offline. See https://mariadb.org/mirrorbits/ for details.
# URIs: https://deb.mariadb.org/11.3/ubuntu
URIs: https://ftp.osuosl.org/pub/mariadb/repo/11.3/ubuntu
Suites: jammy
Components: main main/debug
Signed-By: /etc/apt/keyrings/mariadb-keyring.pgp
```
- Then, run an `apt-get update` and install `mariadb-server`. This should also install galera4 which is what we will need for database redundancy. Run a `systemctl enable mariadb` as well to enable on boot.
- Edit the file `/etc/mysql/mariadb.conf.d/60-galera.cnf`and add the following:
```
[galera]
# Mandatory settings
wsrep_on                 = ON
wsrep_provider           = /usr/lib/galera/libgalera_smm.so
wsrep_cluster_name       = "MariaDB Galera Cluster"
wsrep_cluster_address    = "gcomm://10.0.5.201,10.0.5.202,10.0.5.203"
binlog_format            = row
default_storage_engine   = InnoDB
innodb_autoinc_lock_mode = 2
innodb_force_primary_key = 1
innodb_doublewrite       = 1

# Allow server to accept connections on all interfaces.
bind-address = 0.0.0.0

# Optional settings
wsrep_slave_threads            = 4
innodb_flush_log_at_trx_commit = 0
wsrep_node_name                = <hostname of this node>
wsrep_node_address             = "<this node's IP>"

# By default, MariaDB error logs are sent to journald, which can be hard to digest sometimes.
# The following line will save error messages to a plain file. 
log_error = /var/log/mysql/error.log
```
- To let firewall traffic locally through, run `sudo ufw allow in from <ip>` 3 times on each server, once for each IP in the cluster. Run `sudo ufw enable` right after. Run the following on all 3 boxes:
```
cd /etc/apparmor.d/disable/
sudo ln -s /etc/apparmor.d/usr.sbin.mysqld
sudo systemctl restart apparmor
```
- Now to start the cluster, we first need to shut off mariadb with systemctl or the following commands will not work. Run this on the primary node (first one, u1):
```
sudo systemctl stop mariadb
sudo galera_new_cluster
mysql -u root -p
show status like 'wsrep_cluster_size';
```
- This should show you that our node is successfully added. To add the other nodes, restart mariadb on the unadded ones and they should just pop up. 
- To secure your cluster, go to u1 and run `sudo mariadb-secure-installation` and configure a root password. You should now be able to log in to mariadb using the same password on all 3 hosts! 