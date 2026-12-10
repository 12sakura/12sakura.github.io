# 罗哲的个人主页

这是罗哲的个人主页，用来放在 GitHub Pages 上。打开后是一页英文静态网页。窗口变宽时页面会跟着变宽，最宽大约 1500 像素，左右留一条适中的空白。顶部可以在 Home 和 Publications 之间切换。Home 是个人介绍、教育和动态；Publications 只放论文。不需要安装任何软件，浏览器直接就能看。左侧头像用的是 `portrait.jpg`。

页面风格参考桌面上的 `luozhe-homepage.html`：浅色纸感背景、衬线标题、左侧资料卡、右侧论文列表。

## 页面上有什么

| 区域 | 作用 |
| --- | --- |
| 顶部导航 | Home 打开个人主页，Publications 只看论文，GitHub 打开代码仓库 |
| 左侧资料 | 英文名 Zhe Luo、目前身份（Sun Yat-sen University 博士生，AI-generated text detection），邮箱 luozh97@mail2.sysu.edu.cn，以及 GitHub / Publications 入口 |
| Research | 现在：AI-generated text detection；硕士：action recognition。这里只介绍方向，不放论文入口 |
| About | 一段英文自我介绍。硕士（master's degree）、博士（Ph.D.）、两位导师 Prof. Shuai Liu 和 Prof. Di Wu 用蓝色加粗。导师写在对应学校那一句里。末尾的 reach out 是普通文字，不打开邮箱 |
| Education | 博士：Sun Yat-sen University，Computer Science and Technology（2025–Present）；硕士：Hunan Normal University，Artificial Intelligence（2022–2025）；本科：Guangxi Science & Technology Normal University，Computer Science and Technology（2018–2022）。教育经历里不写研究方向 |
| Awards | Second-Class Scholarship, Sun Yat-sen University（2025–2027）、Outstanding Graduate of Hunan Province（2025）、Outstanding Graduate Student（2023–2025，含 2023–2024 与 2024–2025 两段）、National Scholarship（2024）、First-Class Scholarship, Hunan Normal University（2023–2024） |
| Publications | 五篇论文，按时间从新到旧：CSDF（AAAI 2027，CCF A，论文链到 arXiv，另有 Code）、姿态估计（Digital Communications and Networks，2026，SCI Q2）、Fcdnet（IEEE TFS，2025，SCI Q1，CCF B）、Cefdet（ACM MM 2024，CCF A）、背景偏差（EAAI，2024，SCI Q1，CCF C）。SCI 和 CCF 用页面的强调色加粗。没有的分区不写。作者里的 Zhe Luo 加粗。论文链接写的是 Paper，CSDF 和 Cefdet 另有 Code |
| News | 按年份分组。每条动态的月和日在最右边右对齐，月份用英文缩写。2026：Dec 10 CSDF 代码开源，Dec 2 CSDF 被 AAAI 2027 接收，Sep 24 姿态估计论文；2024：Oct 28 Cefdet，May 31 Fcdnet，Mar 13 背景偏差论文 |
| 页脚 | 英文版权和 Back to top |

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 整站页面。文字、样式、滚动高亮都在这一个文件里 |
| `favicon.svg` | 浏览器标签上的小图标 |
| `portrait.jpg` | 左侧头像照片 |
| `.nojekyll` | 告诉 GitHub 不要用 Jekyll 处理这个仓库，避免静态页被改坏 |
| `README.md` | 这份说明 |

## 在自己电脑上先看一眼

用浏览器直接打开项目里的 `index.html` 即可。

地址栏里会是类似 `file:///D:/code/Zhe-Luo/index.html` 的本地地址。确认排版、链接都正常后，再上传到 GitHub。

## 挂到 GitHub 当主页

个人主页要用一个**专门的仓库**，名字必须是：

`你的用户名.github.io`

参考页里的 GitHub 账号是 [12sakura](https://github.com/12sakura)，对应仓库名就是 `12sakura.github.io`。建好并打开 Pages 之后，网址是：

https://12sakura.github.io

操作步骤：

1. 登录 GitHub，点右上角 **+** → **New repository**。
2. Repository name 填 `12sakura.github.io`（把 `12sakura` 换成你自己的用户名）。
3. 选 **Public**，先不要勾选 “Add a README”。
4. 在这个项目文件夹里打开终端，执行下面的命令（第一次需要先安装 [Git](https://git-scm.com/)）：

```bash
git init
git add index.html favicon.svg portrait.jpg .nojekyll README.md
git commit -m "发布个人主页"
git branch -M main
git remote add origin https://github.com/12sakura/12sakura.github.io.git
git push -u origin main
```

5. 打开该仓库的 **Settings → Pages**。
6. **Build and deployment** 里，Source 选 **Deploy from a branch**。
7. Branch 选 `main`，文件夹选 `/ (root)`，保存。
8. 等一两分钟，打开 `https://你的用户名.github.io`。

如果仓库名不是 `用户名.github.io`，而是普通项目仓库（比如 `Zhe-Luo`），网站地址会变成 `https://用户名.github.io/Zhe-Luo/`。当个人主页用，优先用第一种。

## 以后怎么改内容

所有能改的字都在 `index.html` 里，用记事本或 Cursor 打开即可。

- 改研究方向：搜 `AI-generated text detection`。左边简介、Research、About 里各有一处，要一起改。Education 里不写研究方向
- 改自我介绍：搜 `About`
- 改学校和奖项：搜 `Education`。学校、学院、专业、年份都在这一段；奖项在紧跟着的 `Awards` 里
- 改论文：搜 `Publications`。作者、期刊、年份、分区和链接都写在这一段。Zhe Luo 用 `<strong>` 加粗。SCI 和 CCF 写在 `rank` 里
- 改动态：搜 `News`。年份写在 `news-date` 里，同一年的事情放在同一个 `news-items` 里
- 改邮箱：搜 `luozh97@mail2.sysu.edu.cn`，显示的文字和前面的 `mailto:` 要一起改
- 改 GitHub 地址：搜 `github.com/12sakura`，三处都要一起改
- 改「最后更新」：搜 `Updated`

改完后重新执行：

```bash
git add index.html portrait.jpg
git commit -m "更新主页内容"
git push
```

再等一两分钟，网站就会变成新内容。

## 现在没有写进去的东西

这些信息还没有写上，因为你没有提供，我没有编造：

- 「优秀研究生」和「国家奖学金」没有写颁发学校。时间落在硕士阶段，如果你确认是湖南师范大学颁发的，告诉我，我再补上学校名
- Google Scholar 或个人博客

把真实信息发我，我可以补上对应入口。

## 可能的问题和改进

- 每篇论文都有 Paper 链接。CSDF 打开 arXiv，其余打开 DOI 页面。CSDF 和 Cefdet 另外有 Code 链接。
- 动态按年份分成 2026 和 2024，每条写到月和日。以后有新动态，加到对应年份下面，并写上具体日期；如果是新的一年，就在最上面再加一组。
- 整页样式都写在 `index.html` 里，方便一个人维护、也方便整站上传。内容变多以后，再把样式拆出去也不迟。
- 页面是浅色固定主题，没有夜间模式。这是为了和参考稿保持一致。
