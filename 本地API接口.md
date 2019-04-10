# 本地API
本地API在矿机上提供本地对挖矿系统的管理支持

## 读取帐户信息
>维护人员：**CSDCFund**  
>创建时间：2018-09-06
### 接口简介
从矿机上获取帐户信息


### 接口详情

#### 请求地址
/api/v1/account

#### 请求类型
GET

#### 请求参数
无

#### 返回正确JSON示例
```javascript
{
    "state": {
        "code": 10000,
        "msg": "ok"
    },
    "account": hexInfoOfAccount
  }
}
```
#### 返回错误JSON示例
```javascript
{
    "state": {
        "code": 20000
        "msg": "其他错误"
    }
}
```

#### 备注说明
返回的account是一个通过密码加密的帐户信息数据，本地需要使用密码解密后才能获得实际的内容

#### 修改日志
无

## 设置帐户信息
>维护人员：**CSDCFund**  
>创建时间：2018-09-06
### 接口简介
从设置矿机的帐户信息，这个一般来说只有在原来的矿机停用了，开了新的矿机的情况下才会使用


### 接口详情

#### 请求地址
/api/v1/account

#### 请求类型
POST

#### 请求参数
BODY 内容
```javascript
{

    "account": hexInfoOfAccount

}
```
#### 返回正确JSON示例
```javascript
{
    "state": {
        "code": 10000,
        "msg": "ok"
    }
  }
}
```
#### 返回错误JSON示例
```javascript
{
    "state": {
        "code": 20000
        "msg": "其他错误"
    }
}
```

#### 备注说明
传输过程中，如果原来有密码，密码需要一致


#### 修改日志
无


## 设置/更新密码
>维护人员：**CSDCFund**  
>创建时间：2018-09-06
### 接口简介
设置传输/恢复帐号的密码


### 接口详情

#### 请求地址
/api/v1/password

#### 请求类型
POST

#### Body内容
| 字段名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| oldpwd | 旧密码(20) | 否 | 原来的密码 | - | “abcd1232@1234” |
| newpwd | 新密码 | 是 | 新设置的密码  | - | “abcd1232@1234” |


#### 返回正确JSON示例
```javascript
{
   "state": {
       "code": 10000,
       "msg": "ok"
   }
}
```
#### 返回错误JSON示例
```javascript
{
   "state": {
       "code": 10601
       "msg": "旧密码不正确"
   }
}
```

#### 备注说明
10601 旧密码不正确

10602 新密码太简单

#### 修改日志
-


## 获取状态
>维护人员：**CSDCFund**  
>创建时间：2018-09-06
### 接口简介
向矿机提交配置文件


### 接口详情

#### 请求地址
/api/v1/stats

#### 请求类型
GET

#### Body内容


#### 返回正确JSON示例
```javascript
{
   "state": {
       "code": 10000,
       "msg": "ok"
   },
   "data":{
     "cpu":"75%"
     "memory":{
       "usage":"25%",
       "total":"2998M"
     },
     "network":{
       "inbound":"222k/s",
       "oubound":"322k/s"
     }

     "disk":{
       "usage":"45%"
       "total":"1897G"
     }
   }
}
```
#### 返回错误JSON示例
```javascript
{
   "state": {
       "code": 20000
       "msg": "其他错误"
   }
}
```

#### 备注说明


#### 修改日志
-



## 获取配置
>维护人员：**CSDCFund**  
>创建时间：2018-09-06
### 接口简介
获取矿机的关键配置信息


### 接口详情

#### 请求地址
/api/v1/config

#### 请求类型
GET

#### Body内容


#### 返回正确JSON示例
```javascript
{
   "state": {
       "code": 10000,
       "msg": "ok"
   },
   "data":{
     "maxsize":"1222G",
     "extip":"1.2.3.4",
     "port": "8088"
   }
}
```
#### 返回错误JSON示例
```javascript
{
   "state": {
       "code": 10000
       "msg": "ok"
   }
}
```

#### 备注说明


#### 修改日志
-


## 获取状态
>维护人员：**CSDCFund**  
>创建时间：2018-09-06
### 接口简介
获取矿机当前的工作状态


### 接口详情

#### 请求地址
/api/v1/stats

#### 请求类型
POST

#### Body内容
```javascript
{
   "password":"xxxxx",   //密码，只有密码验证成功，配置才会被更新
   "data":{
     "maxsize":"1222G",
     "extip":"1.2.3.4",
     "port": "8088"
   }

}
```

#### 返回正确JSON示例
```javascript
{
   "state": {
       "code": 10000
       "msg": "ok"
   }
}
```
#### 返回错误JSON示例
```javascript
{
   "state": {
       "code": 20000
       "msg": "其他错误"
   }
}
```

#### 备注说明


#### 修改日志
-
