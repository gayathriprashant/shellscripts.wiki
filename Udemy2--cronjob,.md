scheduling with "at" or "crontab" : at - to schedule for only one day, crontab- for everyday \
have a shell script ready to run the backup \
$ at <time for backup> eg: at 11:50, >at bash scriptname.sh >at press ctrl+d (it will save the job and run thefile) \
or $ echo "bash scriptname.sh" | at 3:00 AM - check the status using the cmd "atq", atrm <jobnumber> - to remove a job \
**CRONTAB** - Syntax - minute hour day month weekday command/script \
crontab ==> -e (to create a job), -l (to list the job), -r (to remove the job) \
eg: crontab -e (itwill open a window ) ==> 58 2 10 2 5 /root/filename.sh (give the location of the file) \
if you need every month (58 2 10 * 5 ...) month fields "*"