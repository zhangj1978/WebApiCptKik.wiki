- [ ] 八项体测数据评价及结果

###接口PSOT方法 api/evaluationresult

### 参数说明

| 参数        | 类型   |  描述  | 必填项|  
| --------   | -----:| :----: | :----:|
| userid| string| 用户输入的ID号  | 必填  |
| time| string| 用户体测时间  | 必填  |
| type| string| 体测项（共八项） ，如tsn | 必填  |

###Request  传入参数

{  
"userid":"2524001",  
"time":"1407",  
"type":"#type"  
}

###Response  返回参数值

{  
"color":"#00FF00",  
"result":"正常",  
"description":"良好"  
}