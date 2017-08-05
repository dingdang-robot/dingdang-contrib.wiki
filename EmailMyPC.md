以邮件方式对电脑发送指令(基于[Email My PC](https://github.com/Jackeriss/Email_My_PC))，实现语音操控电脑

建议配合[WOL插件](https://github.com/dingdang-robot/dingdang-contrib/wiki/WOL)使用

电脑需事先安装并设置[Email My PC](https://jackeriss.github.io/email_my_pc)，感谢[Jackeriss](https://www.jackeriss.com/)

## 交互示例

### 1. 关机

- 用户：关闭电脑
- 叮当：即将关闭电脑，请在滴一声后进行确认
- 用户：确认
- 叮当：已发送关机指令

### 2. 屏幕截图

- 用户：截图
- 叮当：已发送截图指令，请查看您的邮箱

### 3. 回传摄像头画面

- 用户：摄像头
- 叮当：已发送拍照指令，请查看您的邮箱

### 4. 执行快捷键 

- 用户：发送快捷键
- 叮当：即将发送快捷键`内容` ，请在滴一声后进行确认
- 用户：确认
- 叮当：已发送快捷键

### 5. 执行CMD命令

- 用户：发送指令
- 叮当：即将发送指令`内容` ，请在滴一声后进行确认
- 用户：确认
- 叮当：已发送指令

## 配置

需电脑接收邮箱及自定义快捷键、指令(可选)

``` yml
# Email My PC
emailmypc:
    pc_email: '电脑接收邮箱'
    button: '自定义快捷键'
    cmd: '自定义指令'
```
