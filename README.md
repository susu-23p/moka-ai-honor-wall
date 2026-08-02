# Moka AI 全员赋能计划 · 荣誉时刻

Moka AI 分享先锋荣誉墙网站，展示 17 期 AI 赋能分享的先锋人物、主题金句和交互内容。

## 内容

- 17 期精彩 AI 分享
- 16 位 Moka AI 先锋
- 6 个部门联动参与
- 按部门筛选浏览
- 点击链接解锁详细更多分享干货

## 在线访问

Vercel 部署（推荐）：上线后访问 `https://<项目名>.vercel.app`

GitHub Pages：`https://susu-23p.github.io/moka-ai-honor-wall/`

## 本地预览

```bash
cd "/Users/beiweixiaosu/Desktop/AI全员赋能计划/AI-for all"
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 技术说明

- 单页 HTML，视频和头像使用独立文件 + 懒加载，移动端首屏仅 68KB
- 视频：`vedio/Moka_AI_Show_15s_web.mp4`（15s 预览，点击播放）
- 头像：`picture/thumb/` 缩略图，`loading="lazy"` 滚动加载
- 部署配置：`vercel.json`（长缓存）、`.vercelignore`（排除大文件）
