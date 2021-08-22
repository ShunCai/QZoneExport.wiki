### 配置
扩展栏右键插件图标，选择【选项】菜单进入助手配置页面  
[![hSDvRA.png](https://z3.ax1x.com/2021/08/22/hSDvRA.png)](https://imgtu.com/i/hSDvRA)  
[![hSDVu6.md.png](https://z3.ax1x.com/2021/08/22/hSDVu6.md.png)](https://imgtu.com/i/hSDVu6)

#### 配置说明     
> 部分配置项说明，更多说明请查看配置页的每个选项的说明

##### 模块配置

###### 备份类型
- 表示备份下来的文件，是以什么方式进行备份和查看，每个模块可单独配置，建议保持一致
- HTML：默认备份类型，可直接用于浏览器打开查看，包含所有QQ空间内容，[不支持离线查看](https://github.com/ShunCai/QZoneExport/wiki/Question#备份的内容是否支持离线就是无网络查看)
- Markdown：仅包含部分核心信息，不含全部内容，[使用MarkDown编辑器查看](https://github.com/ShunCai/QZoneExport/wiki/Question#MD后缀的文件如何查看)
- JSON：适用于开发者，不推荐普通用户使用，开发者可自行研究或添加QQ群：959828088

---

###### 增量备份
- 表示如何进行QQ空间数据的备份，增量备份时，请保留上次备份的文件，不需要保留上次备份的文案，[文案与文件的区别](https://github.com/ShunCai/QZoneExport/wiki/Help#QQ空间备份合并)
- 全量：默认，表示每次采集数据与下载文件时，都是全量进行，适用于一次备份后不再使用QQ空间的用户
- 上次备份：基于上次备份来进行增量备份，适用于备份后，仍正常使用QQ空间发表内容的用户
- 自定义：基于指定时间进行增量备份
- 更多详情请访问：[使用说明-增量备份](https://github.com/ShunCai/QZoneExport/wiki/Help#增量备份QQ空间)

---

###### 查询间隔
- 表示助手采集数据的采集频率，也即是翻下一页的时间间隔，单位为秒
- 可自行调整，过快可能会导致账号冻结，如遇账号冻结，可调整时间间隔，解冻后重新备份
- [更多详情](https://github.com/ShunCai/QZoneExport/wiki/Question#是否会导致QQ空间账号被冻结)

---

###### 文件下载工具
[![hSrpsP.md.png](https://z3.ax1x.com/2021/08/22/hSrpsP.md.png)](https://imgtu.com/i/hSrpsP)
- 浏览器
    - 默认下载工具，但不推荐
    - 请确保已关闭浏览器设置中的【下载前询问每个文件的保存位置】选项，否则浏览器将会一直弹窗提示保存文件，下图为Chrome浏览器设置，其它浏览器设置，请自行探索。  
     [![hSgiCD.md.png](https://z3.ax1x.com/2021/08/22/hSgiCD.md.png)](https://imgtu.com/i/hSgiCD)
    - 因浏览器与QQ空间官方限制，部分文件无法正常下载，[详情点击这里](https://github.com/ShunCai/QZoneExport/wiki/Question#文件下载工具为浏览器下载时部分文件夹下载为txt类型的文件显示已被禁止)
- 迅雷
    - 支持官方正版迅雷10+版本
    - 建议开始备份时，先启动迅雷
    - 下载文件过多时，会分批唤起添加任务，请在弹窗完成任务的添加
    - 下载时，容易造成下载卡死，就是下载速度为0KB/s
    - [更多详情点击这里](https://github.com/ShunCai/QZoneExport/wiki/Question#文件下载工具为迅雷下载时无法正常唤起或无法正常下载)
- 下载链接(迅雷专用)
    - 仅支持迅雷下载的下载链接
    - 适用无法正常唤醒迅雷的用户
    - 适用迅雷10+的非官方版本，如破解，绿化版本等
    - 下载链接在ZIP包中，解压后，打开链接文件，然后复制文件内容
    - 打开迅雷会自动添加，如不自动新建任务，可人工拷贝链接新增下载任务
    - [更多详情点击这里](https://github.com/ShunCai/QZoneExport/wiki/Question#文件下载工具为迅雷下载链接时得到的下载链接是否存在有效期)
- Aria2
    - 确保Aria2已安装，版本1.35.0+
    - 确保Aria2已启动，并开启HTTP方式的RPC服务，HTTPS未测试过。
    - 什么是Aria2？[点击这里了解](https://github.com/ShunCai/QZoneExport/wiki/Question#文件下载工具为aria2下载时无法正常下载)，懂的不解释。。。
    - 个人推荐的下载工具，下载速度是真的快
- QQ空间外链
    - 只备份文案内容，文案的配图地址，直接使用QQ空间的官方在线链接，如说说配图，相册相片等
    - 官方在线地址，存在有效期，特别是视频链接
    - 不建议使用