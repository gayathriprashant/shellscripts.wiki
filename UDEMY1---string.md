**STRINGS OPERATIONS : ** \
name="shell", echo "${#name}" - output 5- length of the string \
Concatenate 2 strings - eg: path1="/etc/xyz" path2="file1.txt" con_path=$path1/$path2 (${string1}${string2} will concatenate 2 strings) \
Convert strings to lower or upper case - name="shell" echo "${ name^^ }" - to upper, echo "${ name,,}" - to lower \
dirname, basename on path/strings - eg: dirname /etc/conf/httpd.conf - output : /etc/conf, basename path - output: httpd.conf \
