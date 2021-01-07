通过抓包分析接口信息发送

**###第1步###**
接口的调用首先需要通过密码登录

	POST #接口地址已省略#/app/login/pwdLogin

参数值：
	
	mobile=138****1111&pwd=888888

从返回json中获取token值并保存 用于后续调用

token=2fb9ac4c7a4e******622c0
（测试发现是单点登录，其它地方登录后该token将失效）


**###第2步###**

通过 我的收藏>消息/图片转发 功能进行抓包发现可发送消息

请求Headers需要传入以下参数

	authKey:2fb9ac4c7a4e******622c0
	user-agent: Android
	device-id: 1222222222222
	device-version: Xiaomi
	app-version: 1086
	Content-Type: application/x-www-form-urlencoded

发消息
	
	POST #接口地址已省略#/im/offline/message/forward

参数值：
	
	targerId=群号&targerType=1&type=2&context=


抓包分析

	targerId=群号
	targerType=1 （固定值）
	type=1 （1为文本，2为图片）
	context=json字符串


context为图片时
	
	{
		"i": "19d977db0e4ec799ad258dd236346a55",
		"u": "https://mat1.gtimg.com/pingjs/ext2020/qqindex2018/dist/img/qq_logo_2x.png",
		"w": 640,
		"h": 360
	}

context为文本时

	{
		"i": "19d977db0e4ec799ad258dd236346a55",
		"c": "文本消息内容"
	}
以上的i可以md5(UUID)保持唯一不能重复

就这样，一条消息就 发送成功了
