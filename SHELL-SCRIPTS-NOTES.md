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
