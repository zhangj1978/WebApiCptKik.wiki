- [ ] 用户体测数据排列评级

###接口PSOT方法 api/bodytestrating 

### 参数说明

| 参数        | 类型   |  描述  | 必填项|  
| --------   | -----:| :----: | :----:|
| userid| string| 用户输入的ID号  | 必填  |
| time| string| 用户体测时间  | 必填  |
| type| string| 请求标识比如输入all  | 必填  |

###Request  参数

"usermodel":`{`    
"userid":"2524001" ,      
"time":"1407",     
"type":"all"  
`}`     

###Response

##成功

"bodytes":`{`    
"trating":"1" ,   
"percent":"70%",  
 "status":  
`[`  
   `{`  
     "name" ="tsn",  
     "trating" ="1",  
     "color" = "FFFFF",  
     "description" ="您打败了多少#个用户"  
   `}`,  
   `{`  
     "name" ="tcf",  
     "trating" ="1",  
     "color" = "FFFFF",  
     "description" ="您打败了多少#个用户"  
   `}`  
`]`   
`}`    