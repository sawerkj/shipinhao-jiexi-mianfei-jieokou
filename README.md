# 视频号解析免费接口

**免费的视频号视频解析接口 —— 通过视频号分享链接，解析出视频播放地址、封面图与标题。**

**Free WeChat Channels (视频号) video parser API** — resolve a share link into the video playback URL, cover image and title.

- 仓库名 / Repo: `shipinhao-jiexi-mianfei-jieokou`
- 接口 / Endpoint: `https://pan.hlywlkjj.cn/sph/index.php`

---

## 接口地址 | Endpoint

```
GET https://pan.hlywlkjj.cn/sph/index.php?sph=<视频号分享链接>
```

## 请求方式 | Request

- **方法 / Method**：`GET`
- **请求头 / Headers**：无需特殊请求头（No special headers required）
- **参数 / Parameters**：

| 参数 / Param | 必填 / Required | 说明 / Description |
|------|------|------|
| sph | 是 / Yes | 视频号分享链接，需要 URL 编码。例如 `https://weixin.qq.com/sph/AkfQOAEKAn`<br>WeChat Channels share link, URL-encoded. |

## 快速示例 | Quick Start

浏览器直接访问 / Open in browser:

```
https://pan.hlywlkjj.cn/sph/index.php?sph=https%3A%2F%2Fweixin.qq.com%2Fsph%2FAkfQOAEKAn
```

### JavaScript (fetch)

```js
const url = "https://pan.hlywlkjj.cn/sph/index.php";
const params = new URLSearchParams({
  sph: "https://weixin.qq.com/sph/AkfQOAEKAn"
});

const res = await fetch(`${url}?${params}`);
const data = await res.json();

console.log(data.quxanqa); // 视频标题 / title
console.log(data.adrisi);  // 视频播放地址 / video playback URL (video/mp4)
console.log(data.mukawa);  // 封面图地址 / cover image URL (image/jpg)
```

### Python

```python
import requests

url = "https://pan.hlywlkjj.cn/sph/index.php"
params = {"sph": "https://weixin.qq.com/sph/AkfQOAEKAn"}

data = requests.get(url, params=params).json()
print("标题 / title:", data["quxanqa"])
print("播放地址 / playback:", data["adrisi"])
print("封面 / cover:", data["mukawa"])
```

### cURL

```bash
curl "https://pan.hlywlkjj.cn/sph/index.php?sph=https%3A%2F%2Fweixin.qq.com%2Fsph%2FAkfQOAEKAn"
```

## 返回说明 | Response

返回 `application/json`，成功时（HTTP 200）字段如下 / Returns `application/json` on success (HTTP 200):

| 字段 / Field | 类型 / Type | 说明 / Description |
|------|------|------|
| adrisi | string | 视频播放地址（`video/mp4`，带时效 token）<br>Video playback URL (`video/mp4`, with time-limited token) |
| mukawa | string | 视频封面图地址（`image/jpg`）<br>Video cover image URL (`image/jpg`) |
| quxanqa | string | 视频标题 / 文案<br>Video title / caption |

返回示例（已截断）/ Example (truncated):

```json
{
  "adrisi": "https://finder.video.qq.com/251/20302/stodownload?encfilekey=...",
  "mukawa": "https://finder.video.qq.com/251/20304/stodownload?encfilekey=...&wxampicformat=503",
  "quxanqa": "#免费电影/维语配音/印度片/ ..."
}
```

## 注意事项 | Notes

- 本接口完全免费，仅供学习交流使用。 / This API is completely free, for learning and exchange only.
- 播放地址 / 封面图地址带有时效性 token，解析后请尽快使用。 / Playback and cover URLs carry time-limited tokens — use them as soon as possible after parsing.
- 请勿用于商业用途或任何侵犯他人权益的行为。 / Do not use for commercial purposes or any activity that infringes others' rights.
