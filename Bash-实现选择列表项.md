有时候我们有一种需求就是在shell中需要做一个选择列表,RX

#!/bin/bash
#
VAR=(apple xiaomi huawei meizu)
select i in ${VAR[*]};do
    break;
done

echo "your choice is $i"