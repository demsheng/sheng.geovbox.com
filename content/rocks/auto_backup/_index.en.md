---
title: Automatic backup
weight: 7
pre: "<b></b>"
---

#### 1. Schedule the job: `vi /etc/crontab`

```bash
# every 2 min
#*/2 * * * * root /home/zhangsan/backup.sh
# run backup.sh every 30 days
* * */30 * * root /root/backup.sh
```

#### 2. Write the script: `vi /root/backup.sh`

```bash
#1. copy the data first
cp -r /home/zhangsan /mnt/sda1 # data is in /home/zhangsan; copy it to /mnt/sda1
#2. archive
tar -zcPvf /mnt/sda1/zhangsan_$(date "+%Y%m%d").tar.gz /mnt/sda1/zhangsan  # archive the zhangsan folder _%H%M
#3. remove the temporary copy
rm -rf /mnt/sdc1/zhangsan
#4. move
find /mnt/sdc1 -mtime 60 -name "zhangsan_*.tar.gz" -exec mv {} /mnt/zhangsan/canDelIfOverOneYear ;          # move archives older than 60 days to canDelIfOverOneYear
#5. delete files older than one year
find /mnt/sdc1/canDelIfOverOneYear -mtime 365 -name "*.tar.gz" -exec rm -rf {} \;   # -mtime 365: older than 365 days; -cmin +1: older than one minute
```
