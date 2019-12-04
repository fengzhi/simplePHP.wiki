Welcome to the simplePHP wiki!

简单接口文档，返回值为json格式

登录
  
` url: index.php?s=index/login&username=xxx&passwd=xxx`  
` method:  GET`  
` params:`    
` username 必须 string 用户名`  
` passwd 必须 string 用户密码`  
` return:`  
` {"errNo":0,"errMsg":"","result":"login success"}`  

获取列表

`url: index.php?s=index/getOrderLists`  
`method: GET`  
`params:`  
`    startTime 可选 long 起始时间（默认一周)`  
`    endTime 可选 long 结束时间（默认一周）`  
`    guest 可选 string 客户名 (默认为空）`  
`    tel 可选 string 客户电话 (默认为空）`  
`return:`  
    `{"errNo":0,"errMsg":"","result": [`  
    `{ "id":1, "orderTime":"2019-12-04", "guest":"feng", "tel":"12324123", "address":"wenzhou", "totalPrice":1000 },`  
    `{ "id":2, "orderTime":"2019-12-03", "guest":"feng2", "tel":"12324123", "address":"wenzhou2", "totalPrice":1300 }`  
`]`  








