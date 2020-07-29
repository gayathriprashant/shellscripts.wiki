$ which $SHELL - to find which shell is assigned to the server \
$ cat /etc/shells - to see all the shells in the system \
BASH - is the advanced shell - extra features \
**TASKS**
1. Install and configure httpd on ubuntu or linux \
 Write manual commands, add logic to the commands and run \
2. Install jenkins on tomcat server on RHEL / ubuntu \
3. Find all servers FQDN and uptime and export it to a csv file \
4. Install and configure ansible setup on AWS cloud \
**User defined shell scripting of system commands** \
Write shell script, add the path of the script to the systems pre-defined path \
$ free -m | awk 'NR==2{print $4,"MB(MegaBytes)"}' ==> To get free RAM size in MB \
$ export PATH=${PATH}:usr/ec2-user/folder/bin  To add a new path to the PATH directory \
This will work only at the present terminal and will not work when we reconnect to the server \
In order to add it permanently, \
**vi .bash_profile**(In this file add the path) \
**source .bash_profile**(to run it and take effect) \
echo "$(ls)" ==> will list the files or dir, echo '$(ls)' - will display $(ls), echo $(ls) - will display files or dir in a singleline \
echo -e "apple \nbanana \n home" - To display in different lines \
echo -n "This is my base this is what i want" - the next line will come immediately \
$ env - to get the system defined variables like $USER, $PATH, $SHELL etc \
**FOR LOOPS** \
for a in $(seq 1 10) \
do \
  echo "Print my message 10 times" \
done \
Loops - FOR, WHILE, UNTIL, SELECT \
Sequence of numbers - SEQ, BRACE - eg: seq startnum step endnumber - seq 1 2 10 - Ans - 1,3,5,7,9 \
BRACE expansion - echo {start..end}, echo {start..end..step} \
SELECT loop - For select loop you need to enter the number in the list \
use select .. case.. esac.. always use *) invalid option at last \
Loop control commands - break or Continue \
break - to stop one paticular loop based on a condition, exit - to stop the entire shell script \
continue - is used to skip current iteration of the loop and continue to next iteration \
**FOR LOOP - INFINITY** \
for (( ; ; )) - infinite number of times \
**WHILE LOOP - INFINITY** \
while : \
do... done \
**free_ram=$(free -mt | grep Total: | awk '{print $4}')** \
**Automate Server Inventory** \
Need to find servername, IP address, OS type, uptime, JAVA_version, web_server, web_server_version, tomcat, weblogic - Inventories \
Find the above inventory and generate it into a CSV file - S_NO,server_name,IP_address,UPtime, \
PS1 - Primary prompt screen - **[ec2-user@ip_address ~]** \
PS1 - many formats are there like \t, \T, \@ etct \
To change PS1 permanently export PS1="\u\t.." on .bash_profile or .bashrc file \
printf - same as echo with advanced features like can be on the center with colors and have any designs \ 
syntax - printf <format> <arguments> - eg: printf \
PATH_httpd="/var/www/conf/httpd.conf" - this is saved \
In order to get only the directory **dirname $PATH_httpd**, to get only the filename **basename $PATH_httpd** \
**Eg: $path_info="/tmp/user/apache.xy.tar.tz"** \
echo "{$path_info%tar.tz}" - output: /tmp/user/apache.xy, echo "{$path_info#/tmp/}" - output: user/apache.xy.tar.tz \
echo "{$path_info%%.*}" - output: /tmp/user/apache.xy (it will remove all the dots) \
echo "${path_tmp#*.}" - xy.tar.tz, echo "${path_tmp##*.}" - tz (will remove everything before the last "." \
**AWK command** \
syntax : awk options 'pattern/condition {action}' filename command | awk options 'pattern/condition {action}' \ 
awk 'BEGIN {start_action} pattern/condition {action} END {stop_action}' filename \
eg: awk -f script.awk filename (logic can be written in .awk file) \
BEGIN - it is performed before reading the file, END - It is performed after processing the file \
**EG:** **awk 'BEGIN { print "=========Starting AWK action========" } /root/ { print NR, $2} END { print "=================END of AWK  \ Action==========" }' /etc/passwd**  ==> the same script from BEGIN till end can be created as script.awk file and passed as \
awk -f script.awk /etc/passwd \
BEGIN - can be used to initialize a variable, eg: awk ' BEGIN { a=5 ; print a }' - multiple statements separated by ";" \
#!/bin/awk -f and the remaining command from BEGIN to END in .awk file and run \

 



