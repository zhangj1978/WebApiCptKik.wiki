- [ ] 身体机能状态展示

###接口PSOT方法 api/kikequipment 

### 参数说明

| 参数        | 类型   |  描述  | 必填项|  
| --------   | -----:| :----: | :----:|
| userid| string| 用户输入的ID号  | 必填  |
| time| string| 用户体测时间  | 必填  |
| type| string| 请求标识 0 代表 tsn 1 代表 tcf 2 代表 nzzf 3 代表 jz 4 代表 yz 5 代表 ph 6 代表 gmd 7 代表 ages 8 代表 dmyh | 必填  |

###Request  参数

"usermodel":`{`    
"userid":"2524001" ,      
"time":"1407",     
"type":"0"  
`}`     

###Response

##成功

"equipment":`{`        
"trating":"1" ,       
"score":"1",      
 "total":"5",        
"items":  
`[`  
  `{`  
    "name":"纵跳",  
    "percentage":"1",  
    "quantitative":"23.7",  
    "unit": "cm",  
    "score":"1"  
  `}`,  
  `{`  
    "name":"俯卧撑",  
    "percentage":"2",  
    "quantitative":"12",  
    "unit": "#unit",  
    "score":"2"  
  `}`  
`]`  
`}`   

