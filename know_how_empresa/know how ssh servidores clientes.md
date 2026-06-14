# Mio 
ssh root@195.114.210.89 
KJr7nJOr



# update ssh cualquier version en ubuntu
https://www.openssh.com/portable.html#http Desde aquí entramos en cualquier mirrow y copiamos la direccion de openssh 



ssh -V
Then, if you need an upgrade;

sudo apt update
sudo apt install build-essential zlib1g-dev libssl-dev
sudo mkdir /var/lib/sshd
sudo chmod -R 700 /var/lib/sshd/
sudo chown -R root:sys /var/lib/sshd/
wget -c https://cdn.openbsd.org/pub/OpenBSD/OpenSSH/portable/openssh-8.8p1.tar.gz
You can find all versions here.

Then,

tar -xzf openssh-8.8p1.tar.gz
cd openssh-8.8p1/
sudo apt install libpam0g-dev libselinux1-dev libkrb5-dev
./configure --with-kerberos5 --with-md5-passwords --with-pam --with-selinux --with-privsep-path=/var/lib/sshd/ --sysconfdir=/etc/ssh
make
sudo make install
Check your upgraded version;

ssh -V

OpenSSH_8.8p1, OpenSSL 1.1.1f  31 Mar 2020
If it still shows the old version then copy the new version as below.

sudo cd /usr/sbin
sudo mv sshd sshd.bak                 # Back up existing
sudo cp /usr/local/sbin/sshd sshd