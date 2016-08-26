node.js: https://nodejs.org/api
jquery：http://api.jquery.com/ \n

sublime  
https://packagecontrol.io/installation#st3
Handlebars
https://www.zhihu.com/question/24736400


psql:
http://wenzhixin.net.cn/2014/01/12/hello_postgresql
http://pangge.blog.51cto.com/6013757/1739794
https://wiki.archlinux.org/index.php/PostgreSQL_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)
http://stackoverflow.com/questions/27984866/fatal-role-root-does-not-exist
http://stackoverflow.com/questions/11919391/postgresql-error-fatal-role-username-does-not-exist


 MySQL和PostgreSQL安装后的默认密码 2006-12-15 17:10:03
分类： 数据库开发技术
MySQL默认的超级管理员是root
连接方法:mysql -u root
默认密码为空
修改密码的方法:mysqladmin -u root password 'new password'

PostgreSQL默认的超级管理员密码是postgres
连接方法:psql -U postgres(注意,是大写的-U)
默认密码为空
修改密码的方法是,用psql登入管理:psql -U postgres
然后用这样的命令来修改密码:alter user postgres with password 'new password'