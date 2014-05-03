这是android源代码管理工具国内同步内容

在国内如果同步的时候出现了443，403等错误时可以试试下面的方法

`$ nslookup android.googlesource.com` <br/>
Server:		127.0.1.1 <br/>
Address:	127.0.1.1#53 <br/>
 <br/>
Non-authoritative answer: <br/>
android.googlesource.com	canonical name = googlecode.l.googleusercontent.com. <br/>
Name:	googlecode.l.googleusercontent.com <br/>
Address: 74.125.31.82 <br/>
`$ nslookup www.googlesource.com` <br/>
Server:		127.0.1.1 <br/>
Address:	127.0.1.1#53 <br/>
 <br/>
Non-authoritative answer: <br/>
www.googlesource.com	canonical name = googlecode.l.googleusercontent.com. <br/>
Name:	googlecode.l.googleusercontent.com <br/>
Address: 74.125.31.82 <br/>
 <br/>
编辑/etc/hosts文件 <br/>
` # vim /etc/hosts` <br/>
增加下面内容，保存 <br/>
`74.125.31.82 android.googlesource.com` <br/>
`74.125.31.82 www.googlesource.com` <br/>
`203.208.46.172 cache.pack.google.com` <br/>
`59.24.3.173        cache.pack.google.com` <br/>