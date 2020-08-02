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
** providing password for ssh using SSHPASS ** \
If you need to use 10 remote server commands each time need to give a password. To automate using shell script SSHPASS can be used \
$ sshpass -p "password" ssh -o StrictHostKeyChecking=No username@ipaddress "date;uptime;pwd" \
store password in a file eg: pass, $ sshpass -f pass ssh -t -o ... \
export SSHPASS="password" save it, sshpass -e ssh -t -o ..., yum install sshpass - to install \
IF sshpass could not install, first install epel according to the OS and then install sshpass \
**EXECUTE MULTIPLE COMMANDS ON MULTIPLE SERVERS** \
for loop in another for loop, one for for ip address, another for loop for logic for commands \
can be done without sshpass by using ssh-copy-id and copy the authorized_keys first \
store all the ip_address in a file like 10 ip address, for each_ip in $(cat filename) do.. done \
**EXECUTE DIFFERENT COMMANDS ON DIFFERENT SERVERS WITH DIFF USERS AND DIFF PASSWORDS** \
eg: 10.9.8.0 username password command ==> save n number of this in a file \
while read server uname pass cmd .. do.. sshpass -p $pass ssh -n -o StrictHostKeyChecking=No $uname@$server "$cmd"... done < filename.txt(where the details are stored) "-n" --> to execute all the records in the file, do not expect STDIN \
**WHILE LOOP** \
while true ... do .. done ==> will be done infinite times, while :.. do.. done, while cmd.. do.. done \
eg: while date &> /dev/null.. do.. done or while test eg: while [[ 4 -gt 1 ]].. do.. done , while read variable.. do.. done \
Read command output : command | while read .. do. .done, Eg: cat filename.txt | while read line.. do.. echo "$line"... done \
FOR will take as each field WHILE LOOP will take as a single line, eg: ls -lrt to print each line while loop can be used \
**IFS** Internal Field Separator : \
By default WHILE LOOP will take space, if you are providing CSV, field separator must be specified \
while "IFS"="," read line.. do.. echo .. done < filename.txt \ 
If you dont need header of csv file filter using the command ==> cat file1.txt | awk ' NR!=1 {print}' ==> this will print everything except first line 
**FUNCTIONS - block of code, it can be reused** \
function_name(){...}, eg: code () { read -p " Enter num1 : " num1 ; read -p " Enter num2 : " num2 }, if then.. code (calling the function) .. fi \
2 ways to define : function func_name { commands/ statements }, function_name() { cmds/ stmts } \
scope of global variable and local variables ==> x=5 func_name() { local x=10 } echo "$x"(it will print 5) ==> local can be used only inside the function \
global x=10 ==> can be used outside of a function, x=10 ==> can be used outside of a function \
Return a variable value ==> func() {local x=10; echo "$x" } func ; y=$(func) ; echo "$y" \
return will give exit status as output of the function ; return must have numeric value, echo is better way to use \ 
**passing parameters to a function : ** \
addition() { m=$1, n=$2 c=$((m+n)) echo "$c" } x=10, y=5 addition $x $y \ 
**PRINTF COMMAND** \
Same as echo with some advantages - printf does not give new line at the end, eg: printf "Enter a number 1:" num1 \
To decorate the output -------test---- ==> To get on a full screen find the number of columns and rows with \
### **$ tput cols ; tput lines** eg: 80, 25 \
printf "%113s" " " | tr " " "-" ----------- for the entire screen \
useful for AWK commands ==> syntax : printf "format w/ modifiers \n" "arguments "\
%s - string, %d- integer, %f- float, eg: printf "%s %d %f\n" "$name" "$x" "$y" ==> printf with formats \
formats with modifiers ==> "%09d" ==> will leave 9 spaces and replace with 0s ==> 000000008 \
"%0.3f\n" ==> 9.876, 
 


