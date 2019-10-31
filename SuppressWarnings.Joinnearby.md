# 优惠互通
### 接口列表
1. /offer/publish/{openid}
* String token
* String what
* String accept
* String type
* String note

`http://localhost:8008/offer/publish/openid2?openid=openid100&token=token1openid2&paid=86&what=%E8%AF%95%E8%AF%95%E8%AF%95&type=bar&accept=drink,coffee&note=%E8%AF%95%E8%AF%95%E7%9C%8B`

`{"state":200,"msg":"msg","data":{"id":14,"createTime":"2019-10-31T07:48:35.430+0000","updateTime":"2019-10-31T07:48:35.430+0000","openid":"openid2","what":"试试试","type":"bar","accept":"drink,coffee","paid":86,"note":"试试看","status":"init"}}`