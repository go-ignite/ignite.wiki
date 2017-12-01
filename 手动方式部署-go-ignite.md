go-ignite分为两个项目：

* ignite 用户面版，用于用户帐号激活与服务查看
* ignite-admin 管理面版，用于邀请码批量生成与管理，以及用户流量查看与用户服务端容器管理

### 下载安装包

分别下载ignite和ignite-admin最新release安装包

[ignite安装包下载](https://github.com/go-ignite/ignite/releases)

[ignite-admin安装包下载](https://github.com/go-ignite/ignite-admin/releases)

### 上传到目标服务器

将ignite和ignite-admin的安装包通过scp或者其他方式，上传到目标服务器并解压，注意最好将解压后的ignite和ignite-admin目录，放置于同级目录下，比如:

```bash
/home/ignite
/home/ignite-admin
```

### 配置与启动ignite

1. 进入ignite目录，将conf/config-temp.toml 修改为 conf/config.toml，并编辑配置文件：

```text
[app]
address = ":5000"

[db]
driver = "sqlite3"
connect = "./data/ignite.db"

[ss]
image = "goignite/ss-go:latest"

[host]
address = "localhost"
from = 5001
to = 6000
```
* address: ignite站点启动监听端口，默认启动后，程序监听0.0.0.0:5000，可根据自己需要进行修改，注意程序监听端口不能与后面from/to的端口范围重叠
* driver: go-ignite支持sqlite3与MySQL，对于内存配置不够高的机器，建议采用sqlite3作为数据库，完全能满足一般使用需要，如果需要切换到MySQL，需要将driver值修改为```mysql```
* connect: 数据库连接字符串，默认指向ignite/data，初次启动使用ignite，程序会自动创建ignite.db。如果需要使用MySQL，请参考该连接字符串配置，并进行修改：```connect = "root:password@tcp(localhost:3306)/ignite?charset=utf8"```
* image: ignite所默认使用到的SS服务端镜像，无需更改
* address: 服务器的公网IP，或者可以解析到此服务器公网IP的域名，用来在ignite用户面版中显示为可连接的服务器地址
* from / to: ignite的SS服务端所使用的端口范围，默认从5001开始，到6000，所有用户的SS服务器端口均在此范围内生成，请确保此端口范围不被防火墙阻拦。也可以跟进需要自定义端口范围，需要注意，不能与程序监听端口所重叠

2. 启动ignite

配置完毕后，可以启动ignite： ```nohup ./ignite &``` ，启动完毕后，使用浏览器访问服务器IP:5000即可访问。

__注意__: 由于是采用nohup方式启动，系统重启或者进程退出后，需要再次手动启动ignite，可以考虑用upstart/supervisor/systemd来作为守护进程，管理ignite的运行。

### 配置与启动ignite-admin

1. 进入ignite-admin目录，将conf/config-temp.toml 修改为 conf/config.toml，并编辑配置文件：

```text
[app]
address = ":8000"

[db]
driver = "sqlite3"
connect = "../ignite/data/ignite.db"

[auth]
username = "admin"
password = "123"
secret = "123"
```
* address: ignite-admin站点启动监听端口，默认启动后，程序监听0.0.0.0:8000，可根据自己需要进行修改，注意程序监听端口不能与ignite配置文件中from/to的端口范围重叠
* driver: 支持sqlite3与MySQL，与ignite中配置一致
* connect: 与ignite中配置一致
* username: 管理面版登录用户名
* password: 管理面版登录密码，请设置一个安全且足够复杂的密码
* secret: 管理面版中用来生成JWT token的secret，可随意设置

2. 启动go-ignite

配置完毕后，可以启动ignite： ```nohup ./ignite-admin &``` ，启动完毕后，使用浏览器访问服务器IP:8000即可访问。


### 进阶设置 - 使用Systemd管理go-ignite进程

通常nohup启动的程序，会随着程序运行异常，或者服务器重启后，程序退出而终止运行，通常我们会使用upstart/systemd/supervisor来作为系统守护进程，来管理我们的应用程序，这样在程序异常退出，或者服务器重启后，程序会自动启动并运行。这里介绍如何用Systemd来管理go-ignite进程。

在ignite和ignite-admin的daemon目录中，能分别找到ignite.service 和 ignite-admin.service 配置模板，将它们分别拷贝到系统 ```/lib/systemd/system```

修改配置模板中的几个关键配置项：

```text
WorkingDirectory=/path/to/ignite
ExecStart=/path/to/ignite/executable
User=root
```
* WorkingDirectory: 程序工作目录，指向ignite或者ignite-admin所部署的目录
* ExecStart: 可执行程序路径，指向ignite或者ignite-admin可执行程序路径
* User: 程序运行时所使用的系统账户，可根据系统已有账户进行修改，请注意，改账户必须有权限访问ignite或者ignite-admin部署目录，并且改账户应当加入系统docker用户组，这样才有权限与docker进行交互。

配置完成后，分别enable ignite与ignite-admin的service，并启动：

```bash
sudo systemctl enable ignite && sudo systemctl start ignite
sudo systemctl enable ignite-admin && sudo systemctl start ignite-admin
```
