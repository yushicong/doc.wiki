-- 日志
```

cat nex_show.log* | awk '{if($11=="10008") sum+=$16} END {print sum}'

cat nex_monitor.log | awk '$11=="10008"'

scp root@10.165.120.10:/opt/file_temp/doc.html ./

curl -v -H "Content-Type: application/json" -X POST  --data ' '  http://bid-163.mtty.com/nexbid

traceroute -T -p 80 bid-163.mtty.com 

grep "BBF0E42E523941D584C0C52248594973" nex_access.log

grep 'INFO' demo.log     #在文件demo.log中查找所有包行INFO的行

grep -c 'ERROR' demo.log   #输出文件demo.log中查找所有包行ERROR的行的数量  

grep -v 'ERROR' demo.log   #查找不含"ERROR"的行

grep -o  'dsp_openrtb_manager.lua:[0-9]\+' error.log   #-o选项只提取dsp_openrtb_manager.lua:xxx的内容（而不是一整行），并输出到屏幕上  

grep -o '/ssp/show' access.log |wc -l  #统计包含内容的统计信息(行数) 

grep -A 5 可以显示匹配内容以及后面的5行内容
grep -B 5 可以显示匹配内容以及前面的5行内容
grep -C 5 可以显示匹配内容以及前后面的5行内容

tail -100f nex_monitor.log  |grep "928F372012EC49AA93F7E4D36BEB87DF"



```

