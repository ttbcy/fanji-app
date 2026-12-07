# 饭记 iOS 打包说明

## 一、云端打包（不需要 Mac）
1. 注册 GitHub 账号（github.com），点右上角 + → New repository，名字填 fanji-app。
   选 Public 打包免费不限量；选 Private 也行，但每月免费额度有限。
2. 把本文件夹里的所有文件上传到仓库：Add file → Upload files，整个拖进去。
   注意要包含 .github 文件夹。如果没传上去，就点 Add file → Create new file，
   文件名输入 .github/workflows/build-ios.yml，把里面的内容粘贴进去。
3. 打开仓库的 Actions 页面 → 左边选 Build iOS IPA → Run workflow。
4. 等 10 到 15 分钟，变成绿色对勾后点进这次运行，页面底部 Artifacts 下载 Fanji-ipa，
   解压得到 Fanji.ipa。
5. 如果变成红色叉，点进去把报错日志复制给 Claude，让它来修。

## 二、安装到 iPhone（Windows）
1. 在 sideloadly.io 下载 Sideloadly，按它的提示装好所需组件。
2. iPhone 用数据线连电脑，把 Fanji.ipa 拖进 Sideloadly，输入你的 Apple ID，点 Start。
3. 手机上：设置 → 通用 → VPN 与设备管理，信任你的 Apple ID。
4. iOS 16 及以上还要开：设置 → 隐私与安全性 → 开发者模式。
5. 免费 Apple ID 签名 7 天后会过期，重新用 Sideloadly 装一次即可，数据不会丢。
