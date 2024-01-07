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


# 快捷键
<table>
    <tr> <!-- 第一行数据 -->
        <th colspan="3">YBX vim快捷键 </th> <!-- 表头，用于居中显示；合并 3 行为 CBW 数据封包 -->
    </tr>
<!------------------------------ 第二行数据 -->
    <tr> 
    <th rowspan="2"> 恢复/撤销 </th> <!-- 表头，用于居中显示；合并 2 行为 字节 -->
         <!-- 表头，用于居中显示；合并 3 列 <th colspan="2"> 位 </th> -->
        <td>  &lt; S-u&gt;  </td>
        <td> 恢复撤销的内容 </td>
    </tr>
    <tr>
        <td>  &lt; C-u&gt;  </td>
        <td> 撤消对整行的修改 </td>
    </tr>

<!----------------------------------------- 第三大行数据 -->
<tbody>
    <tr> 
    <th rowspan="8"> 分屏 </th> 
         <td> s&lt;right&gt;</td>
         <td> 左右分屏 光标在右边 </td>
    </tr>
    <tr>
        <td>  s&lt;left&gt;  </td>
        <td> 左右分屏 光标在左边 </td>
    </tr>
    <tr>
        <td>  s&lt;up&gt;  </td>
        <td> 左右分屏 光标在上边 </td>
    </tr>
    <tr>
        <td>  s&lt;down&gt;  </td>
        <td> 左右分屏 光标在下边 </td>
    </tr>
    <tr>
        <td>  &lt;C-M-left&gt;  </td>
        <td> 向左扩张窗口 </td>
    </tr>
    <tr>
        <td>  &lt;C-M-right&gt;  </td>
        <td> 向右扩张窗口 </td>
    </tr>
    <tr>
        <td>  &lt;C-M-up&gt;  </td>
        <td> 向上扩张窗口 </td>
    </tr>
    <tr>
        <td>  &lt;C-M-down&gt;  </td>
        <td> 向下扩张窗口 </td>
    </tr>

<th rowspan="2"> C语言 </th> 
         <td> &lt;C-c&gt;</td>
         <td> 编译 </td>
    </tr>
    <tr>
        <td>  &lt;C-i&gt;  </td>
        <td> 运行 </td>
    </tr>
</tbody>    
</table>


