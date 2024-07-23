## 1.[ERROR] you need to add the --collect-data=ntchat parameter
关闭安全软件和windows defender，或者将运行时将生成的dat加入安全软件的信任名单，然后重新pip3 install ntchat

## 2.ModuleNotFoundError: No module named '***'
执行pip3 install -r requirements.txt，确认依赖均已安装。 执行pip3 install -r requirements-optional.txt，确认可选依赖均已安装。

## 3.AttributeError: module 'openai' has no attribute '***'
执行pip3 install -r requirements.txt，确认依赖均已满足版本要求。

## 4.Worker return exception: can only concatenate str (not "NoneType") to str ，reply_text = "@" + context["msg"].actual_user_nickname + "\n" + reply_text.strip()

没有获取到群成员的名字信息，请检查微信应用中群组成员是否加载正常。如果没加载出来，可以试试把微信登录、退出多来几遍，让联系人落库。（修改版本号和新登录环境易造成这种情况，不建议修改版本号）
