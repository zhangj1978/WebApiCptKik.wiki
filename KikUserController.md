##目录
- [ ] 判断用户openid是否绑定会员ID
- [ ] 验证手机号和会员编号是否匹配，如果匹配、验证是否绑定openid是否绑定，会员ID如果没绑定进行绑定。
- [ ] 解除openid与会员ID的绑定。
- [ ] 验证手机号和会员号是否匹配，来判断客户端是否发短信消息。

###接口PSOT方法 api/kikuser/user   

### 参数说明

| 参数        | 类型   |  描述  | 必填项|  
| --------   | -----:| :----: | :----:|
| openid| string| 微信用户标识  | 必填  |  

###Request  

"useropenid":  
       `{`   
            "openid":"#openid"  
       `}`  

###Response

"memberhistory":`{`  
"status":"1" ,  
"userId":"2524001",  
 `"history": [`    
      "2013-07-20",  
      "2014-07-20",  
      "2015-07-20"   
            `]` ，  
"phonenumber":"13840560897"   
`}`      

###接口PSOT方法 api/kikuser 

### 参数说明

| 参数        | 类型   |  描述  | 必填项|  
| --------   | -----:| :----: | :----:|
| userid| string| 用户输入的ID号  | 必填  |
| phonenumber| string| 用户输入的手机号  | 必填  |
| openid| string| 微信用户唯一标识  | 必填  |

###Request  参数

 "usermodel"：`{`  
"userid":"2524001" ,    
"phonenumber":"13840560891",   
"openid":#openid     
`}`   

###Response

##成功
"returnvalue"：  
`{`  
"res":"1"  
`}`  

##失败

`{`  
"msg":"失败原因"  
`}` 

###接口PSOT方法 api/kikuser/unpinless

### 参数说明

| 参数        | 类型   |  描述  | 必填项|  
| --------   | -----:| :----: | :----:|
| openid| string| 微信用户标识  | 必填  | 

###Request  

"useropenid":    
       `{`   
            "openid":"#openid"    
       `}`  
  
###Response

##成功
"returnvalue"： 
`{`  
"res":"1" 
`}`  

##失败

`{`  
"msg":"解绑失败原因"  
`}` 

###接口PSOT方法 api/kikuser/sms

### 参数说明

| 参数        | 类型   |  描述  | 必填项|  
| --------   | -----:| :----: | :----:|
| userid| string| 用户会员号  | 必填  | 
| phonenumber| string| 用户手机号  | 必填  | 

###Request  

"usermodel":    
       `{`   
            "userid":"2450012",  
            "phonenumber":"13845067763"    
       `}`  
  
###Response

##成功
"returnvalue"   
`{`    
"res":"1"   
`}`    

##失败

`{`  
"msg":"0"    
`}` 