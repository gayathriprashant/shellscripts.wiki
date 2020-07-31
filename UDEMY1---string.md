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


 

