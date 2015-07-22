- [ ] 运动处方

###接口PSOT方法 api/exerciseprescription

### 参数说明

| 参数        | 类型   |  描述  | 必填项|  
| --------   | -----:| :----: | :----:|
| userid| string| 用户输入的ID号  | 必填  |
| time| string| 用户体测时间  | 必填  |
| type| string| 请求标识0 代表 ydfa | 必填  |

###Request  参数

"usermodel":`{`    
"userid":"2524001" ,      
"time":"1407",     
"type":"ydfa"  
`}`     

###Response
## 返回值前面加# 是代表变量值是变化的。
##成功

"movement":`{`        
"zbhd":"进行5-10分钟徒手体操，充分活动腕部、腰部、颈部、肩部以及下肢各主要关节，可采用腕绕环、肩绕环、腰绕环、半蹲膝绕环等动作；健步走或慢跑5分钟。以感觉较轻松，心率加快，微微出汗，面色微红为宜" ,             
"llzd":    
`[`    
  `{`    
    "strength":"力量训练指导",     
    "url":"images/*.jpg",   
    "frequency":"2-4次/周",    
    "intensity":"30-55%最大力量",    
    "classnumber": "3-6组",    
    "intermittence":"20-60秒",  
    "number":"15-35次",  
    "images":`[`  
         `{`  
           "images/半蹲起.jpg",  
           "imgges/弹力带颈后臂屈伸.jpg",  
           "imgges/弹力带深蹲.jpg",  
           "imgges/弹力带站姿单臂反向飞鸟.jpg",  
           "imgges/弹力带站姿反向飞鸟.jpg"  
         `}`  
             `]`,   
    "titie":  
          `[`        
             `{`  
                "半蹲起",  
                "弹力带颈后臂屈伸",  
                "弹力带深蹲",  
                "弹力带站姿单臂反向飞鸟",  
                "弹力带站姿反向飞鸟"  
             `}`  
           `]`    
  `}`        
`]`,  
"xlfa":  
`[`  
  `{`  
     "heartguidance":"心肺功能锻炼指导",  
     "url":"images/*.jpg",  
     "exerciseitems":  
     `[`  
      `{`  
       "跑步",  
       "游泳",  
       "篮球"  
      `}`  
     `]`,  
     "movementtime":"20-40分钟；每周不少于3次",  
     "exerciseintensity":"#exerciseintensity",  
     "feeling":"心跳、呼吸加快，身上发热，有汗；
可以讲话，但不能唱歌；通过努力能够顺利完成。",  
     "tidyactivity":"进行5分钟步行或者慢跑，直到心率恢复到稳定阶段。
	发展关节柔韧性：在关节活动的最大角度处牵拉肌肉韧带，在酸胀的状态下持续半分钟到一分钟，然后活动一下关节，重复2-3次；包括颈、背、腰、下肢等部位。"   
  `}`  
`]`  
`}`     
