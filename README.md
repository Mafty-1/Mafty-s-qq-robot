# AstrBot JMComic Plugin

一个运行于 AstrBot 的 JMComic 下载插件。

通过 QQ 与 AstrBot 交互，实现：

- 搜索 JMComic 漫画资源
- 自动下载图片
- 自动生成 PDF
- 返回 QQ


---

# 功能介绍


用户发送：

```
/jm 关键词
```

机器人自动执行：

```
QQ消息

↓

AstrBot

↓

JMComic搜索

↓

下载图片

↓

生成PDF

↓

发送文件
```


---

# 环境要求


## 系统

推荐：

```
Windows 10 / Windows 11
```


## Python

要求：

```
Python 3.10+
```


检查：

```cmd
python --version
```


---

# 安装


## 1. 放入AstrBot插件目录


AstrBot目录：

默认：

```
D:\AstrBot-master\AstrBot-master
```


插件目录：

```
D:\AstrBot-master\AstrBot-master\data\plugins
```


最终结构：

```
AstrBot-master

└── data

    └── plugins

        └── astrbot_plugin_jmcomic

            ├── main.py
            ├── requirements.txt
            └── README.md

```


---

# 2. 安装依赖


进入插件目录：

```cmd
cd /d D:\AstrBot-master\AstrBot-master\data\plugins\astrbot_plugin_jmcomic
```


执行：

```cmd
pip install -r requirements.txt
```


---

# requirements.txt


内容：

```
jmcomic
pillow
pikepdf
requests
```


---

# 配置说明


打开：

```
main.py
```


修改保存目录。


找到：

```python
SAVE_PATH
```


例如：

默认：

```python
SAVE_PATH = "D:/JMComic"
```


修改：

```python
SAVE_PATH = "E:/ComicDownload"
```


这里填写你的漫画保存位置。


---

# 输出文件


默认：

```
JMComic

├── 图片缓存

└── PDF文件

```


---

# 使用方法


QQ发送：

```
/jm 漫画名称
```


例如：

```
/jm xxx
```


机器人返回：

```
正在搜索...

正在下载...

PDF生成完成
```


---

# 常见问题


## 1. 找不到模块


错误：

```
ModuleNotFoundError
```


解决：

重新安装：

```cmd
pip install -r requirements.txt
```


---

## 2. PDF生成失败


检查：

```
pikepdf
```

是否安装：

```cmd
pip install pikepdf
```


---

## 3. 下载位置错误


修改：

```python
SAVE_PATH
```


---

# License


MIT License
