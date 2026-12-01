# 夹夹乐 3D Demo

浏览器里直接玩的 3D 夹娃娃机演示。余额、其他玩家、交易所和拍卖都是模拟数据，存档只保存在访问者自己的浏览器里。

纯静态文件：`index.html` + `assets/`，由 GitHub Pages 提供。

素材：可换装角色、服装、发型、动作来自 Quaternius（CC0）；都市女生 / 机甲战士 / 仿生人为 Mixamo 角色；环境光来自 Poly Haven（CC0）；地砖贴图来自 ambientCG（CC0）。

## /kapsul/ — Kapsul 盲盒 Demo

`kapsul/index.html` 是单文件的盲盒平台演示（用户端 + 后台管理，顶部切换）。全部为模拟数据，存档只保存在访问者自己的浏览器里。商品照片来自 Unsplash。

## /drawlab/ — 开盒动画 Demo（5 种类型）

`drawlab/index.html` 是单文件的开盒动画演示：开箱、撕袋、扭蛋、翻牌、揭幕 5 种类型可切换，可选 1 / 3 / 5 / 10 个并预览不同稀有度。全部为模拟数据，商品照片来自 Unsplash。

## /unbox/ — 开盒动画 Demo（5 种开盒方式）

`unbox/index.html` 是单文件的开盒动画演示：开箱 / 撕袋 / 扭蛋 / 翻牌 / 揭幕，可选 1 / 3 / 5 / 10 个。没有滚轮和擦边效果，拆开即为真实奖品。全部为模拟数据，商品照片来自 Unsplash。

## /marble/ — 弹珠冲线 Marble Rush Demo

`marble/index.html` 是单文件的 3D 弹珠赛道演示：5 颗弹珠真实物理竞速，名次决定奖励，冠军再抽奖池。余额为模拟金，结算在浏览器本地；奖励表和回报率可在页面右上角“运营设置”里调整。

## /live/ — 直播间 Live Rooms Demo

`live/index.html` 是单文件的直播网站演示：观众端 HLS 播放（hls.js），直播间在线 / 离线自动检测；主播端点「开直播」可用摄像头（手机可切前后镜头）或屏幕，通过 WebRTC（WHIP）推流到 MediaMTX，也支持 OBS / 手机 App 的 RTMP 推流。Room 1–3 为公开测试流，Room 4–5 需要自己的 MediaMTX 服务器。
