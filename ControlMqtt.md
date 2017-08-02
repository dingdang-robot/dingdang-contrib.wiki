# 通过Mqtt协议与其他开发板通讯传递数据。<br>
注：目前处于开发阶段，难免会有一些BUG，以后功能还会慢慢加。<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;需要paho-mqtt的支持

# 交互实例1：<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 用户：环境温度<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 叮当：已经接收到指令<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 叮当：当前环境温度26℃

# 交互示例2（RaspberryPi & Arduino）<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 用户：浇水<br>
&nbsp;&nbsp;&nbsp;&nbsp;- 叮当：已经接收到指令<br>
然后此时Arduino浇水，为了防止浇水过量或不足，浇水量为开发者在Arduino中设定的根据当前土壤湿度确定的浇水范围

# 配置：<br>
#使用mqtt与其他设备连接，作为Publisher<br>
mqttPub:<br>
&nbsp;&nbsp;&nbsp;&nbsp;host: 'mqtt代理器的地址'<br>
&nbsp;&nbsp;&nbsp;&nbsp;port: 'mqtt代理器的端口'<br>
&nbsp;&nbsp;&nbsp;&nbsp;topic_p: '发布的主题'<br>
&nbsp;&nbsp;&nbsp;&nbsp;topic_s: '订阅的主题'