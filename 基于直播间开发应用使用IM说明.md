# 基于直播间开发应用使用IM说明

标签（空格分隔）： 直播间 IM使用

---
## 依赖直播间(zhibosdk)
###消息发送
#### 主播端
<font color="red">注意：</font>确保主播已经进入主播间
发送自定义消息
```java
ZBStreamingClient.getInstance().sendMessage(boolean isEnable, Object jsonstr, int customId) ;
//或者
ZBStreamingClient.getInstance().sendMessage(Message); 
```


#### 观众端
<font color="red">注意：</font>确保用户已经进入主播间
发送自定义消息
```java
ZBPlayClient.getInstance().sendMessage(boolean isEnable, Object jsonstr, int customId) ;
//或者
ZBPlayClient.getInstance().sendMessage(Message); 
```

### 消息的接收
可以直接依赖于直播间的消息接收器进行二次分发，直播间消息接收器位于`PublishCorePresenter`


---

## 直接依赖于IM(imsdk)

1. 确保用户已经登录 
```java
ZBIMClient.getInstance().login(IMConfig imConfig);
```
2. 确保用户加入了房间
```java
ZBIMClient.getInstance().joinConversation(int roomId, String pwd,int msgid);
```
3.确保IM在断线连上之后，需要重新加入房间
4.发送自定义消息
```java
ZBIMClient.getInstance().sendMessage(Message message);
```
5.接收消息
```java
        ZBIMClient.getInstance().addImMsgReceveListener(ImMsgReceveListener);
        ZBIMClient.getInstance().addImStatusListener(ImStatusListener);
        ZBIMClient.getInstance().addImTimeoutListener(ImTimeoutListener);
```



