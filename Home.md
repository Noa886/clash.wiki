# 在终端中打开clash压缩包所在的文件夹 正常应该在 ~/下载/ 文件夹下
cd ~/下载  # 带GUI的，直接在文件资源管理器里右键在终端中打开就完事了
# 解压
gunzip clash-linux-amd64-v1.11.0.gz
# 改名 
mv clash-linux-amd64-v1.11.0 clash
# 添加执行权限
sudo chmod +x clash
# 复制clash 到/usr/bin/文件夹 
sudo cp clash /usr/bin/

# 在终端中运行 clash，会在 ~/.config/clash 文件夹下生成 config.yaml 和 Country.mmdb 两个文件


# 创建service文件
sudo touch /etc/systemd/system/clash.service

# 编辑service文件 
sudo vi /etc/systemd/system/clash.service

# 粘贴进以下文本
# User改成自己的（去掉这行应该也是可以的，没试）
# ExecStart这条命令，有些人加入 -d config.yaml所在文件夹路径 ， 指定配置文件，我试了不行，config.yaml放在clash默认配置文件夹，这里不指定就正常
[Unit]
Description=clash daemon
[Service]
Type=simple
User=liwei
ExecStart=/usr/bin/clash
Restart=on-failure
[Install]
WantedBy=multi-user.target

# :wq 保存退出

使用vi进入文本后，按i开始编辑文本 
退出编辑模式  　　
按ESC键，然后： 　　　　
退出vi 　　　
:q!  不保存文件，强制退出vi命令 　　　 
:w   保存文件，不退出vi命令 　　　 
:wq  保存文件，退出vi命令 


sudo systemctl daemon-reload 
sudo systemctl enable clash 
sudo systemctl start clash 
sudo systemctl status clash