1.下载 Faiss源代码

Shell

$ git clone https://github.com/facebookresearch/faiss.git
1
$ git clone https://github.com/facebookresearch/faiss.git
2.安装编译需要的工具

Shell

$ brew install llvm
1
$ brew install llvm
3.修改调整源代码，准备编译

Shell

$ cd faiss
$ cp example_makefiles/makefile.inc.Mac.brew makefile.inc
1
2
$ cd faiss
$ cp example_makefiles/makefile.inc.Mac.brew makefile.inc
4.编译

Shell

$ make all
1
$ make all
5.执行测试用例

Shell

#需要手工指定动态库的搜索路径，否则会提示“dyld: Library not loaded: @rpath/libomp.dylib”，导致进程无法启动

$ export DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:/usr/local/opt/llvm/lib/
$ ./tests/demo_ivfpq_indexing
1
2
3
4
#需要手工指定动态库的搜索路径，否则会提示“dyld: Library not loaded: @rpath/libomp.dylib”，导致进程无法启动
 
$ export DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:/usr/local/opt/llvm/lib/
$ ./tests/demo_ivfpq_indexing