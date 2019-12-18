Welcome to the simplePHP wiki!

简单接口文档，返回值为json格式

登录
  
` url: api/login?username=xxx&passwd=xxx`  
` method:  GET`  
` params:`    
` username 必须 string 用户名`  
` passwd 必须 string 用户密码`  
` return:`  
` { "errNo":0, "errMsg":"", "result":"login success" }`  
` { "errNo":-1, "errMsg":"密码错误", "result":"" }`

获取列表

`url: api/getOrderLists`  
`method: GET`  
`params:`  
`    startTime 可选 long 起始时间（默认一周)`  
`    endTime 可选 long 结束时间（默认一周）`  
`    guest 可选 string 客户名 (默认为空）`  
`    tel 可选 string 客户电话 (默认为空）`  
`return:`  
    `{ "errNo":0,"errMsg":"","result": [`  
    `{ "id":1, "orderTime":"2019-12-04", "guest":"feng", "tel":"12324123", "address":"wenzhou", "totalPrice":1000 },`  
    `{ "id":2, "orderTime":"2019-12-03", "guest":"feng2", "tel":"12324123", "address":"wenzhou2", "totalPrice":1300 }`  
`]`  
`{ "errNo":-1,"errMsg":"获取列表出错","result":"" }`  


提交订单

`url: api/submit`  
`method: POST`  
`params:`  
    `address 必须 string 订单地址`  
    `guest 必须 string 客户姓名`  
    `tel 必须 string  客户电话`  
    `totalNumber 必须 int 实发数量`  
    `totalArea 必须 float 面积合计`  
    `totalPrice 必须 float 金额总计`  
    `detail 必须 array 详情格式如下`  
        `[  { "itemId":"1", "itemName":"黄太201", "width":"1.2,2.1,3,4", "totalWidth":10.12, "totalLength":20.3, "area":"100.2", "itemPrice": "10.32", "price":"123.23", "slottedNumber": 1, "slottedLength": 2.3, "slottedPrice":2.2, "slottedTotalPrice": 23.3, "totalPrice": 234.43},`  
           `{ "itemId":"2", "itemName":"黄太202", "width":"1.2,2.1,3.2,4", "totalWidth":10.12, "totalLength":20.3, "area":"100.2", "itemPrice": "10.32", "price":"123.23", "slottedNumber": 1, "slottedLength": 2.3, "slottedPrice":2.2, "slottedTotalPrice": 23.3, "totalPrice": 236.43} ]`  
`return:`  
`{ "errNo":0, "errMsg":"", "result":"提交成功" }`  
`{ "errNo":-1, "errMsg":"金额总计为空", "result":"" }`  
    

      
订单详情

`url: api/orderDetail`  
`method: Get`  
`params:`  
    `id` 必须  int 订单id` 
`return:` 
    `address`  
    `guest 必须 string 客户姓名`  
    `tel 必须 string  客户电话`  
    `totalNumber 必须 int 实发数量`  
    `totalArea 必须 float 面积合计`  
    `totalPrice 必须 float 金额总计`  
    `detail 必须 array 详情格式如下`  
        `[  { "itemId":"1", "itemName":"黄太201", "width":"1.2,2.1,3,4", "totalWidth":10.12, "totalLength":20.3, "area":"100.2", "itemPrice": "10.32", "price":"123.23", "slottedNumber": 1, "slottedLength": 2.3, "slottedPrice":2.2, "slottedTotalPrice": 23.3, "totalPrice": 234.43},`  
           `{ "itemId":"2", "itemName":"黄太202", "width":"1.2,2.1,3.2,4", "totalWidth":10.12, "totalLength":20.3, "area":"100.2", "itemPrice": "10.32", "price":"123.23", "slottedNumber": 1, "slottedLength": 2.3, "slottedPrice":2.2, "slottedTotalPrice": 23.3, "totalPrice": 236.43} ]`  
`return:`  
`{ "errNo":0, "errMsg":"", "result":'{
`"address":"xxxx",` 
`"guest":"xxxx",` 
`"tel":"xxxx",` 
`"totalNumber":2,` 
`"totalArea":2.23,` 
`"totalPrice":2.43,` 
`"detail": [` 
    `{ "itemId":"1", "itemName":"黄太201", "width":"1.2,2.1,3,4", "totalWidth":10.12, "totalLength":20.3, "area":"100.2", "itemPrice": "10.32", "price":"123.23", "slottedNumber": 1, "slottedLength": 2.3, "slottedPrice":2.2, "slottedTotalPrice": 23.3, "totalPrice": 234.43},`  
     { "itemId":"1", "itemName":"黄太202", "width":"1.2,2.1,3,4", "totalWidth":10.12, "totalLength":20.3, "area":"100.2", "itemPrice": "10.32", "price":"123.23", "slottedNumber": 1, "slottedLength": 2.3, "slottedPrice":2.2, "slottedTotalPrice": 23.3, "totalPrice": 234.43},` 
]`  
} }`   
    

      









