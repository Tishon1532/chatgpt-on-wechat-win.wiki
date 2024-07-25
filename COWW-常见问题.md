## 1.[ERROR] you need to add the --collect-data=ntchat parameter
说明dat文件已经被杀软杀了，关闭安全软件和windows defender，然后重新pip3 install ntchat。或者将运行时将生成的dat加入安全软件的信任名单，重新移回生成的目录。

## 2.ModuleNotFoundError: No module named '***'
执行pip3 install -r requirements.txt，确认依赖均已安装。 执行pip3 install -r requirements-optional.txt，确认可选依赖均已安装，报错少什么依赖重新装什么。

## 3.AttributeError: module 'openai' has no attribute '***'
执行pip3 install -r requirements.txt，确认依赖均已满足版本要求。

## 4.Worker return exception: can only concatenate str (not "NoneType") to str ：reply_text = "@" + context["msg"].actual_user_nickname + "\n" + reply_text.strip()

没有获取到群成员的名字信息，请检查微信应用中群组成员是否加载正常。如果没加载出来，可以试试把微信登录、退出多来几遍，让联系人落库。（修改版本号和新登录环境易造成这种情况）

## 5.用这个项目会不会容易封号？
有人使用本项目已稳定使用1年没封过，也有人登上去几小时就被封，所以封不封看你怎么用。

## 6.这个项目跟CoW有什么区别？
CoW无法发送xml，没有唯一ID，易掉线，无法回复引用消息。本项目解决了这些问题。同时加了很多CoW不会添加的功能。

## 7.如何发送小程序，卡片链接等其他类型的xml内容？
查看plugins目录下lcard插件里的README.md

## 8.微信提示低版本，登录不了怎么办？
凉拌。

