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






