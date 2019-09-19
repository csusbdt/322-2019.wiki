This is page is for the instructor -- students in
the course do not need this information.

I used the following script to create an empty file
for each student from a spreadsheet roster.

~~~
cat ps.xls                                      \
|                                               \
sed -n 11,'${p;n;n;n;n;n;n;n;n;n;n;}'           \
|                                               \
sed s/\<td\ \ \>//g                             \
|                                               \
sed s+\</td\>++g                                \
|                                               \
awk -F',' '{gsub(/ /, "-", $1);print $1,$2;}'   \
|                                               \
awk '{x="touch students/"$2"_"$1; system(x); }'
~~~
