```
https://github.com/google/leveldb.git
```
进入git clone下来的项目中
```
make
```
此时leveldb/下多出out-shared和out-static目录，其中out-shared/下有：
db db_bench helpers libleveldb.so libleveldb.so.1 libleveldb.so.1.19 port table util等文件
然后执行：
```
sudo cp out-shared/libleveldb.so* /usr/local/lib & sudo cp -R include/* /usr/local/include
```
将动态链接库.so文件拷贝到系统环境中。
