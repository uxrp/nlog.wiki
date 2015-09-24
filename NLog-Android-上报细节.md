# NLog Android 上报细节

## NLog 配置信息：

![图片](http://bos.nj.bpc.baidu.com/v1/agroup/3899848681f3bb3455a312f6da6c0cc07e64c7c7)

## 上传周期

* NLog 的有一个计时器，每分钟会心跳一次；
* 心跳主要作用是 **扫描缓存目录是否存在未提交的日志，并尝试提交**
* 默认非 Wifi 环境发送间隔是 2 分钟，Wifi 环境是 1 分钟。

心跳逻辑

![image](https://cloud.githubusercontent.com/assets/536587/10064176/4fb999fc-62a8-11e5-9813-b69f873efec7.png)

## 缓存机制

缓存的内容包括：

+ 云端配置信息，用于控制上报策略
+ 当前 APP 版本号，可以检查应用是否出现升级
+ 未发送的日志文件，多份

### 日志文件名命名方式

`_nlog_[version]_[itemname].dat, itemname => [name].[md5(head)]`
如：`_nlog_0_hhhhhhhhhhhhhhhhhhhhhhhhhhhhhhh.dat`

### 日志文件分为两种：

* 被锁定的文件，内容不会再有变化
* 未锁定的文件，内容会追加

文件被锁定以后，会修改为
如：`_nlog_0_hhhhhhhhhhhhhhhhhhhhhhhhhhhhhhh.locked`

**这样设计是避免向服务器发送重复的数据**

### 缓存路径

```java
rootDir = NLog.getContext().getFilesDir() + File.separator
                + "_nlog_cache";
ruleFilename = rootDir + File.separator + "rules.dat";
versionFilename = rootDir + File.separator + "version.dat";
cacheFileFormat = rootDir + File.separator + "_nlog_%s_%s.dat";
```

### 缓存流程

![image](https://cloud.githubusercontent.com/assets/536587/10064165/392d3df6-62a8-11e5-9a46-77538a37f0e4.png)

## 同步机制

### 上报流程

![image](https://cloud.githubusercontent.com/assets/536587/10064207/a3ca8844-62a8-11e5-94ba-aaada65976cf.png)

## 参考文档

+ https://github.com/uxrp/nlog/wiki/design
+ [核心代码](https://github.com/uxrp/nlog/blob/master/android/src/com/baidu/common/nlog/NStorage.java)