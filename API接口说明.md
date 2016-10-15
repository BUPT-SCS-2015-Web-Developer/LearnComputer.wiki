# 用户登录

## 注册

`API/signup.php`用于注册，post方式接收

```
{
    "displayname":""
}
```

在用户输入完用户名后应当发送用户名，返回如下结果


```
{
    "result":"succeeded,failed"
}
```

## 登录

`API/signin.php`用于登录，post方式接受

```
{
    "displayname":""
}
```

返回如下结果

```
{
    "result":"succeeded,failed",
    "displayname":"",
    "UserID":""
}
```

## 注销

`API/logout.php`用于注销

返回如下结果

```
{
    "result":"succeeded"
}
```

# 获取学习进度

`API/getTime.php` 用于获取学习时间，用get方式接受内容

```
{
    "UserID":"",
    "MediaID":"",
    "ClassType":"word,excel,powerpoint,photoshop"
}
```

如果接收到UserID和MediaID则返回如下内容

```
{
    "result":"succeeded",
    "media":[
        {"MediaID":"","title":"","time":"","file":""}
    ]
}
```

如果接收UserID和ClassType则返回如下内容

```
{
    "result":"succeeded",
    "media":[
        {"MediaID":"", "title":"", "time":""}
    ]
}
```

如果未登录或者权限不够返回

```
{
    "result":"forbidden"
}
```

post方式提交时间

```
{
    "UserID":"",
    "MedieID":"",
    "time":"mm"
}
```

返回内容

```
{
    "result":"succeeded,forbidden"
}
```

# 最近学习内容

`API/recent.php`用于获取最近一次学习的内容，用GET方式接收内容

```
{
    "UserID":""
}
```


返回内容

```
{
    "LastWordID":"",
    "LastExcelID":"",
    "LastPowerpointID":"",
    "LastPhotoshopID":"",
    "LastID":""
}
```

更新最近一次学习的内容，用POST方式接受内容

```
{
    "UserID":"",
    "ClassType:"",
    "MediaID":""
}
```

返回内容

```
{
      "result":"succeeded,forbidden"
}

```


