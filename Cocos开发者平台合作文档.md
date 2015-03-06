Cocos开发者平台合作文档


定义如下文档中提及的概念：

1. 开发者平台 ： Cocos开发者平台，域名：http://cn.cocos.com
2. 第三方平台 ： 为开发者服务的第三方平台 ，比如 Admob，AWS等
3. 开发者 : 开发者平台的服务用户群体，程序员、设计师、开发团队主管、产品、项目管理、开发公司负责人
4. 用户 : **第三方平台** 的 终端用户，一般是最终的消费者，对于开发过程和后台完全不用了解，比如手机用户、游戏玩家
5. APP & APPID : **开发者平台** 的开发者在开发者平台创建的应用（APP）会在 开发者平台 生成一个 9位的 数字ID 为APPID，开发者平台保证此APPID 在 **开发者平台** 的唯一性
6. MINISITE ：**第三方平台** 按照开发者平台的UI规范 开发的单独针对 **开发者平台** 开发的自己业务模型的缩减或者适配版本，不应该包含 **第三方平台** 自身业务主网站的页面头部和尾部
7. iFrame : 一个HTML标签（技术<iframe src=""></iframe>），**开发者平台** 会把 **第三方平台** 提供的 **MINISITE** 用 iFrame 的方式接入 **开发者平台**


# 目前能够提供的合作内容

* 开发者平台的账户通过iFrame的方式接入第三方平台单独针对开发者平台开发的MINISITE
* 开发者平台的APPID开通服务通知到第三方平台，第三方平台自己建立自己业务模型中是否需要APPID的概念，进而建立第三方平台内部APP和开发者平台APP在APPID的方面的对应关系
* 第三方平台基于开发者平台的APPID创建订单号通知开发者平台，完成支付流程
* 开发者平台完成支付流程后通知第三方平台开通相应的服务


# 目前暂不能接入的需求

* 第三方平台的账户登录开发者平台（账户互通）- 暂无接入计划
* 第三方平台接入开发者平台的iFrame内的MINISITE不能完成 基本或者完整的 第三方平台内相关逻辑，需要跳转到第三方平台主站继续操作
* 第三方平台接入开发者平台的iFrame内的MINISITE在流程中引导开发者完善或者补充自己平台的信息，进而脱离开发者平台




其他技术文档（待整理）：



Cocos开发者平台
应用接入接口说明


[版本1.04]





触控科技
2015-02











修订记录

编号	文档版本	修订
章节	修订内容	修订日期
1)		1.01	2	增加app_platform参数;	2015/1/5
2)		1.02	7,9,10,11	统一第三方订单号字段为order_id;	2015/1/5
		11	变更了JS API接口地址	
3)	1.03	7	订单状态说明修改	2015/1/29
		10	增加order_status参数：5=>退款成功	
		9	增加app_id，开发者应用ID	2015/2/2
		14	增加错误代码20511，app_id无效	
4)	1.04	14	增加错误代码20003-20018	2015/2/25
		15-25	增加针对用户和APP的接口	
目录
修订记录	2
1.	签名规则（通用）	1
2.	站内应用接入	2
3.	获取访问token	3
4.	刷新访问token	3
5.	第三方服务开通通知	3
6.	推送通知消息	4
7.	第三方订单状态更新接口（第三方开发）	4
8.	通知来源校验	5
9.	订单创建	6
10.	订单状态更新（向开发者平台通知订单状态）	6
11.	JS API接口	7
12.	通用成功信息	7
13.	错误信息	7
14.	错误代码列表	8
15.	获取用户信息	10
16.	获取App信息	10
17.	检测用户名是否注册	11
18.	用户注册	11
19.	用户激活	12
20.	用户登录	12
21.	用户修改密码	12
22.	找回密码验证Token	13
23.	用户找回密码	13
24.	修改用户名	14
25.	客户端用户访问WEB自动登录	14


 
本文档除有特别说明外，数据传输都使用get方式发送，返回数据一律使用json格式。
接口返回的 json 数据会根据业务情况进行增加，客户端不应假定json 数据中返回的对象数据个数。

Oauth2.0 授权流程图
 
目前仅实现并提供站内应用接入、登录接入、订单创建等相关功能，暂未上线Oauth2.0 登录授权页功能。
以上流程图中
Client ： 即本文档所称的第三方开发者
Resource Owner : 即平台的注册用户
Authorization Server 和 Resource Server 目前均指开发者平台，即这些服务都由开发者平台服务器提供服务。

返回数据中的各种key名称，除非特别说明，默认均为小写。

以下接口中相关实现都基于默认已登录并授权访问。
1.	签名规则（通用）
签名规则适应用于所有需要进行签名验证的接口。
在请求参数列表中，除去sign参数外，其他需要使用到的参数都是要签名的参数。
对参数按a-z的顺序进行排序，然后使用&符号，将需要签名的数据按照key=val的形式连接起来最后附加上app_secret的值，示例URL：
https://passport.cocos.com/oauth/token/?client_id=103&app_key=aeb09dcb8e1eab0d1306625b268d5e2a&grant_type=password&password=111111&username=hhhhhh@chukong-inc.com&sign=1f04f8520ce4808761aa4fc1ad04e838
该URL生成的签名字符串前面部分为：
app_key=aeb09dcb8e1eab0d1306625b268d5e2a&client_id=103&grant_type=password&password=111111&username=hhhhhh@chukong-inc.com

假设其app_secret为：
090efb8c3d3a6107b59202f765f18343

那么查询字符串连接app_secret后生成的字符串为：
app_key=aeb09dcb8e1eab0d1306625b268d5e2a&client_id=103&grant_type=password&password=111111&username=hhhhhh@chukong-inc.com090efb8c3d3a6107b59202f765f18343

通过md5后生成最终的签名字符串为：
1f04f8520ce4808761aa4fc1ad04e838
注意：
1. 关于签名字符串，最后生成的应用都是小写。
2. 待签名的字符串值应当是没有进行过URL Ecodeing的原值，而且传输的过种中，如果参数中含有特殊字符，如@、&之类的，在传输的时候，需要进行URL Ecodeing操作。
3. 生成签名字符串必须是所有除sign本身以外的其它所有参数，即使其值为空。

2.	站内应用接入
本接口由开发者平台主动发起，第三方需要接收相关参数并实现自身的相关逻辑
示例：http://cn.cocos.com/demo/play?app_id=613934525&app_key=4e62a8e22db0fe0a5e2db487ba4282a9&app_platform=1&create=1412818164&expire=1412904564&session=849a0a464212d4b624e0de7b52d1c943&uid=400053&sign=5c64367fb7d181a7a592c3521da6322f
(注：以上地址目录不可访问，仅做URL展示示例)

传入第三方应用的参数：
app_id	开发者的应用ID
app_key	第三方应用的app_key
create	session开始时间
expire	session过期时间
session	session值
uid	开发者的UID
app_platform	应用平台(1:ios,2:andriod)
sign	数据签名

第三方应用需要自行实现该接口的接入，以上参数会提交给第三方url（该url在开通应用时需要给开发者平台提供），验证数据签名是否正确，以及使用oauth相关接口及时刷新session状态。

3.	获取访问token 
本接口用于获取一个经过授权的访问令牌，以便于后续访问用户的相关资源
接口地址：https://passport.cocos.com/oauth2/access_token
上传参数：
code	即本文档中“2.站内应用接入”接口中传递的session值，该接口只在第一次调用有效
grant_type	authorization_code
sign	数据签名

返回数据（JSON）：
access_token	访问令牌，接下来的每次访问都需要使用。
refresh_token	刷新令牌（在访问令牌过期后，执行“刷新访问令牌”操作时使用，每次刷新访问令牌会同步更新刷新令牌）
expires_in	访问信息过期时间（单位秒）
scope	权限（暂未使用，默认为basic）

4.	刷新访问token 
在“3.获取访问token”接口中的‘访问令牌’过期后，执行本操作刷新访问领牌，会颁发新的访问令牌和刷新令牌以延长访问授权周期，如果刷新令牌也已经过期，则需要重新登录。
接口地址：https://passport.cocos.com/oauth2/access_token

上传参数：
uid	用户ID
refresh_token	刷新令牌(第二步获取到的刷新令牌)
grant_type	refresh_token
sign	数据签名

返回数据：
同“3.获取访问token”
5.	第三方服务开通通知 
本接口用于标识开发者游戏应用的第三方服务开通状态
接口地址：https://passport.cocos.com/app/service?app_id=
上传参数
access_token	用户访问令牌
app_id	app_id
sign	数据签名

返回参数：
status	1
info	服务开通成功
data	
6.	推送通知消息 
本接口用于第三方服务向指定的用户推送消息、通知（前台暂未显示消息通知，后期开放）
接口地址：https://passport.cocos.com/message/push
上传参数：
uid	通知到的用户ID
title	标题
content	内容
objid	发送对象的ID
expire	过期时间
client_id	第三方服务ID
sign	数据签名

返回参数：
返回通用成功信息或者失败信息

7.	第三方订单状态更新接口（第三方开发）
开发者平台通知第三方订单状态变更接口，由第三方开发的，并提供给开发者平台。
上传参数:
参数名	参数说明
notify_id	通知校验ID。用于调用通知来源校验接口，以确认通知来自开发者平台。
order_id	第三方订单号
order_status	订单状态
	
order_status订单状态说明：
order_status	订单状态说明
0	等待支付
1	支付成功，等待发货
3	已取消
4	已申请退款
5	退款成功
6	退款失败

成功返回参数：
status	状态码
info	返回信息

返回参数说明：
status	info	返回信息说明
1	订单状态更新成功 	第三方订单状态处理成功
2	订单状态更新失败	第三方订单状态处理失败

成功示例：
{"status":1,"info":" \u8ba2\u5355\u72b6\u6001\u66f4\u65b0\u6210\u529f "}

失败示例：
{"status":2,"info":" \u8ba2\u5355\u72b6\u6001\u66f4\u65b0\u5931\u8d25 "}

8.	通知来源校验
通过notify_id确认通知来自开发者平台
接口地址：https://passport.cocos.com/order/verify_notify
上传参数:
参数名	参数说明
notify_id	通知校验ID
app_key	第三方应用的app_key 
sign	数据签名

成功返回参数：
status	状态码
info	返回信息
data	返回数据

返回参数说明：
status	info	返回信息说明	data
1	true	notify_id验证正确	空
2	false	notify_id验证错误	空

成功示例：
{"status":1,"info":"true","data":""}

失败示例：
{"status":2,"info":" false","data":""}
9.	订单创建
本接口用于APP订单创建。
接口地址：https://passport.cocos.com/order/create
上传参数：
app_key	第三方应用的app_key 。
sign	数据签名。
order_id	订单ID号。数字或字母组成，最长50位。
user_id	购买用户的ID号，帐号必须为激活状态。
app_id	开发者的应用ID
product_name	产品名称。最长100位。
product_id	产品 ID。数字或字母，最长32位。
product_desc	产品描述。最长255位。
product_price	产品单价。正整数或小数，整数部分最长6位，小数点后最多2位。
buy_cnt	购买数量。正整数，最长3位。

成功示例：
{"status":1,"info":"\u8ba2\u5355\u521b\u5efa\u6210\u529f","data":" COCOS02000591691D05A32 "}

失败示例：
{"error":"invalid_grant","error_description":"\u7528\u6237\u5df2\u5b58\u5728","error_code":20501,"error_uri":""}
10.	订单状态更新（向开发者平台通知订单状态）
本接口用于通知订单发生变化。
接口地址：https://passport.cocos.com/order/update_status
上传参数：
app_key	第三方应用的app_key 
sign	数据签名
order_id	订单ID号
order_status	订单状态
order_status订单状态说明：
order_status	订单状态说明
2	已发货/购买成功
5	退款成功
8	订单取消成功/同意退款
9	订单取消失败/不同意退款

返回参数：
返回通用成功信息或错误信息

成功示例：
{"status":1,"info":" \u8ba2\u5355\u72b6\u6001\u66f4\u65b0\u6210\u529f ","data":""}

失败示例：
{"error":"invalid_grant","error_description":"\u7528\u6237\u5df2\u5b58\u5728","error_code":20502,"error_uri":""}
11.	JS API接口
JS API文件地址：https:// passport.cocos.com/static/js/api.js
用户在第三方应用中执行购买操作，第三方应用通知开发者平台用户需要支付的JS接口。调用此方法后，开发者平台将跳转到指定订单的支付页面。
方法：API.payOrder(order_id);
参数说明：
order_id	第三方订单号。
注：该接口用于本文档第9条，订单创建成功后，跳转至支付页面。
12.	通用成功信息
部分操作，操作成功后，接口会返回一个通用的操作成功信息，以便通知客户端，本次操作已完成，一般情况下无特别数据返回，个别情况下，会需要返回数据，这些数据在返回的data 键中，以数组形式返回。
返回参数：
status	固定值1（通知来源校验接口例外）
info	'操作成功'
data	''

例：
{"status":1,"info":"\u8ba2\u5355\u521b\u5efa\u6210\u529f","data":" COCOS02000591691D05A32 "}
13.	错误信息 
如下类似的（包含有任何error 数据的json对象，都表示服务端判断提示出错）：
"error"	"invalid_request",    //错误标识
"error_description"	"无效请求，参数类型或值错误。", //错误中文提示内容
"error_code"	20001,  //错误代码，java或其它客户端取值时注意，该值为 int 型，其它key通常都为string 型
"error_uri"	错误说明URL （暂未开放）


例：
{"error":"invalid_grant","error_description":"Token\u4e0d\u5b58\u5728\u6216\u5df2\u8fc7\u671f\u3002","error_code":20017,"error_uri":""}
以上json进行解析成为数组后为：
Array
(
    [error] => invalid_grant
    [error_description] => Token不存在或已过期。
    [error_code] => 20017
    [error_uri] => 
)

14.	错误代码列表
	API用户相关：
20001 => 'Uid参数为空';
20002 => '用户不存在';
20003 => '用户已存在';
20004 => '用户密码匹配失败';
20005 => '用户密码修改失败';
20006 => '用户帐号未激活。';
20007 => '用户名或密码错误。';
20008 => '帐号激活失败';
20009 => '帐号已经激活过了';
20010 => 'Email长度为6至60位';
20011 => 'Email格式错误';
20012 => '密码只能为数字、字母、半角标点符号';
20013 => '昵称长度为3至20位';
20014 => '帐号注册失败';
20015 => '密码长度为6到16位';
20016 => '密码修改失败';
20017 => '密码修改Token不存在或已过期';
20018 => '要修改的用户与Token中信息不匹配';
	API App相关：
20101 => App_id参数为空
20102 => 应用不存在
20103 => 该服务已经开通过了
20104 => 服务开通操作失败

	API 消息相关：
20201 => 标题为空
20202 => 内容为空
20203 => 输入文字太长，请确认不超过XX个字符
20204 => 输入文字太长，请确认不超过XX个字符
20205 => 消息推送失败

	API 系统相关：
20301 => 频繁请求，暂停使用服务一段时间
20302 => 签名验证失败
20303 => 参数错误
	Oauth授权相关：
20401 => 授权失败，令牌已过期。
20402 => 未知错误，无效请求。
20403 => 无效授权。
20404 => 授权许可类型不被授权服务器支持。
20405 => 无效授权，用户信息不存在！
20406 => 授权客户端不存在。	
20407 => 当前服务授权未开通或已被关闭。
20408 => 刷新令牌已过期或不存在。

	订单相关：
20501	订单号无效。
20502	订单状态无效。
20503	订单创建失败。
20504	订单状态更新失败。
20505	购买用户的ID无效。
20506	产品ID无效。
20507	产品名称无效。
20508	产品描述无效。
20509	产品单价无效。
20510	购买数量无效。
20511	APP ID无效

15.	获取用户信息 
本接口用于第三方应用向开发者平台请求获取当前登录用户的用户信息
接口地址：https://passport.cocos.com/user/info

上传参数：
access_token	用户访问令牌
sign	数据签名
app_key	第三方应用的app_key


返回数据（json）
uid	用户ID
type	用户类型（1：个人用户；2：企业开发者）
username	用户名
email	email

16.	获取App信息 
本接口供第三方使用，获取具体应用的详细信息
接口地址：https://passport.cocos.com/app/info
上传参数：
access_token	用户访问令牌
app_id	app_id
sign	数据签名

返回数据（json）：
app_id	613934525
app_secret	913f5fd3ebbf1c7df62453d74c97da23
app_name	游戏名称
app_version	游戏版本号
app_des	游戏描述
app_logo	https://cn.cocos.com/uploads/apps/400053/bf816cbddf7f0466c38db69a8348d419.jpg
app_platform	(1:ios,2andriod;)
app_package	andriod应用的包名
app_url	应用下载地址
c_time	1411393452
m_time	1411393626

17.	检测用户名是否注册
该接口用于判断用户是否注册，一般在用户注册之前使用。
接口地址：https://passport.cocos.com/oauth/is_register
上传参数：
username	用户名
sign	数据签名
app_key	第三方应用的app_key


返回参数：
返回通用成功信息或者失败信息

18.	用户注册
通过注册检测接口检测通过的用户名，可以提交注册请求。
接口地址：https://passport.cocos.com/oauth/register
上传参数：
email	6-60位长度的EMAIL格式字符串
password	英文字母、数字、标识符号
username	3-20位字符 中英文、下划线、数字
app_key	第三方应用的app_key
sign	数据签名

返回参数：
返回通用成功信息或者失败信息

19.	用户激活
本接口用于激活已经注册但尚无法登录的帐号。
接口地址：https://passport.cocos.com/oauth/activation
上传参数：
username	3-20位字符 中英文、下划线、数字
app_key	第三方应用的app_key
sign	数据签名

返回数据：
返回通用成功信息或者失败信息
20.	用户登录
已注册成功的用户，并且已通过邮箱认证或系统默认已通过邮箱认证的用户登录使用。
在access_token过期后，需要使用refresh_token 来获取新的access_token和 refresh_token，并重置有效期。refresh_token使用方法见：“刷新访问token”一节
接口地址：https://passport.cocos.com/oauth/token
上传参数：
grant_type	固定值“password”
password	英文字母、数字、标识符号
username	用户名或email默认为用户名，当含有@符号时，将会被当作email进行判断
app_key	第三方应用的app_key
sign	数据签名

成功返回参数：
access_token	访问令牌（有效期为从颁发开始往后计 expires_in 键值所表示的秒数）
expires_in	access_token有过期秒数
refresh_token	当access_token过期后，用来获取新的access_token和refresh_token
scope	basic（暂未使用，可忽略）

21.	用户修改密码
已登录成功的用户修改密码使用。
接口地址：https://passport.cocos.com/user/change_pwd
上传参数：
access_token	访问令牌
old_pwd	旧密码
new_pwd	新密码
sign	数据签名

返回参数：
通用成功信息或错误信息

22.	找回密码验证Token
本接口用于生成用户找回密码token。找回密码操作时，必须先请求本接口，然后再执行找回密码操作。该token通常情况下，需要客户端在给用户发送的验证邮件中发送，并在用户执行找回密码操作时回传。目前该值有效期为1800秒。
接口地址：https://passport.cocos.com/oauth/pwd_token
上传参数：
email	仅Email
app_key	第三方应用的app_key
sign	数据签名

返回参数：
返回通用成功信息或错误信息：
例：
{"status":1,"info":"Token \u6709\u6548\u671f\u4e3a1800\u79d2","data":{"token":"4f4f2319705585f5ea973527f4a5b873"}}
通用成功信息中 data值为数组，其中返回 array('token'=>token值) ，token键的值即为邮件验证中需要使用的token值，客户端需要使用该值给用户发邮件以便于验证客户端是否合法有效，具体流程由客户端来实现。同时在用户找回密码时，需要将该值回传给服务端。
23.	用户找回密码
本接口用于用户忘记密码后，找回密码使用，使用前，请确保已提前调用找回密码验证token，并已成功获取和保存token。Token仅能使用一次，在一次成功修改密码后失效，如果未成功修改密码则会保持其原有有效期
接口地址：https://passport.cocos.com/oauth/reset_pwd
上传参数：
access_token	访问令牌
password	英文字母、数字、标识符号
email	仅 Email
app_key	第三方应用的app_key
sign	数据签名

返回参数：
返回通用成功信息或错误信息

通用成功的信息data中，目前会返回只有一个键的数组array('email'=>email);
例：
{"status":1,"info":"\u5bc6\u7801\u4fee\u6539\u6210\u529f","data":{"email":"test@chukong.com"}}

24.	修改用户名
本接口用于多个系统整合后，提供一次机会，允许用户修改用户名(关于允许修改的判断是已修改标识为未修改或者用户名为空)。
接口地址：https://passport.cocos.com/oauth/username
上传参数：
username	仅能输入合法有效并唯一的用户名(中英文、数字、下划线)
original	原用户名
uid		平台用户ID
app_key	第三方应用的app_key
sign	数据签名

返回参数：
修改成功示例：
{"status":1,"info":"\u7528\u6237\u540d\u4fee\u6539\u6210\u529f","data":""}
错误结果示例：
{"error":"invalid_grant","error_description":"\u7528\u6237\u5df2\u5b58\u5728","error_code":20003,"error_uri":""}
25.	客户端用户访问WEB自动登录
本接口用于客户端已登录用户，访问开发者平台WEB页面时保持登录状态。
接口地址：https://passport.cocos.com/oauth/client_signin
上传参数：
client_id	cocos开发者平台分配的客户端ID
access_token	访问令牌
app_key	第三方应用的app_key
sign	数据签名

返回参数：
签名验证成功，且token有效，跳转至开发者平台首页;签名验证失败或者token无效，则跳转至登录页面。


