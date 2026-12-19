# 每日蒸馏记录

## 2026-09-30

### 执行状态
- **状态**: ✅ 成功（接口缓存刷新，捕获 2 个新视频，双模块蒸馏）
- **目标账号**: 柳碧青讲文学
- **抓取备注**: 首次请求即成功（未遇 403）

### 视频获取
- **工具**: `dy_fetch_latest.py 5`
- **结果**: ✅ ok, count=5, has_more=1, newest_date=2026-09-22, lag_days=8
- **接口缓存刷新**: newest_date 2026-09-20 → 2026-09-22，max_cursor 1789396877000 → 1789600653000
- **新视频**:
  1. **「如何写好散文的细节？」** (aweme_id: 7687848020877319259)
     - 日期: 2026-09-21 | 时长: 8分20秒 | 点赞: 147 | 评论: 21
     - ✅ **新视频**｜主题: 散文细节选择——细节不是越多越好，是要会选
  2. **「90% 的新手写散文，都犯了一个致命错误。」** (aweme_id: 7688306657004137710)
     - 日期: 2026-09-22 | 时长: 9分59秒 | 点赞: 115 | 评论: 11
     - ✅ **新视频**｜主题: 散文致命错误——没有主线，形散神也散
- **已蒸馏（跳过）**:
  - 7687389612150845106 (09-20) → C4 好好说话
  - 7686661275137395302 (09-18) → E18 回头改旧作
  - 7686276272040752026 (09-17) → E17 五步写诗法

### Skill 更新
- **基础版本**: v30 好好说话版（2026-09-27，60,712 字节，source_videos: 68）
- **本次操作**: 增量 → v31「2026-09-30」（62,547 字节，+1,835 字节，source_videos: 70）
- **新增内容**:
  - **C5. 如何写好散文的细节——细节不是越多越好，是要会选**（插 C4 后、E 前）：
    - 核心：好细节 ≠ 写得多，= 写得准
    - 三原则：服务主题／一个写透>十个一笔带过／要有"人味"（私人记忆非公共库存）
    - 细节筛选三问：删了缺什么／公共还是私人／读者看见还是略过
    - 好细节三标准：看得见／只有你能写出来／读完留在脑子里
    - 与 H 互补（H 怎么写，C5 选什么）；呼应 C4（细节=好好说话的具体表现）
  - **C6. 90% 新手写散文的致命错误——没有主线，写到哪算哪**（插 C5 后、E 前）：
    - 核心：致命错误 = 没有主线，"形散神也散"
    - 三表现：想到哪写到哪／什么都想写／有细节无连接
    - 修正：动笔前一句话回答「这篇文章要说什么」= 主线
    - 主线检验法：每段问「在为主线做什么」，答不上来就删
    - 主线 ≠ 主题（主题宽，主线窄到一句话）
    - 与 J 互补（J 讲诗的暗线，C6 讲散文的主线）；是 C 流水账的根因诊断

### 版本演进
v1→...→v29回头改旧作(09-25)→v30好好说话(09-27)→ **v31细节选择+散文主线(09-30)**

## 2026-11-15

### 执行状态
- **状态**: ⏸️ 跳过（抖音抓取被 Argus 风控拦截，环境出口 IP 返回空响应）
- **目标账号**: 柳碧青讲文学 (sec_uid: MS4wLjABAAAAYZmuPkbTTK4zfHScooI-WCr7FQ7O2L5O7Asyl8GcU7Y)
- **抓取备注**: `dy_fetch_latest.py 2` 经 2 个端点 × 5 次重试（间隔 3/6/9/12 秒）全部返回 HTTP 200 空响应（静默拦截），判定为 Argus 风控；诊断 curl 同样 http_code=200 size=0 佐证。
- **说明**: 未误报为「无新视频」；仅为出口 IP 被拦截，作者 7 天缓存内是否有新视频不可见。
- **动作**: 不进行蒸馏，不改动 SKILL.md / latest-transcripts.md；仅追加本跳过记录。

### 版本演进
（本次无更新，维持 v31 细节选择+散文主线，2026-09-30）


## 2026-12-12

### 执行状态
- **状态**: ⏸️ 跳过（抖音抓取被 Argus 风控拦截，环境出口 IP）
- **目标账号**: 柳碧青讲文学 (sec_uid: MS4wLjABAAAAYZmuPkbTTK4zfHScooI-WCr7FQ7O2L5O7Asyl8GcU7Y)
- **抓取备注**: 本次沙箱环境重置，任务指定的 `dyvenv` 与 `dy_fetch_latest.py` 不存在；改用兜底抓取：
  - `www.douyin.com/aweme/v1/web/aweme/post/` 经 4 次重试（间隔 3/6/9/12 秒）全部 HTTP 403 `Blocked by ArgusSecurityPlugin Uifid Not Found`
  - `www.iesdouyin.com/web/api/v2/aweme/post/` 返回 HTTP 200 但响应体为空（静默拦截）
  - 无头浏览器携带完整签名（uifid/a_bogus/verifyFp）加载用户主页成功，但视频列表 API 响应仍为空
  - 用户资料接口 `user/info` 正常，确认账号归属无误
- **说明**: 未误报为「无新视频」；仅为出口 IP 被风控拦截，作者缓存期内是否有新视频不可见。
- **动作**: 不进行蒸馏，不改动 SKILL.md / latest-transcripts.md；仅追加本跳过记录。

### 版本演进
（本次无更新，维持 v31 细节选择+散文主线，2026-09-30）


## 2026-12-13

### 执行状态
- **状态**: ⏸️ 跳过（抖音抓取被 Argus 风控拦截，环境出口 IP）
- **目标账号**: 柳碧青讲文学 (sec_uid: MS4wLjABAAAAYZmuPkbTTK4zfHScooI-WCr7FQ7O2L5O7Asyl8GcU7Y)
- **抓取备注**: 本次沙箱环境重置，任务指定的 `dyvenv` 与 `dy_fetch_latest.py` 不存在；改用兜底抓取：
  - `www.douyin.com/aweme/v1/web/aweme/post/` 经 5 次重试（间隔 3/6/9/12 秒）全部 HTTP 403 `Blocked by ArgusSecurityPlugin Uifid Not Found`
  - `www.iesdouyin.com/web/api/v2/aweme/post/` 返回 HTTP 200 但响应体为空（静默拦截）
- **说明**: 未误报为「无新视频」；仅为出口 IP 被风控拦截，作者缓存期内是否有新视频不可见。
- **动作**: 不进行蒸馏，不改动 SKILL.md / latest-transcripts.md；仅追加本跳过记录。

### 版本演进
（本次无更新，维持 v31 细节选择+散文主线，2026-09-30）


## 2026-12-14

### 执行状态
- **状态**: ⏸️ 跳过（抖音抓取被 Argus 风控拦截，环境出口 IP）
- **目标账号**: 柳碧青讲文学 (sec_uid: MS4wLjABAAAAYZmuPkbTTK4zfHScooI-WCr7FQ7O2L5O7Asyl8GcU7Y)
- **抓取备注**: 本次沙箱环境重置，任务指定的 `dyvenv` 与 `dy_fetch_latest.py` 不存在；改用兜底抓取：
  - `www.douyin.com/aweme/v1/web/aweme/post/` 经 4 次重试（间隔 3/6/9/12 秒）全部 HTTP 403 `Blocked by ArgusSecurityPlugin Uifid Not Found`
  - `www.iesdouyin.com/web/api/v2/aweme/post/` 返回 HTTP 200 但响应体为空（静默拦截）
  - 判定为出口 IP 被 Argus 风控拦截，非「无新视频」。
- **说明**: 未误报为「无新视频」；仅为出口 IP 被风控拦截，作者缓存期内是否有新视频不可见。
- **动作**: 不进行蒸馏，不改动 SKILL.md / latest-transcripts.md；仅追加本跳过记录。

### 版本演进
（本次无更新，维持 v31 细节选择+散文主线，2026-09-30）


## 2026-12-15

### 执行状态
- **状态**: ⏸️ 跳过（抖音抓取被 Argus 风控拦截，环境出口 IP）
- **目标账号**: 柳碧青讲文学 (sec_uid: MS4wLjABAAAAYZmuPkbTTK4zfHScooI-WCr7FQ7O2L5O7Asyl8GcU7Y)
- **抓取备注**: 本次沙箱环境重置，任务指定的 `dyvenv` 与 `dy_fetch_latest.py` 不存在；改用兜底抓取：
  - `www.douyin.com/aweme/v1/web/aweme/post/` 经 4 次重试（间隔 3/6/9/12 秒）全部 HTTP 403 `Blocked by ArgusSecurityPlugin Uifid Not Found`
  - `www.iesdouyin.com/web/api/v2/aweme/post/` 返回 HTTP 200 但响应体为空（静默拦截）
  - 判定为出口 IP 被 Argus 风控拦截，非「无新视频」。
- **说明**: 未误报为「无新视频」；仅为出口 IP 被风控拦截，作者缓存期内是否有新视频不可见。
- **动作**: 不进行蒸馏，不改动 SKILL.md / latest-transcripts.md；仅追加本跳过记录。

### 版本演进
（本次无更新，维持 v31 细节选择+散文主线，2026-09-30）


## 2026-12-16

### 执行状态
- **状态**: ⏸️ 跳过（抖音抓取被 Argus 风控拦截，环境出口 IP）
- **目标账号**: 柳碧青讲文学 (sec_uid: MS4wLjABAAAAYZmuPkbTTK4zfHScooI-WCr7FQ7O2L5O7Asyl8GcU7Y)
- **抓取备注**: 本次沙箱环境重置，任务指定的 `dyvenv` 与 `dy_fetch_latest.py` 不存在；重建兜底抓取器后：
  - `www.douyin.com/aweme/v1/web/aweme/post/` 经 4 次重试（间隔 3/6/9/12 秒）全部 HTTP 403 `Blocked by ArgusSecurityPlugin Uifid Not Found`
  - `www.iesdouyin.com/web/api/v2/aweme/post/` 返回 HTTP 200 但响应体为空（静默拦截）
  - 判定为出口 IP 被 Argus 风控拦截，非「无新视频」。
- **说明**: 未误报为「无新视频」；仅为出口 IP 被风控拦截，作者缓存期内是否有新视频不可见。
- **动作**: 不进行蒸馏，不改动 SKILL.md / latest-transcripts.md；仅追加本跳过记录。

### 版本演进
（本次无更新，维持 v31 细节选择+散文主线，2026-09-30）

## 2026-12-17

### 执行状态
- **状态**: ⏸️ 跳过（抖音抓取被 Argus 风控拦截，环境出口 IP）
- **目标账号**: 柳碧青讲文学 (sec_uid: MS4wLjABAAAAYZmuPkbTTK4zfHScooI-WCr7FQ7O2L5O7Asyl8GcU7Y)
- **抓取备注**: 本次沙箱环境重置，任务指定的 `dyvenv` 与 `dy_fetch_latest.py` 不存在；改用兜底抓取并重建请求：
  - `www.douyin.com/aweme/v1/web/aweme/post/` 经 4 次重试（间隔 3/6/9/12 秒）全部 HTTP 403 `Blocked by ArgusSecurityPlugin Uifid Not Found`
  - `www.iesdouyin.com/web/api/v2/aweme/post/` 返回 HTTP 200 但响应体为空（静默拦截）
  - `www.douyin.com/aweme/v1/web/user/profile/other/` 返回 HTTP 200 空响应（静默拦截）
  - 判定为出口 IP 被 Argus 风控拦截，非「无新视频」。
- **说明**: 未误报为「无新视频」；仅为出口 IP 被风控拦截，作者缓存期内是否有新视频不可见。
- **动作**: 不进行蒸馏，不改动 SKILL.md / latest-transcripts.md；仅追加本跳过记录。

### 版本演进
（本次无更新，维持 v31 细节选择+散文主线，2026-09-30）


## 2026-12-18

### 执行状态
- **状态**: ⏸️ 跳过（抖音抓取被 Argus 风控拦截，环境出口 IP）
- **目标账号**: 柳碧青讲文学 (sec_uid: MS4wLjABAAAAYZmuPkbTTK4zfHScooI-WCr7FQ7O2L5O7Asyl8GcU7Y)
- **抓取备注**: 本次沙箱环境重置，任务指定的 `dyvenv` 与 `dy_fetch_latest.py` 不存在；改用兜底抓取：
  - `www.douyin.com/aweme/v1/web/aweme/post/` 经 4 次重试（间隔 3/6/9/12 秒）全部 HTTP 403 `Blocked by ArgusSecurityPlugin Uifid Not Found`
  - `www.iesdouyin.com/web/api/v2/aweme/post/` 返回 HTTP 200 但响应体为空（静默拦截）
  - `www.douyin.com/aweme/v1/web/user/profile/other/` 返回 HTTP 200 空响应（静默拦截）
  - 判定为出口 IP 被 Argus 风控拦截，非「无新视频」。
- **GitHub 连通性**: 镜像 + 新令牌验证通过（SKILL.md / daily-log.md 均 HTTP 200）。
- **说明**: 未误报为「无新视频」；仅为出口 IP 被风控拦截，作者缓存期内是否有新视频不可见。
- **动作**: 不进行蒸馏，不改动 SKILL.md / latest-transcripts.md；仅追加本跳过记录。

### 版本演进
（本次无更新，维持 v31 细节选择+散文主线，2026-09-30）


## 2026-12-19

### 执行状态
- **状态**: ⏸️ 跳过（抖音抓取被 Argus 风控拦截，环境出口 IP）
- **目标账号**: 柳碧青讲文学 (sec_uid: MS4wLjABAAAAYZmuPkbTTK4zfHScooI-WCr7FQ7O2L5O7Asyl8GcU7Y)
- **抓取备注**: 本次沙箱环境重置，任务指定的 `dyvenv` 与 `dy_fetch_latest.py` 不存在；重建兜底抓取器后：
  - `www.iesdouyin.com/web/api/v2/aweme/post/` 返回 HTTP 200 但响应体为空（静默拦截）
  - `www.douyin.com/aweme/v1/web/aweme/post/` 经 4 次重试（间隔 3/6/9/12 秒）全部 HTTP 403 `Blocked by ArgusSecurityPlugin Uifid Not Found`
  - 判定为出口 IP 被 Argus 风控拦截，非「无新视频」。
- **GitHub 连通性**: 镜像 + 新令牌验证通过（两仓库 SKILL.md / daily-log.md 均 HTTP 200）。
- **说明**: 未误报为「无新视频」；仅为出口 IP 被风控拦截，作者缓存期内是否有新视频不可见。
- **动作**: 不进行蒸馏，不改动 SKILL.md / latest-transcripts.md；仅追加本跳过记录。

### 版本演进
（本次无更新，维持 v31 细节选择+散文主线，2026-09-30）
