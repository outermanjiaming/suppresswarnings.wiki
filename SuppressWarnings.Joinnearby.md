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

5. /offer/deal/{openid}

_选择兑换优惠_

* Long offerid
* Long id
* String code
* String openidA
* String openidD
* String what
* BigDecimal paid
* BigDecimal tip

6. /offer/mydeal/{openid}

_查询我的兑换券_

* String token

7. /offer/accept/{openid}

_商家D接受兑换优惠_

* Long id
* String token