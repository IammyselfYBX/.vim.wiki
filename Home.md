# 安装
```
export HTTPS_PROXY="socks5://192.168.1.4:7890";
export HTTP_PROXY="socks5://192.168.1.4:7890";
export ALL_PROXY="sock5://192.168.1.4:7890}";
git clone git@github.com:IammyselfYBX/.vim.git
```
## 配置
第一次下载以后
```
:PlugInstall
```

### Coc.nvim
#### 安装nodej
```bash
curl -sL install-node.vercel.app/lts | bash
```
如果下载失败就去[nodejs下载官网](https://nodejs.org/en/download/)
```bash
~/.application/node-v20.10.0-linux-x64/bin$ wget https://nodejs.org/dist/v20.10.0/node-v20.10.0-linux-x64.tar.xz
tar -Jxvf node-v20.10.0-linux-x64.tar.xz
ln -s /home/tony/.application/node-v20.10.0-linux-x64/bin/npm /home/tony/.local/bin/
ln -s /home/tony/.application/node-v20.10.0-linux-x64/bin/node /home/tony/.local/bin/
```

#### 语言服务器
```
 sudo apt install ccls
```





