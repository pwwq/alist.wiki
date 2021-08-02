[阿里云盘](https://www.aliyundrive.com)公测期间，号称不限速。

## 项目地址：

* https://github.com/Xhofe/alist
* https://github.com/Xhofe/alist-web

## 快捷部署

### 获取refresh_token

web端refreshtoken已失效，请参考这个issue通过手机端抓包/查找日志`/data/media/0/Android/data/com.alicloud.databox/files/logs/trace/`来获取`refresh_token`，或使用https://media.cooluc.com/decode_token/。

为什么不直接使用access_token，因为有效期只有两小时。经Syc大佬的提醒，获取refresh_token其实没这么麻烦，我们只需要登陆阿里云盘之后，打开开发者工具，切换到Application选项卡，点开Local storage,会有一个token项，点开就可以看到refresh_token了，此处感谢一下Syc大佬。

### 部署

使用gin作为静态资源服务器

* 前往[AList Release](https://github.com/Xhofe/alist/releases)下载对应系统的程序，解压得到一个示例配置文件和一个系统名称文件夹里面包含运行文件`alist`
* 前往[AList-web](https://github.com/Xhofe/alist-web/releases)下载打包好的前端，解压得到一个dist目录放到alist同级目录下
* 在同级目录下新建一个配置文件`conf.yml`，复制以下内容到该文件中，或直接使用示例配置文件进行修改

```
info:
  title: AList #标题
  logo: "" #网站logo 如果填写,则会替换掉默认的
  footer_text: Xhofe's Blog #网页底部文字
  footer_url: https://www.nn.ci #网页底部文字链接
  music_img: https://img.xhofe.top/2020/12/19/0f8b57866bdb5.gif #预览音乐文件时的图片
  check_update: true #前端是否显示更新
  script: #自定义脚本,可以是脚本的链接，也可以直接是脚本内容
  autoplay: true #视频是否自动播放
  preview:
    text: [txt,htm,html,xml,java,properties,sql,js,md,json,conf,ini,vue,php,py,bat,gitignore,yml,go,sh,c,cpp,h,hpp] #要预览的文本文件的后缀，可以自行添加
server:
  address: "0.0.0.0"
  port: "5244"
  search: true
  download: true
  static: dist
  site_url: '*'
  password: password #用于重建目录
ali_drive:
  api_url: https://api.aliyundrive.com/v2
  max_files_count: 3000
  drives:
  - refresh_token: xxx #refresh_token
    root_folder: root #根目录的file_id
    name: drive0 #盘名，多个盘不可重复，这里只是示例，不是一定要叫这个名字，可随意修改
    password: pass #该盘密码，空（''）则不设密码，修改需要重建生效
    hide: false #是否在主页隐藏该盘，不可全部隐藏，至少暴露一个
  - refresh_token: xxx #只有一个盘的话，该段完全可以删除，反之有更多可以继续添加
    root_folder: root
    name: drive1
    password: pass
    hide: false
database:
  type: sqlite3
  dBFile: alist.db
```

填入最开始获取到的`refreshtoken`，然后自行修改配置文件中默认的值

现在的情况应该是，目录下有两个文件`alist`、`conf.yml`和一个文件夹`dist`:

```
$ tree
.
├── alist
├── conf.yml
└── dist
    ├── favicon.ico
    ├── index.html
    └── static
        ├── css
        │   ├── about.f0b54b1c.css
        │   ├── app.4f0c3e9a.css
        │   └── chunk-vendors.8f913079.css
        ├── img
        │   └── alist.bcb68ba0.png
        └── js
            ├── about.8108f65b.js
            ├── app.34cb39e5.js
            └── chunk-vendors.131f0f41.js
 
5 directories, 12 files
```

在该文件夹下面执行下面的命令（Linux）

```
chmod +x alist
nohup ./alist > log.log 2>&1 &
```

### 守护进程（可选）

创建编辑`/usr/lib/systemd/system/alist.service`添加以下内容，其中`path_alist`为`alist`所在的路径

```
[Unit]
Description=alist
After=network.target
 
[Service]
Type=simple
WorkingDirectory=path_alist
ExecStart=path_alist/alist -conf conf.yml
Restart=on-failure
 
[Install]
WantedBy=multi-user.target
```

然后`systemctl daemon-reload`重载配置，现在你就可以使用这些命令来管理程序了：

```
启动: systemctl start alist
关闭: systemctl stop alist
自启: systemctl enable alist
状态: systemctl status alist
```

### 反向代理

程序默认监听5244端口，要实现https访问，需要使用nginx反向代理，在配置文件中加入

```
location / {
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_redirect off;
    proxy_pass http://127.0.0.1:5244;
}
```

## 常见问题解答

1. 如何给文件夹设置密码？
在要加密的目录名称后面加上.password-密码，列表中会自动消除后面的密码部分。
2. 如何隐藏文件夹
在要隐藏的文件夹名称后面加上.hide即可。
3. 如何重建目录树
点击网页底部的rebuild按钮，输入配置文件中设置的server.password确定即可。
4. 如何设置根目录？
修改配置文件中的ali_drive.root_folder 为想要设置的文件夹的file_id即可。文件夹的file_id是什么？根目录就是root，其他目录为点进文件夹之后的url中folder/后面那一串
5. 如何自定义网页底部链接？
修改配置文件中的footer_text和footer_url为要设置的内容，或者不填则不会显示。
6. 怎么复制文件直链？
点进文件，右上角有复制直链的按钮。
7. 修改网站icon？
替换掉dist目录下的favicon.ico即可。
8. 为什么新上传的文件不显示/删除了的文件还在？
列表展示的是本地数据库里的数据，更新文件之后需要重建。
9. 如何更新？
前端：下载新的打包好的文件，删掉原来的dist文件夹，解压新的dist放入原来的位置即可。后端：pkill alist 停掉老的进程，删除旧的alist，下载新的alist，查看配置文件，补上新的配置项，再次运行即可。
10. 运行显示检查更新之后直接报错？
可能是无法访问到GitHub的api，可以在命令行后面加上-skip-update跳过检查更新。
11. 怎么指定路径重建？
在哪个路径点rebuild就是在哪里重建。
12. The input parameter limit is not valid. limit should be less than 200？
[Xhofe/alist-web#22](https://github.com/Xhofe/alist-web/issues/22)


转载自https://www.nn.ci/archives/alist.html
