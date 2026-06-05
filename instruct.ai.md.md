帮我做一个 webapp。

# 定位
这是一个 AI Store。
就像 apple 的 app store 卖的是 app，AI Store 卖的自然是 AI。
AI Store 不像 remove.bg 那样只卖一种服务，而是多种 AI 工具。

# 核心特点
AI Store 的核心特点是按使用量收费，而不是像 ChatGPT 那样按月收费。

比如，擦除一张图片的背景，大概卖 0.01 元人民币。

# 向用户提供这些功能

目前仅用到阿里云的服务（百炼平台和视觉智能平台）。

### 人体分割
[official doc](https://help.aliyun.com/zh/viapi/developer-reference/api-q897dp)

### 高清人体分割
[official doc](https://help.aliyun.com/zh/viapi/developer-reference/api-high-definition-human-body-segmentation)

### 通用高清分割
[official doc](https://help.aliyun.com/zh/viapi/developer-reference/api-universal-hd-split)

### 图像超分
[official doc](https://help.aliyun.com/zh/viapi/developer-reference/api-px24vm)

### 证件照
要求用户提供一张普通、表情严肃的照片，加上适当的 prompt，调用阿里云百炼平台的图像生成接口，最终为用户生成证件照。 

[official doc](https://bailian.console.aliyun.com/cn-beijing/?tab=api#/api/?type=model&url=2976416)

### 擦除背景人物
用户在景区拍照时，可能有很多人乱入。

调用百炼平台的图像生成接口，帮用户擦除背景里的路人。

[official doc](https://bailian.console.aliyun.com/cn-beijing/?tab=api#/api/?type=model&url=2976416)

## 示例代码
### 文件在本地
``` js
const ImagesegClient = require('@alicloud/imageseg20191230')
const fs = require('fs')

let segmentBodyAdvanceRequest = new ImagesegClient.SegmentBodyAdvanceRequest()
const fileStream = fs.createReadStream('/tmp/SegmentBody1.png')
segmentBodyAdvanceRequest.imageURLObject = fileStream
let runtime = new TeaUtil.RuntimeOptions({})
client.segmentBodyAdvance(segmentBodyAdvanceRequest, runtime)
```


# 登录
仅提供一种登录方式：微信登录

# 支付

仅提供一种付费方式：支付宝支付

## 产品定价

你可以查阅阿里云的定价文档，获知每次 api 调用的成本。
如果成本小于 0.1 元（人民币，以下省略），则按成本价向用户收费；
否则，按成本价的 150% 向用户收费（如果一次调用的价格是 0.2 元，则向用户收取 0.3 元）。

## 先用后付和余额支付

#### 余额支付
用户可以先充值余额，然后用余额支付。
充值余额时，用户可以自由输入充值金额；
同时提供 0.1 元、0.5 元 等快捷选项。

#### 先用后付
用户可以先完整使用产品，后付费。
有未付费的订单的用户，不可使用任何“收费功能”（目前好像没有免费功能）。
用户打开各功能页面时，检查有无“未付费订单”，如果有，提示先结算上个订单。

但是，有的产品价格很低，会小于 0.1 元。
此时会先收取 0.1 元，剩余的金额充值到余额。


## 新用户注册“体验余额”

新用户都有 0.1 元的体验余额。


# 其他要求

+ 适配多种尺寸的屏幕
+ 凡需要照片的接口，都直接上传（官方文档说是临时的 OSS），而不是先上传至自己的 OSS，[参考](#文件在本地)
+ 阿里云的不同的接口一般都有不同的调用频率限制（如 2qps，即每秒 2 个请求），请查阅官方文档
+ 在各个具体的功能页面，向用户展示：
  + 成本价格（非成本价向用户出售的，要特别标注）
  + 调用的服务、模型名称 
