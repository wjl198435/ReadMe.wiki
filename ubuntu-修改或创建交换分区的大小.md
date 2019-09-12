## 第一：查看当前空间大小：
###       free -m
                 total       used       free     shared    buffers     cached
Mem:          1002        977         24          0         25        638
-/+ buffers/cache:        313        688
Swap:         991          0       991

创建交换分区：
## 第二：进入root用户 输入 sudo -i 然后输入密码，就可以了。
## 第三：用户在根目录下创建一个目录
        $mkdir /swap 
## 第四：进入swap目录；
        $cd /swap
## 第五：输入要创建交换分区命令然后回车；
       $dd if=/dev/zero of=swapfile bs=1024 count=4194304
       可以看到如下内容:

       记录了1029000+0 的读入
       记录了1029000+0 的写出
       1053696000字节(1.1 GB)已复制，69.0168 秒，15.3 MB/秒

       可以用ls -lh 可以看到一个文件。
       -rw-r--r-- 1 root root 1005M 2010-01-02 14:35 swapfile

## 第六：输入命令       
        $sudo mkswap swapfile (sudo mkswap -f swapfile )可以看到下面内容：
        mkswap: swapfile: warning: don't erase bootbits sectors
        on whole disk. Use -f to force.
        Setting up swapspace version 1, size = 1028996 KiB
        no label, UUID=82eda1f8-f20a-4ca0-ba21-a4bdce5b765a
## 第七：挂载交换分区：
     $sudo swapon swapfile
## 如果想卸载的话输入：
     $sudo swapoff swapfile
## 第八：再查看空间大小:
     $free -m
             total       used       free     shared    buffers     cached
Mem:          1002        980         21          0         13        738
-/+ buffers/cache:        229        773
Swap:         1899          0       1899