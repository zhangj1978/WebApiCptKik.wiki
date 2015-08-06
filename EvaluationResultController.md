- [ ] 八项体测数据评价及结果

###接口PSOT方法 api/evaluationresult

### 参数说明

| 参数        | 类型   |  描述  | 必填项|  
| --------   | -----:| :----: | :----:|
| userid| string| 用户输入的ID号  | 必填  |
| time| string| 用户体测时间  | 必填  |
| type| string| 请求标识 0 代表 tsn 1 代表 tcf 2 代表 nzzf 3 代表 jz 4 代表 ph 5 代表 gmd 6 代表 ages 7 代表 dmyh 8 代表 all | 必填  |

###Request  传入参数

"usermodel":`{`    
"userid":"2524001",  
"time":"2015-07-20",  
"type":"1"  
`}`  

###Response  返回参数值
"evaluationresultModel":
`{`  
"color":"g",  
"result":`[`  
"您的颈椎前后活动度受限",    
"您的颈椎左右侧向弯曲度受限",  
   `]`    
"description":"体魄非常好"    
`}`  