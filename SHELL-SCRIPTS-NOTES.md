$NAME - To refer the variable \
READ, READONLY, UNSET \
READ - To read a variable input entered by the user \
echo $$, $0, $n, $# - special character arguments \
#!/bin/sh \
for TOKEN in $@ \ 
**do**  \
    echo $TOKEN \
done** \
./test.sh Tom 10 years old \

array_name[index]=value, NAME[0]="Tom" \
TEST=`expr 19 + 3` - expr (+,-,*,/) \
A=10 \
B=40 \
if [ $A == $B ] \
then \
    echo "They are equal" \
elif [ $A != $B ] \
then \
    echo "They are not equal" \
fi \
### **REGULAR EXPRESSIONS** \
** SED(Stream Editor), ED, AWK, GREP ** \
sed - used for insert, delete or replace any string in a file \
Eg: $ sed 's/hello/good/g' file1.txt - This will replace all the hello with good. 'g' is global. \
If g not specified it will replace only the first occurrence of a sentence \

**LINUX COMMANDS**
cat, mv, cp, mkdir, rm, rm -rf, more (to go through the file), tail (to go to the end of file), grep (to search) \
'|' to use the output of one file as input of another, find, head, whereis, which, df -k (disk space) \
MOUNTING THE FILE SYSTEM : \
**mount -t file_system_type device_to_mount directory_to_mount_to** \
User administrative files : \
/etc/passwd, /etc/shadow, /etc/group, /etc/gshadow \
groupadd, groupmod, groupdel (to create, modify and delete groups in /etc/groups) \
useradd, usermod, userdel (to create, modify and delete user) \
/etc/syslog, /etc/syslogd.conf (all the system logging information can be found here) \
Vi editor - to come out of the screen SHIFT+ZZ, :wq! - To save and quit, !q (to exit without saving) \
