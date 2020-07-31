**STRINGS OPERATIONS : ** \
name="shell", echo "${#name}" - output 5- length of the string \
Concatenate 2 strings - eg: path1="/etc/xyz" path2="file1.txt" con_path=$path1/$path2 (${string1}${string2} will concatenate 2 strings) \
Convert strings to lower or upper case - name="shell" echo "${ name^^ }" - to upper, echo "${ name,,}" - to lower \
dirname, basename on path/strings - eg: dirname /etc/conf/httpd.conf - output : /etc/conf, basename path - output: httpd.conf \
basename /etc/conf/httpd.conf .conf --> in the result .conf will be removed \
String slicing or extracting a portion of a string - Eg: myname="shell" echo "${myname:1}" ==> hell (will start from 1st position) \
syntax : ${variable:(starting_position):(how many characters we need)} ==> "${myname:2:2}" ==> el (string counts like array) \
**INPUT AND OUTPUT COMMANDS** \
Input - read - $ read -p "Enter your name : " my_name - (-p - prompt a message) \
If you dont specify a variable for read - REPLY is the default variable for READ command \
Output command is ECHO \
Input through CLI - $1, $2, $3 - ./file1.txt tom jane apple - $1-tom, $2-jane, $3-apple - more than 10 ${10},${21}\
"$#" - number of command line arguments given \
"$@" or "$*" - All the command line arguments passed \ 
**ARITHMETIC OPERATIONS** - let, declare, expr - old ones \
NEW ONES - Paranthesis , Bash calculator (BC) - Eg: ((sum=3+5)), ((div=50/10)) - but float result not possible with (()) \
((x++)), ((y--)), ((x=y+10)), NOTE: inside (()) no need to add $ symbol for variable \
for float ((sum=4.5+5.6)) - will not work, Bash calculator must be installed "sudo yum install bc" \
bc<<<"4.5+5.6", bc<<<"scale=2; div=$y/$x" - scale is 2 means 2 digits after the decimal NOTE: need to use $ for bc \
case... esac  [0-9]) .... ;;, [a-z].. ;;, [A-Z]).. ;;, *) exit ;; \
comparison operators : integers, letters - -eq, -lt, -gt, -le, -ge ==> will return 0 or 1 \
for string comparison : my_name=" ", [[ -z my_name ]] - will test whether the variable is empty \
[[string == string]], [[ string != string ]] - check the result as echo $? - 0 for true, 1 for false \
File test operator :  [[ -d directory name ]], [[ -f filename ]] \
command chaining operators : semicolon (;) operator, logical AND (&&), logical OR (||) operator \
eg: ls && pwd && date, first command should be successful to execute the next command \
eg: ls || hsuhgius || date - command 2 will execute only if cmd 1 fails \ 
systemctl status httpd || sudo systemctl start httpd (if it is not running status 1 then it will start ) \
cmd 1 && cmd2 || cmd3 ==> [[ -e "jkghsjk" ]] && echo "yes file" || echo " no file " \
cmd1 || cmd2 && cmd3 ==> [[ -e "file1.txt" ]] || echo "There is not file" && touch file1.txt \
if.. then.. else.. fi, if.. then.. elif.. then.. else..fi \
**Creating backup logs ** \
tar to zip or unzip a file, options - 
"-c" - to create, \ 
"-v" - verbose mode to print all the file that are archived, \
"-p" - to preserve file and dir \
"-z" - to compress the files \
"-f" - to get the file name \
timestamp=date '+%b-%d-%Y-%H-%M-%S' - To add timestamp to the backup files created \
tar -cvpzf /etc/conf/backup/logs_${timestamp}.tar.gz Source - create cron job to run automatically \ 






 

