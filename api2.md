#API

##1. NLog

```java
    public final class NLog
```

###1-1. getContext()

```java
    /**
     * 获取设备上下文
     */
    public Context getContext()
```

###1-2. getStartTime()

```java
    /**
     * 采集模块启动的时间
     */
    public Long getStartTime()
```

###1-3. getSessionTimeout()

```java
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

###1-4. setSessionTimeout()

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
```