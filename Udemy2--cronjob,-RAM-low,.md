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



 