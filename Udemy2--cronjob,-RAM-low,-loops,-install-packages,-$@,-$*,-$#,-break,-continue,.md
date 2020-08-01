scheduling with "at" or "crontab" : at - to schedule for only one day, crontab- for everyday \
have a shell script ready to run the backup \
$ at <time for backup> eg: at 11:50, >at bash scriptname.sh >at press ctrl+d (it will save the job and run thefile) \
or $ echo "bash scriptname.sh" | at 3:00 AM - check the status using the cmd "atq", atrm <jobnumber> - to remove a job \
**CRONTAB** - Syntax - minute hour day month weekday command/script \
crontab ==> -e (to create a job), -l (to list the job), -r (to remove the job) \
eg: crontab -e (itwill open a window ) ==> 58 2 10 2 5 /root/filename.sh (give the location of the file) \
if you need every month (58 2 10 * 5 ...) month fields "*", * * * * * - every min hour day etc \
9AM and 9PM - 0 9 * * * scriptname , 0 21 * * * scriptname, 0 9,21 * * * - both 9am and 9pm \
Every 2 hours - 0 */2 * * * - every 2 hours,  0 0 1 1 * - yearly once or @yearly,@monthly, @daily, @reboot, @hourly \
 0 2 10 1 0,6 - for weekends sat or sun \
free -mt (memory size with total) \
mail -s "SUBJECT $(date)" <TO EMAIL ADDRESS> - To send an email alert with subject, /bin/mail - to work mail command, 0/30 * * * * \
[[ -x httpd.conf ]] ==> To check if the file has execution permission \
for each in $(ls).. do.. if [[ -x $each ]] .. done (this will check the execution permission of all the files in the ls list  \
c lang type for loop : eg: for((a=1;a<=10;a++)), for(( ; ; )) ==> Infinity for loop \
**Install packages using loops :** if [[ $(id -u) -ne 0 ]] ==> Means it is not a root user \
if which vim &> /dev/null ==> if vim is installed it will be true, if not install vim \
for each_pkg in vim httpd nginx .. do .. if conditions .. done, for each_pkg in $@ ==> can pass multiple as command line arguments \
$# --> To check the number of arguments passed through CLI eg: ./package.sh vim jenkins https \
Difference between $@ and $* --> for each in "$@" , "$*" ==> ./scripts.sh 1 2 "3 4" 5 \
"$*" ==> 1 2 3 4 5 (this will take the cli arguments as a single value), "$@" - 1,2, 3 4, 5 (this will take each value separately) \
break - It terminates the only the loop, exit - to come out of the script completely, continue- is to not execute one iteration and skip to the next one \




 