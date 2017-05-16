-- 日志
```

cat xxxx.log* | awk '{if($11=="10008") sum+=$16} END {print sum}'

cat xxxxx.log | awk '$11=="10008"'

grep "xxxx" xxxx.log

#在文件demo.log中查找所有包行INFO的行
grep 'INFO' demo.log     

#输出文件demo.log中查找所有包行ERROR的行的数量  
grep -c 'ERROR' demo.log   

 #查找不含"ERROR"的行
grep -v 'ERROR' demo.log  

#-o选项只提取xx.lua:xxx的内容（而不是一整行），并输出到屏幕上  
grep -o  'xx.lua:[0-9]\+' error.log   

#统计包含内容的统计信息(行数) 
grep -o '/xx/xx' access.log |wc -l  

grep -A 5 可以显示匹配内容以及后面的5行内容
grep -B 5 可以显示匹配内容以及前面的5行内容
grep -C 5 可以显示匹配内容以及前后面的5行内容

tail -100f xxx.log  |grep "928F372012EC49AA93F7E4D36BEB87DF"



```

