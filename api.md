#API

##1. NLog

```java
    public final class NLog
```

###1-1. property context [get]

```java
    /**
     * 获取设备上下文
     */
    public Context getContext()
```

###1-2. property startTime [get]

```java
    /**
     * 采集模块启动的时间
     */
    public Long getStartTime()
```

###1-3. property sessionTimeout [get|set]

```java
    /**
     * 设置session超时时间
     * @param context 上下文
     * @param value 超时时间，单位：秒，默认30
     */
    public static void setSessionTimeout(Context context, Integer value)
    /**
     * 设置session超时时间
     * @param value 超时时间，单位：秒，默认30
     */
    public void setSessionTimeout(Integer value)
    /**
     * 获取session超时时间
     * @param context 上下文
     * @return 返回session超时时间
     */
    public static Integer getSessionTimeout(Context context)
    /**
     * 获取session超时时间
     * @return 返回session超时时间，单位：秒
     */
    public Integer getSessionTimeout()
```

###1-4. timestamp() 

```java
    /**
     * 获取时间戳 
     * @return 返回差值
     */
    public Long timestamp() 
    /**
     * 获取时间戳 
     * @param context 上下文
     * @param now 当前时间
     * @return 返回差值
     */
    public static Long timestamp(Context context)
```

###1-5. property sessionId [get]

```java
    /**
     * 会话id, 当前时间毫秒36进制+随机数
     */
    public String getSessionId()
```

###1-5. property getSessionSeq [get]

```java
    /**
     * 当前第几次会话
     */
    public Integer getSessionSeq()
    public static Integer getSessionSeq(Context context) 
```

###1-7. property debug [get|set]

```java
    /**
     * 是否处于debug状态
     */
    public void setDebug(Boolean debug) 
    public static void setDebug(Context context, Boolean debug) 
    public Boolean getDebug() 
    public static Boolean getDebug(Context context)
```

###1-8. property randomSeed [get]

```java
    /**
     * 固定随机数，用于计算采样率
     */
    public static Double getRandomSeed()
```

###1-9. buildMap()

```java
    /**
     * 将参数数组转换成字典，为了简化调用方式
     * @param params 参数列表
     * @param offset 起始位置
     * @return 返回key-value集合
     */
    public static Map<String, Object> buildMap(Object[] params, Integer offset) 
    /**
     * 将参数数组转换成字典
     * @param params 参数列表
     * @return 返回key-value集合
     */
    public static Map<String, Object> buildMap(Object... params) 
```

###1-10. merge()

```java
    /**
     * 合并两个map
     * @param a map1
     * @param b map2
     * @return 返回合并后的map
     */
    public static Map<String, Object> merge(Map<String, Object> a, Map<String, Object> b)
```

###1-11. getInstance()

```java
    /**
     * 获取NLog实例
     * @param context 设备上下文
     */
    public static NLog getInstance(Context context)
```

###1-11. getTracker()

```java
    /**
     * 获取追踪器
     * @param name 追踪器名称
     */
    public NTracker getTracker(String name) 
    /**
     * 获取追踪器
     * @param context 上下文
     * @param name 追踪器名称
     */
    public static NTracker getTracker(Context context, String name)
```

###1-12. property onlywifi [get|set]

```java
    /**
     * 是否只在wifi网络情况下上报数据
     */
    public void setOnlywifi(Boolean value) 
    public static void setOnlywifi(Context context, Boolean value)
```

###1-13. cmd()

```java
    /**
     * 执行命令
     * @param cmd 命令，"<追踪器名>.<方法名>"
     * @param params 参数列表
     * @return 返回get命令结果
     */
    public Object cmd(String cmd, Object... params) 
    /**
     * 执行命令
     * @param context 设备上下文
     * @param cmd 命令，"<追踪器名>.<方法名>"
     * @param params 参数列表
     * @return 返回get命令结果
     */
    public static Object cmd(Context context, String cmd, Object... params) 
```

###1-14. property sendInterval [get|set]

```java
    /**
     * 重发数据的时间间隔
     */
    public void setSendInterval(Integer value)
    public static void setSendInterval(Context context, Integer value)
```

###1-15. property sendIntervalWifi [get|set]

```java
    /**
     * wifi环境下重发数据的时间间隔
     */
    public void setSendIntervalWifi(Integer value)
    public static void setSendIntervalWifi(Context context, Integer value)
```

###1-16. follow()

```java
    /**
     * Activity生命周期发生改变
     * @param context
     */
    public static void follow(Context context)
```

###1-17. report()
    
```java
    /**
     * 上报数据
     * @param trackerName 追踪器名称
     * @param fields 公共字段
     * @param data 上报数据
     */
    public void report(String trackerName, Map<String, Object> fields, Map<String, Object> data) 
```

###1-18. on()

```java
    /**
     * 绑定事件
     * @param eventName 事件名
     * @param callback 回调函数类
     */
    public void on(String eventName, EventListener callback)
    /**
     * 绑定事件
     * @param context 上下文
     * @param eventName 事件名
     * @param callback 回调函数类
     */
    public static void on(Context context, String eventName, EventListener callback)
```

###1-19. un()

```java
    /**
     * 注销事件绑定
     * @param eventName 事件名
     * @param callback 回调函数类
     */
    public void un(String eventName, EventListener callback)

    /**
     * 注销事件绑定
     * @param context 上下文
     * @param eventName 事件名
     * @param callback 回调函数类
     */
    public static void un(Context context, String eventName, EventListener callback)
```

###1-20. fire()

```java
    /**
     * 派发事件
     * @param eventName 事件名
     * @param params 参数列表
     */
    public void fire(String eventName, Object... params) 
    /**
     * 派发事件
     * @param context 上下文
     * @param eventName 事件名
     * @param params 参数列表
     */
    public static void fire(Context context, String eventName, Object... params)
```

###1-21. buildPost
    
```java
    /**
     * 获得post的数据，建值进行url编码
     * @param map 参数集合
     * @return 返回url参数字符串
     */
    public static String buildPost(Map<String, Object> map)
```