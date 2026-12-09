---
locale: zh-CN
---
# EchoStack 图像生成

通过 New API 创建 EchoStack 异步图像生成任务。文生图与图生图使用同一接口，传入一张或多张参考图后按图生图处理。

## 渠道设置

1. 在 **任务插件** 中安装本插件。
2. 创建 **任务插件（61）** 类型渠道，并绑定 `EchoStack Image Generations`。
3. 填写 EchoStack 网关控制台显示的 Base URL 和密钥。
4. 启用需要对外提供的模型，并为每个模型设置 `image_count` 单价。

如果上游是另一台 New API 网关，渠道类型改为 **New API（60）**，填写该网关的地址和令牌。上游网关也需要安装本插件。

## 模型

| 模型 | 说明 |
| --- | --- |
| `ais-image-generations-test` | 测试模型，返回固定示例图片 |
| `62-gpt-image-2-sisr` | GPT Image 2，超分输出 |
| `62-gpt-image-2.5-flare-sisr` | GPT Image 2.5 Flare，超分输出 |
| `62-gpt-image-2.5-sunburst-sisr` | GPT Image 2.5 Sunburst，超分输出 |
| `62-gpt-image-2.6-flare-sisr` | GPT Image 2.6 Flare，超分输出 |
| `62-gpt-image-2.6-sunburst-sisr` | GPT Image 2.6 Sunburst，超分输出 |
| `68-gemini-nano-banana-2-as` | Gemini Nano Banana 2 |
| `68-gemini-nano-banana-pro-as` | Gemini Nano Banana Pro |
| `68-gemini-nano-banana-2.1-as` | Gemini Nano Banana 2.1 |
| `68-gemini-nano-banana-3-as` | Gemini Nano Banana 3 |
| `69-gpt-image-2-sisr` | GPT Image 2，超分输出 |
| `69-gpt-image-2.5-flare-sisr` | GPT Image 2.5 Flare，超分输出 |
| `69-gpt-image-2.5-sunburst-sisr` | GPT Image 2.5 Sunburst，超分输出 |
| `69-gpt-image-2.6-flare-sisr` | GPT Image 2.6 Flare，超分输出 |
| `69-gpt-image-2.6-sunburst-sisr` | GPT Image 2.6 Sunburst，超分输出 |
| `82-gemini-nano-banana-2-as` | Gemini Nano Banana 2 |
| `82-gemini-nano-banana-pro-as` | Gemini Nano Banana Pro |
| `82-gemini-nano-banana-2.1-as` | Gemini Nano Banana 2.1 |
| `82-gemini-nano-banana-3-as` | Gemini Nano Banana 3 |

模型 ID 中的数字前缀表示上游账号。不在列表中的模型会被插件拒绝。

## 接口

| 接口 | 用途 |
| --- | --- |
| `POST /ais-image-generations/v1/jobs` | 创建生成或编辑任务 |
| `GET /ais-image-generations/v1/jobs/{task_id}` | 查询任务状态和结果 |

先提交任务并保存返回的 `id`，再轮询查询接口，直到 `status` 为 `succeeded` 或 `failed`。建议每 5 到 10 秒查询一次。

## 请求参数

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `model` | 是 | 上表中的模型 ID |
| `prompt` | 是 | 画面描述或编辑指令 |
| `image` | 否 | 单张图片 URL 或 Base64 data URL |
| `images` | 否 | 图片 URL 或 Base64 data URL 数组 |
| `size` | 否 | 如 `1024x1024`、`1920x1080`、`auto`，上游可能映射到接近的尺寸 |
| `quality` | 否 | 如 `high`、`medium` |
| `output_format` | 否 | `png`、`jpeg`、`webp`、`gif`、`svg` |
| `background` | 否 | `transparent`、`opaque`、`auto` |
| `frame_count` | 否 | GIF 帧数，2 到 16，默认 `9` |
| `frame_duration_ms` | 否 | GIF 每帧延迟，单位毫秒，默认 `200` |
| `response_format` | 否 | 推荐 `url`，也是默认值 |
| `n` | 否 | 每个任务固定生成 1 张 |

`image` 或 `images` 中至少有一个非空值时按图生图处理。本地文件不能通过 `multipart/form-data` 上传，请先转换为可访问的 URL 或 Base64 data URL。

## 计费

`image_count` 表示任务实际生成的图片数量。请为每个启用的模型设置每张图片的价格。任务成功时按实际图片数量计费，任务失败时不产生图片用量。

## 示例

创建文生图任务：

    curl https://gateway.example.com/ais-image-generations/v1/jobs \
      -H "Authorization: Bearer sk-..." \
      -H "Content-Type: application/json" \
      -d '{"model": "68-gemini-nano-banana-3-as", "prompt": "薄雾笼罩的山谷，清晨日出", "size": "1024x1024"}'

创建图生图任务：

    curl https://gateway.example.com/ais-image-generations/v1/jobs \
      -H "Authorization: Bearer sk-..." \
      -H "Content-Type: application/json" \
      -d '{"model": "82-gemini-nano-banana-3-as", "prompt": "根据参考图生成水彩插画", "images": ["https://example.com/reference.png"]}'

查询任务：

    curl https://gateway.example.com/ais-image-generations/v1/jobs/task_0123456789abcdef \
      -H "Authorization: Bearer sk-..."

任务成功后在 `result.images[].url` 中返回图片地址。链接可能带有时效签名，需要长期保存的图片请及时下载。

## 限制

- 每个任务生成 1 张图片，`n` 为其他值时不会增加数量。
- 不支持 `operation` 字段，请改用 `image` 或 `images`。
- 参考图必须是可访问的公网 URL 或有效的 Base64 data URL。
- 图片地址必须使用 `http` 或 `https`。

## 客户接入文档

见：https://ais-docs.6os.net/archives/7/
