**ARRAYS** \
How to declare an array in shell scripting ? \
eg: date_array=($(date)) , echo "${date_array[@]}" - This will take the date command in an array \
if [ $(whoami) != "root" ] - to see if it is in root with sudo privileges or not \
**sudo yum remove git wget vim** - This will remove installed software \
**OUTPUT REDIRECTION :** \ 
'>' - Will help to create a file and move the output to a new file. IF used again, will replace the previous content and override \
'>>' - This will append the new content will not override \
**INPUT REDIRECTION:** \
'<' - To provide the input \
**PIPELINE '|' : ** - Input of one command is output of next command using '|' - eg: ls | grep filename \
How to separate STDOUT and STDERR ?  \
STDIN - 0, STDOUT - 1, STDERR - 2 \ 
Eg: ls 1>success.txt 2>error.txt (It will store the status of the command in appropriate file), jghskjgh 1>succ.txt 2>err.txt \
Eg: java -version 1>java_ver.txt 2>java_ver.txt (to store either success or error in the same file) \
or java -version 1>java_ver.txt 2>&1 (Store the error in the same file as success "2>&1") \
or java -version &> java_ver.txt \
'1>' or '2>' or '2>&1' or '&>' \
echo [-e, -n, -E] --> \n, \t, \T, \v, \b, \r, \c,\a, \\(eliminates the special purpose \
**Access one shell script in another shell script** \
eg: #!/bin/bash   ./start_httpd.sh    ./stop_httpd.sh - This can be executed this way \
**To use the variable from other scripts or create a separate variables file and call the variables** \
Eg: file1.sh (#!/bin/bash test="Testing value"), file2.sh (#!/bin/bash  source ./file1.sh echo "$test") \
Eg: variables(filename) (x=10 y=20), test.sh (#!/bin/bash source ./variables echo "$x, $y") \ 
**EXIT STATUS** \
$ echo $? (will give the status of previously executed command - 0 -for success, 1 - cmd failed during execution but cmd valid) \
2 - Incorrect cmd usage, 127 - cmd is wrong ) \
**GREP USAGE** \ 
grep - It is used to search a text in a file. It needs input to search for a text "|" \
syntax - grep [options] "string/pattern" <filename> Eg: grep "line" file1.txt \
options ==> -i, -w, -v, -o, -n, -c, -A, -B, -C, -r, -l, -h \
grep -i "Above" file1.txt (To ignore case sensitivity) \
grep -w "above" file1.txt (exact matching word) \
grep -v "above" file1.txt (print everything except "above") \
grep -o "above" file1.txt (to display just the searching word) \
grep -n "above" file1.txt  ( to display the line number ) -no (to display line number with exact word) \
grep -c "above" file1.txt (count of number of lines matching) or -cw (count and word match) \
grep -A 1 "above" file1.txt (print one line after "above" match) \
grep -B 2 "above" file1.txt (print 2 lines before above match) \
grep -C 1 "above" file1.txt (print one line before and after above match) \
grep -r "above" file1.txt (to search under current dir or sub directory recursively) Eg: grep -r "bash" * \
grep -l "above" * (print only filenames) \
grep -h "above" * (will hide the file names and will display only the line matching the text) \
grep -f my_search file1.txt (my_search is a file with words like line, book, sample etc with words we need to search. This will show \
all the words to be searched through a file \
grep -e "line" -e "book" -e "sample" file1.txt (execute multiple search strings through "-e") \
grep -E "line|book|sample|string" file1.txt (with pipeline multiple word match with "-E") \
**RULES TO CREATE PATTERNS : ** \
"|" - pipeline 
"^" - To search for starting of the word. Eg: grep -E "^line" file1.txt \
eg: grep -E "^Listen" /etc/httpd/conf/httpd.conf (to search only Listen 80 port number) \
"$" - To search the word at the end of the line. Eg: grep -E "line$" file1.txt \
"^$" - Matches the empty lines \
"\" - To remove the purpose of any symbol. Eg: grep -E "\^" file1.txt (It will search for "^" symbol in the text if "\" used before the special symbol. 
"." - Eg: grep -E "t..s" file1.txt, grep -E "\." file1.txt \
"\b" - needs space before and after the string - Eg : grep -E "\bline" file1.txt \
"?" - that character can appear 0 or more times - Eg: grep -E "thi?" file1.txt - This will show either that or this \
"*" - Preceding character will search o or more times. Eg: grep -E "thi*" file1.txt - i can be many times \
"+" - Atleast one time that character must be there. Eg: grep -E "xy+" file1.txt \
"[]" - will search [TtfFgG] - will search each character individually \
"[a-d]" - will search characters from a to d \
"[a-dp-r]" - to search two set of sequences \
"^[ab]" - will search only for lines starting with a or b, "[^ab]" - will search lines other than ab \
"{N}" - number of times - eg: grep -E "xffff" file1.txt or grep -E "xf{3}" file1.txt or grep -E "xf{3,4}" file1.txt \
Eg: grep -E "xf{2,}" file1.txt - f must be min 2 times max any time \
[[:digit:]] - grep -E "[[:digit:]]" file1.txt - will display the lines that has numbers  
[[:upper:]], [[:lower:]], [[:blank:]], [[:alpha:]], [[:space:]], [[:alnum:]] \
**IMPORTANT COMMAND : ** \
To find the ipv4 address from a file  - 10.0.9.7, 192.3.45.6, 4567.89.9.9 \ 
Eg: cat file1.txt | grep "\b[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\b" - it will eliminate 4567 number \
CUT COMMAND -  It is used to get the character from a set of lines in a file \
Eg: cut -c 1 file1.txt - will get only the first character, cut -c 4,9 file1.txt, cut -c 4-9 file1.txt \
cut -c 4- file1.txt, cut -c -10 file1.txt \
FIELDS - must be separated by tab space, or if it is separated by anything else need to mention that \
EG : cut -f 1 file1.txt, cut -f 1-3 file1.txt - This will work only if fields are separated by tab \
root:etc:/root:file:xyz ==> cut -d ':' -f 2 file1.txt ==> output - etc - this will consider : as a delimiter \
cut -sf 1 file1.txt (This will display only the fields that has tab space and will eliminate lines) \
Eg : $ httpd -v ==> server version : Apache/2.4.2 () server built: oct 29 - I want only the server version value \
$ **httpd -v | grep -E "version" | cut -d '/' -f 2 | cut -d ' ' -f 1** ==> output is 2.4.2 \
The same above requirement can be done using awk command \
server version : Apache/2.4.2 () ==> $ httpd -v | awk -F '[ /]' ' /version/ {print $4} ' - -F is field separator [ /] means take space and also / as field separators \
**SYNTAX OF AWK** \
** awk[options] '[selection criteria] {action}' inputfile** eg: awk -F '[/]' '[NR==1] { print $3 }' \
awk options : -F, -f, -v, NR - number of Records (Condition), NF - number of Fields \
Default delimiter for awk command is " " space \
awk default commands : $0 - entire file, { print } - prints entire file \ 
To reverse the fields in the output - awk '{ print $3,$1 }' file1.txt\

 