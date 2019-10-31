# 优惠互通
### 接口列表
1. /offer/publish/{openid}
_发布优惠_
* String token
* String what
* String accept
* String type
* String note
* BigDecimal paid

`http://localhost:8008/offer/publish/openid2?openid=openid100&token=token1openid2&paid=86&what=%E8%AF%95%E8%AF%95%E8%AF%95&type=bar&accept=drink,coffee&note=%E8%AF%95%E8%AF%95%E7%9C%8B`

`{"state":200,"msg":"msg","data":{"id":14,"createTime":"2019-10-31T07:48:35.430+0000","updateTime":"2019-10-31T07:48:35.430+0000","openid":"openid2","what":"试试试","type":"bar","accept":"drink,coffee","paid":86,"note":"试试看","status":"init"}}`


2. /offer/list/{openid}
_查询小优惠_
* String token

3. /offer/special/{openid}
_查询超级优惠_
* Long id
* String code
* String token

4. /offer/refer/{openid}
_商家A推荐_
* String type
* BigDecimal paid
* String token