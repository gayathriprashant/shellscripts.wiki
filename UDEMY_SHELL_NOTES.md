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





 