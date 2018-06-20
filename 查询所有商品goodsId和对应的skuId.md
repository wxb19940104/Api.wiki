### 接口说明：
查询所有商品的goodsId和对应的skuId,接口地址：queryAllGoodsIdAndSkuId

### 请求参数：
| 参数名称  | 参数类型 | 是否必须 | 描述                | 备注 |
| --------- | -------- | -------- | ------------------- | ---- |
| appKey    | String   | Y        | 蓝喜分发的appKey    |      |
| channelId | String   | Y        | 蓝喜分发的channelId |      |
| sign      | String   | Y        | 签名                |      |

### 正常响应示例
{

  "goodsInfos": [

    {

      "goodsId": "1040000",           -- goodsId

      "skuIdList": [

        "1042001"                     --skuId

      ],

      "supplyChannel": "10002",       --供应商编号

      "supplyName": "网易严选"         --供应商名称

    }

  ],

  "recCode": 200,                     --返回状态码 

  "recMsg": "成功"                     --信息描述

}

### 异常响应示例：
{

  "recCode": -101,

  "recMsg": "参数缺失"

}