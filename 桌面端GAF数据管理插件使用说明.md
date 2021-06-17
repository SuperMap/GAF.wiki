#桌面端GAF数据管理插件使用说明
桌面端GAF数据管理插件使（SuperMap iDesktopX GAF插件)，使用该插件可直接在SuperMap iDesktopX中登录访问、注册、同步、下载、上传GAF数据源和工作空间

## 1.下载jar包
[releases](https://github.com/yifu-du/gaf-images/tree/main/gaf-idesktopx-plugin/releases/README.md)
## 2.安装
- 安装SuperMap iDesktopX 10i(2020)，版本要求10.1.2以上 [官网](http://support.supermap.com.cn/product/iDesktopX.aspx)
- 复制插件jar包到iDesktopX安装目录下的``bundles/plugin_bundles``子目录中（不存在则手动创建）
## 操作说明
### 配置
开始菜单选择GAF,在基本设置中配置GAF服务器的地址
### 登录
单击左上方GAF选项弹出下拉框选择"登录"，在弹出的对话框中填写用户名密码等信息。登录完成后右侧浮动面板会多出"GAF数据源"和"GAF工作空间"
### 打开GAF工作空间
1. 点击右侧"GAF工作空间"浮动面板，在树形列表中”双击“某个工作空间
2. 文件型下载到本地完成后自动打开
3. 到右侧"GAF数据源"浮动面板，下载当前工作空间使用到的文件型数据源到同一目录
4. 数据源下载完成后，左侧"工作空间管理器"刷新数据源
### 注册工作空间到GAF（文件型自动上传）
1. 使用iDesktopX打开要注册的工作空间
2. 单击左上方GAF选项弹出下拉框选择"注册工作空间"
3. 注册完成后右侧"GAF工作空间"将会看到注册的信息
### 同步上传已修改的文件型工作空间和文件型数据源（数据连接型不需要同步）
1. 使用iDesktopX打开要注册的工作空间并修改内容
2. 单击左上方GAF选项弹出下拉框选择"同步工作空间"
### 打开GAF数据源
点击右侧"GAF数据源"浮动面板，在树形列表中”双击“某个数据源
### 注册数据源到GAF（文件型自动上传）
1. 使用iDesktopX打开要注册的数据源
2. 点击右侧"GAF数据源"浮动面板，在树形列表中"右键单击"某个父级节点，在弹出的选项中
3. 在弹出的表格选项中选择要注册的数据源
4. 注册完成后右侧"GAF数据源"选中的那个父级节点下将会看到注册的信息
### 发布服务
发布服务是iDesktopX自带的功能
1. 使用iDesktopX打开要注册的工作空间
2. 左侧"工作空间管理器"右键选择"发布服务"
3. 在弹出的对话框中，创建iserver链接，填写发布参数，选中要上传的数据文件提交等待
### 其他：
上传、下载、分享、属性。。。（可自行探索）
## 预览
![avatar](https://raw.githubusercontent.com/yifu-du/gaf-images/main/gaf-idesktopx-plugin/config.png)
![avatar](https://raw.githubusercontent.com/yifu-du/gaf-images/main/gaf-idesktopx-plugin/login.png)
![avatar](https://raw.githubusercontent.com/yifu-du/gaf-images/main/gaf-idesktopx-plugin/workspace.png)
![avatar](https://raw.githubusercontent.com/yifu-du/gaf-images/main/gaf-idesktopx-plugin/leftTop.png)
![avatar](https://raw.githubusercontent.com/yifu-du/gaf-images/main/gaf-idesktopx-plugin/addDatasource.png)

