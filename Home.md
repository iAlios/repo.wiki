这是android源代码管理工具国内同步内容

在国内如果同步的时候出现了443，403等错误时可以试试下面的方法

`$ nslookup android.googlesource.com
Server:		127.0.1.1
Address:	127.0.1.1#53

Non-authoritative answer:
android.googlesource.com	canonical name = googlecode.l.googleusercontent.com.
Name:	googlecode.l.googleusercontent.com
Address: 74.125.31.82
$ nslookup www.googlesource.com
Server:		127.0.1.1
Address:	127.0.1.1#53

Non-authoritative answer:
www.googlesource.com	canonical name = googlecode.l.googleusercontent.com.
Name:	googlecode.l.googleusercontent.com
Address: 74.125.31.82

# 编辑/etc/hosts文件
 # vim /etc/hosts
# 增加下面内容，保存
74.125.31.82 android.googlesource.com
74.125.31.82 www.googlesource.com
203.208.46.172 cache.pack.google.com
59.24.3.173        cache.pack.google.com

`