**ARRAYS** \
x=(1 2 3 "shell" "scripts")
echo "${x[@]}" or ${x[*]} ==> to get the entire values in the array, "${x[0]}", "$x[3,4]".. so on \
${x[@]:2} ==> from index 2, ${x[@]:2:4} ==> range of values, ${#x[@]} ==> # is used to find the length \
declare -a x=(1 2 3 4 5) ==> another way of declaring an array; z[0]=20;z[1]=30; echo "$z[@]" => declare based on index position \
read -a array1 ==> then give array inputs in the command line \
Add elements or value to an existing array or remove from array ==> eg: list=("apple" "banana" "xyz") \
list=("${list[@]}" "berries") ==> to add arrays \
TO REMOVE ==> unset list[2] (will remove that particular index value) \
my_arr=(1 2 3 4) for each in ${my_arr[@]} do. done ==> this will read each value from the declared array \
array=($(date)) ==> date is declared as array \
 