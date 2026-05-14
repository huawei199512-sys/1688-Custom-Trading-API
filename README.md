# 1688-Custom-Trading-API
1688 Custom Trading API
中文 / Chinese
1688定制交易 API
1688.custom 定制交易接口，区别于普通采集API。支持真实交易链路，模拟真人买家操作，实现自动下单、免密付款、订单查询、撤单、地址解析。适用于无货源店群、企业采购、ERP系统、跨境备货自动化开发。
核心功能
- ✅ 地址编码解析、读取已保存收货地址
- ✅ 跨店铺创建采购订单、订单价格预览校验
- ✅ 免密自动扣款、无需人工支付
- ✅ 获取订单列表、订单详情、交易状态
- ✅ 未付款订单一键撤销、取消交易
接口信息
- 请求方式：GET / POST
- 统一网关：https://api-gw.onebound.cn/1688/custom
- 必传参数：key、secret、method（接口方法名）
- 调用方式：统一地址，method区分不同交易功能
- 授权要求：必须绑定1688店铺授权（每月刷新权限）
Python 极简封装示例
import requests

API_KEY = "your_api_key"
API_SECRET = "your_api_secret"
BASE_URL = "https://api-gw.onebound.cn/1688/custom"

def trade_api(method, o_args):
    params = {
        "key": API_KEY,
        "secret": API_SECRET,
        "method": method,
        "_o_args": str(o_args)
    }
    return requests.get(BASE_URL, params=params).json()

# 1.地址解析
# trade_api("com.alibaba.trade/alibaba.trade.addresscode.parse",{"addressInfo":"广东省中山市"})

# 2.创建订单
# trade_api("com.alibaba.trade/alibaba.trade.createCrossOrder",{})

# 3.免密扣款
# trade_api("com.alibaba.trade/alibaba.trade.pay.protocolPay.preparePay",{})
简易返回示例
{
  "success": 1,
  "error_code": "0000",
  "msg": "success",
  "data": {
    "orderId": "221756689966",
    "payStatus": "unpay",
    "createTime": "2026-05-14 10:20:00"
  }
}
适用业务场景
- 无货源店群：自动补货、自动代拍、减少人工
- 企业采购：批量进货、自动留存采购单据
- 跨境电商：批量下单转运至中转仓
- 自研ERP：打通采购、财务、物流交易链路
---
English
1688 Custom Trading API
The 1688 custom transaction API supports real trading behavior. Simulate real buyer operations: order creation, automatic payment, order inquiry and order cancellation. Suitable for dropshipping, enterprise procurement, ERP system and cross-border automation.
Core Features
- Address parsing & receiver address query
- Cross-store order creation & price preview
- Password-free automatic payment
- Order list & transaction status query
- One-click order cancellation for unpaid orders
API Information
- Method: GET / POST
- Endpoint: https://api-gw.onebound.cn/1688/custom
- Required: key, secret, method
- Authorization: 1688 shop authorization required
Common Error Code
- 0000 Success
- 2000 No data
- 4003 Param error
- 4005 Unauthorized (expired)
- 4016 Insufficient balance
---
💡 GitHub Community Notice
- Pure technical sharing for developers, no commercial spam.
- Comply with GitHub Community Guidelines.
- For technical discussion, welcome to open Issue ⭐ Star & Fork.
