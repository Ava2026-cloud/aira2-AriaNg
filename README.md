# aira2-AriaNg
加环境变量：此电脑→属性→高级系统设置→环境变量→系统变量→Path→新建→粘贴路径→一路确定验证：cmd输入aria2c -v，输出版本即成功
--------
验证Aria2环境变量是否生效
 
按下 Win+R ，输入 cmd 打开命令提示符。
 
输入指令： aria2c -v ，如果弹出Aria2的版本信息（如 aria2 version 1.37.0 ），说明环境变量配置成功；若提示“不是内部或外部命令”，则需重启命令提示符/电脑，或检查路径是否填写正确。

没有就检查后重启
--------
一、第一步：创建Aria2永久配置文件
 
找到Aria2的解压目录（如 C:\AppData\aria2-1.37.0-win-64bit-build1 ），新建文本文档，重命名为 aria2.conf （后缀改 .conf ，不是 .txt ）。
 
写入以下配置（仅适配本地使用，极简且实用）：
conf
  

# 核心RPC配置（本地连接必备）
enable-rpc=true                # 开启RPC服务
rpc-listen-port=6800           # 默认端口，匹配AriaNg
rpc-listen-address=127.0.0.1   # 仅本地访问，更安全
rpc-allow-origin-all=true      # 解决本地AriaNg跨域问题
# 下载相关配置
dir=D:\Aria2_Downloads         # 自定义下载保存路径，建议非C盘
continue=true                  # 开启断点续传
max-concurrent-downloads=5     # 同时下载最多5个任务
split=10                       # 单文件分10线程下载
max-connection-per-server=10   # 单服务器最多10连接
# 日志与缓存（可选）
log-level=warn                 # 仅记录警告日志，减少文件大小
disk-cache=64M                 # 64M缓存，提升下载速度
 
 
保存文件，确保和 aria2c.exe 在同一目录。
 
二、第二步：制作一键启动批处理脚本
 
在Aria2解压目录，新建文本文档，重命名为 启动Aria2.bat （后缀改 .bat ）。
 
写入以下内容：
bat
  

@echo off
title Aria2本地服务
aria2c --conf-path=aria2.conf
pause
 
 
保存后，双击这个bat文件，就能自动加载配置并启动Aria2的RPC服务，命令行窗口会保持运行（不要关闭，最小化即可）。
 
三、第三步：本地AriaNg的使用
 
打开本地下载的AriaNg网页文件（如 index.html ），无需修改任何配置，刷新后会自动连接本地6800端口的Aria2服务，状态显示已连接。
 
若偶尔连接失败，只需在AriaNg左侧点击Aria2设置 → RPC设置，确认RPC地址为 http://127.0.0.1:6800/jsonrpc ，点击保存并刷新即可。
 
四、长期使用的小技巧
 
开机自启：将 启动Aria2.bat 快捷方式拖到开始菜单→启动文件夹（Win+R输入 shell:startup 打开），电脑开机后自动启动Aria2服务。
 
后台运行：若不想保留命令行窗口，可将bat脚本内容改为：
bat
  

@echo off
start /b aria2c --conf-path=aria2.conf
 
 
（注意：后台运行后，需在任务管理器中结束 aria2c.exe 进程才能停止服务）。
 
日志查看：若下载出问题，可在 aria2.conf 中添加 log=aria2.log ，会在目录生成日志文件，便于排查错误。
-----
本人也是刚刚做这些，新手研究分享，谢谢
