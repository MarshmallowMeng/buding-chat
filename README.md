# 跟小布丁聊天 · Buding Chat

一个微信风格的对话模拟器网页 app。对话对象「小布丁」—— 一只 2024.8.8 出生的白色雪纳瑞，孟哥和卢总家的宝贝儿子，有个雪纳瑞女朋友蒜瓣，还有个比熊好朋友屁屁。

回复由**豆包大模型**（火山方舟 Ark）生成，布丁的人设、说话方式、家庭关系都写在 system prompt 里。

## 本地运行

```bash
cd ~/CursorProject/buding-chat
npm install
npm run dev
```

浏览器自动打开 http://localhost:5173 ，开撩布丁。

## 部署到 GitHub Pages

仓库已经带 `.github/workflows/deploy.yml`，push 到 main 自动构建发布：

```bash
git init -b main
git add .
git commit -m "init: 小布丁聊天模拟器"
gh repo create buding-chat --public --source=. --push
gh api -X PUT /repos/:owner/buding-chat/pages -f "build_type=workflow"
```

部署完成后访问 `https://<你的用户名>.github.io/buding-chat/`

## 头像

把布丁的照片重命名为 `avatar.jpg` 放到 `public/` 目录下即可。当前的 `avatar.jpg` 还是从老张项目复制过来的占位图，记得替换。

## 怎么调小布丁

布丁的人设全在 `src/data/laozhangPrompt.js` 里（文件名沿用了，懒得改了）。想让他更撒娇 / 更傻 / 加新词都改这个文件就行。

## 注意

API key 直接写死在 `src/services/replyService.js` 里。仓库公开的话，任何人都能看到这个 key，会被白嫖额度，自用就好。
