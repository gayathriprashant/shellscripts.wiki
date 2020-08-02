**Connecting to remote servers :** \
**using password ==> /etc/ssh/sshd_conf ==> password authentication yes** must be there in order to connect to the remote server \
systemctl restart sshd or service sshd restart ==> This will restart ssh in order to implement them \
ssh username@ipaddress ==> password : ? ==> Then it will connect local server to remote server \ 
**PASSWORD LESS AUTHENTICATION** \
$ ssh key-gen ==> This will create a .ssh folder with id.rsa and id_rsa.pub (private and public keys), this must be copied to the remote server \
$ ssh-copy-id username@ipaddress ==> first time will ask for password ==> .ssh folder will be copied ==> ls -a \
.ssh/authorized_keys (it will be stored here ) \ 
same id can be used for another user, eg: $ ssh-copy-id diffusername@ipaddress \
**EXECUTING COMMANDS ON REMOTE SERVER WITHOUT LOGGING REMOTE SERVER** \
$ ssh -o StrictHostKeyChecking=No username@ipaddress ==> Will not ask yes/no to logging ==> not for automation \
**AUTOMATION TO CONNECT TO REMOTE SERVER**
$ ssh -o StrictHostKeyChecking=No username@ipaddress "command(date)" ==> will ask for password and then displays output \
$ server_1=$(ssh -o StrictHostKeyChecking=No username@ipaddress "command(date)") ==> This will give the output of server 1 without logging\
$ ssh -t -o ... (-t is for command which need ctrl+c to stop the command) \
$ ssh -o StrictHostKeyChecking=No username@ipaddress "date;uptime;pwd;free -m" >> file1.txt  ==> run all commands together and store in a file \


