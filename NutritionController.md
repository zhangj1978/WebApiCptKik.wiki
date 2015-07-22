- [ ] 营养处方

###接口PSOT方法 api/nutrition

### 参数说明

| 参数        | 类型   |  描述  | 必填项|  
| --------   | -----:| :----: | :----:|
| userid| string| 用户输入的ID号  | 必填  |
| time| string| 用户体测时间  | 必填  |
| type| string| 请求标识比如输入#type| 必填  |

###Request  参数

"usermodel":`{`    
"userid":"2524001" ,      
"time":"1407",     
"type":"yycf"  
`}`     

###Response
## 返回值前面加# 是代表变量值是变化的。
##成功

"nutritionmodel":`{`          
    "total":"2246千卡",  
    "food":  
          `[`  
             `{`  
                "meal":"早餐",  
                "heat":"646",  
                "foodtable":  
                           `[`  
                              `{`  
                                 "dishes":"小米粥",  
                                  "url":"http://imgges/35.jpg",  
                                  "component":"0.5小碗",  
                                  "weight":"150克"  
                              `}`,  
                               `{`  
                                 "dishes":"萝卜牛肉饭",  
                                  "url":"http://imgges/34.jpg",  
                                  "component":"1小碗",  
                                  "weight":"150克"  
                              `}`,  
                               `{`  
                                 "dishes":"煮鸡蛋白",  
                                  "url":"http://imgges/33.jpg",  
                                  "component":"1个",  
                                  "weight":"130克"  
                              `}`,  
                               `{`  
                                 "dishes":"酸奶",  
                                  "url":"http://imgges/32.jpg",  
                                  "component":"1杯",  
                                  "weight":"90克"  
                              `}`,  
                               `{`  
                                 "dishes":"花生仁",  
                                  "url":"http://imgges/31.jpg",  
                                  "component":"1把",  
                                  "weight":"10克"  
                              `}`,  
                                `{`  
                                 "dishes":"梨",  
                                  "url":"http://imgges/30.jpg",  
                                  "component":"0.5个",  
                                  "weight":"100克"  
                              `}`,  
                           `]`  
                 `}`,  
                 `{`  
                "meal":"午餐",  
                "heat":"863",  
                "foodtable":  
                           `[`  
                              `{`  
                                 "dishes":"金丝饼",  
                                  "url":"http://imgges/29.jpg",  
                                  "component":"2个",  
                                  "weight":"80克"  
                              `}`,  
                               `{`  
                                 "dishes":"山药(烝)",  
                                  "url":"http://imgges/28.jpg",  
                                  "component":"1根",  
                                  "weight":"400克"  
                              `}`,  
                               `{`  
                                 "dishes":"麻辣白菜",  
                                  "url":"http://imgges/27.jpg",  
                                  "component":"1勺",  
                                  "weight":"160克"  
                              `}`,  
                               `{`  
                                 "dishes":"冰爽苦瓜",  
                                  "url":"http://imgges/26.jpg",  
                                  "component":"1勺",  
                                  "weight":"160克"  
                              `}`,  
                               `{`  
                                 "dishes":"鼓汁平鱼",  
                                  "url":"http://imgges/25.jpg",  
                                  "component":"2块",  
                                  "weight":"40克"  
                              `}`,  
                                `{`  
                                 "dishes":"酸奶",  
                                  "url":"http://imgges/24.jpg",  
                                  "component":"1杯",  
                                  "weight":"90克"  
                              `}`,  
                                `{`  
                                 "dishes":"草莓",  
                                  "url":"http://imgges/23.jpg",  
                                  "component":"10个",  
                                  "weight":"250克"  
                              `}`  
                           `]`  
                 `}`,  
                   `{`  
                "meal":"晚餐",  
                "heat":"737",  
                "foodtable":  
                           `[`  
                              `{`  
                                 "dishes":"面包",  
                                  "url":"http://imgges/22.jpg",  
                                  "component":"2片",  
                                  "weight":"72克"  
                              `}`,  
                               `{`  
                                 "dishes":"焖豇豆",  
                                  "url":"http://imgges/21.jpg",  
                                  "component":"0.5勺",  
                                  "weight":"80克"  
                              `}`,  
                               `{`  
                                 "dishes":"烩豆腐丁",  
                                  "url":"http://imgges/20.jpg",  
                                  "component":"1勺",  
                                  "weight":"160克"  
                              `}`,  
                               `{`  
                                 "dishes":"豆鼓蒸鱼",  
                                  "url":"http://imgges/19.jpg",  
                                  "component":"1块",  
                                  "weight":"20克"  
                              `}`,  
                               `{`  
                                 "dishes":"牛奶",  
                                  "url":"http://imgges/18.jpg",  
                                  "component":"1杯",  
                                  "weight":"200克"  
                              `}`,  
                               `{`  
                                 "dishes":"苹果",  
                                  "url":"http://imgges/17.jpg",  
                                  "component":"1个",  
                                  "weight":"320克"  
                              `}`  
                           `]`  
                 `}`  
          `]`  
`}`       
