# my-site
个人网站
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>我的资料导航与笔记</title>
  <style>
    :root {
      --bg: #f7f8fa;
      --card: #ffffff;
      --text: #1f2328;
      --muted: #59636e;
      --border: #d8dee4;
      --accent: #0969da;
      --accent-soft: #ddf4ff;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.65;
    }

    .container {
      max-width: 880px;
      margin: 0 auto;
      padding: 36px 20px 64px;
    }

    header {
      margin-bottom: 24px;
    }

    h1 {
      margin: 0 0 6px;
      font-size: 26px;
      font-weight: 700;
    }

    .subtitle {
      margin: 0;
      color: var(--muted);
      font-size: 14px;
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 16px;
    }

    .tabs {
      display: inline-flex;
      background: #eaeef2;
      padding: 4px;
      border-radius: 10px;
      gap: 4px;
    }

    .tab-btn {
      border: none;
      background: transparent;
      padding: 7px 16px;
      border-radius: 7px;
      font-size: 14px;
      cursor: pointer;
      color: var(--muted);
      font-weight: 500;
    }

    .tab-btn.active {
      background: var(--card);
      color: var(--text);
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
    }

    .search-input {
      flex: 1;
      min-width: 200px;
      max-width: 320px;
      padding: 8px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 14px;
      background: var(--card);
      color: var(--text);
      outline: none;
    }

    .search-input:focus {
      border-color: var(--accent);
    }

    .categories {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 20px;
    }

    .cat-btn {
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--muted);
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 13px;
      cursor: pointer;
    }

    .cat-btn.active {
      background: var(--accent-soft);
      border-color: var(--accent);
      color: var(--accent);
      font-weight: 500;
    }

    /* 导航卡片网格 */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
      gap: 14px;
    }

    .card {
      display: block;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px;
      text-decoration: none;
      color: inherit;
      transition: border-color 0.15s, transform 0.15s;
    }

    .card:hover {
      border-color: var(--accent);
      transform: translateY(-2px);
    }

    .card-top {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 8px;
      margin-bottom: 6px;
    }

    .card-title {
      font-weight: 600;
      font-size: 15px;
      color: var(--text);
    }

    .tag {
      font-size: 12px;
      color: var(--accent);
      background: var(--accent-soft);
      padding: 1px 8px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .card-desc {
      margin: 0;
      font-size: 13px;
      color: var(--muted);
    }

    /* 笔记列表 */
    .note-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .note-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px 18px;
      cursor: pointer;
      transition: border-color 0.15s;
    }

    .note-item:hover {
      border-color: var(--accent);
    }

    .note-meta {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 6px;
    }

    .note-title {
      margin: 0 0 6px;
      font-size: 17px;
      font-weight: 600;
    }

    /* 笔记阅读页 */
    .reader {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 24px 28px;
    }

    .back-btn {
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      padding: 6px 12px;
      border-radius: 7px;
      font-size: 13px;
      cursor: pointer;
      margin-bottom: 18px;
    }

    .reader h2 {
      margin: 0 0 8px;
      font-size: 22px;
    }

    .reader-body {
      margin-top: 20px;
      padding-top: 18px;
      border-top: 1px solid var(--border);
      white-space: pre-wrap;
      font-size: 15px;
      line-height: 1.8;
    }

    .empty {
      text-align: center;
      padding: 40px 20px;
      color: var(--muted);
      font-size: 14px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1 id="site-title"></h1>
      <p class="subtitle" id="site-subtitle"></p>
    </header>

    <div class="toolbar" id="toolbar">
      <div class="tabs">
        <button class="tab-btn active" data-tab="links">资源导航</button>
        <button class="tab-btn" data-tab="notes">文章与笔记</button>
      </div>
      <input
        type="search"
        id="search-input"
        class="search-input"
        placeholder="搜索标题、简介或分类..."
      />
    </div>

    <div class="categories" id="categories"></div>
    <main id="content"></main>
  </div>

  <script>
    // =====================================================
    // 👇 你以后只需要修改下面这三个区域的内容即可
    // =====================================================

    // 1. 网站标题与简介
    const SITE_CONFIG = {
      title: "个人资料库",
      subtitle: "常用网站书签与学习笔记归档"
    };

    // 2. 资源导航列表（按同样格式复制一段大括号就能新增）
    const BOOKMARKS = [
      {
        title: "GitHub",
        url: "https://github.com",
        category: "开发与开源",
        desc: "全球最大的开源代码托管与项目探索平台。"
      },
      {
        title: "MDN Web Docs",
        url: "https://developer.mozilla.org/zh-CN/",
        category: "学习文档",
        desc: "权威的 HTML、CSS、JavaScript 中文参考手册。"
      },
      {
        title: "GitHub Trending",
        url: "https://github.com/trending",
        category: "开发与开源",
        desc: "查看每日和每周热度上升最快的开源项目。"
      },
      {
        title: "HelloGitHub",
        url: "https://hellogithub.com",
        category: "开发与开源",
        desc: "面向新手的中文开源项目推荐月刊。"
      }
    ];

    // 3. 文章与学习笔记列表（content 用反引号 ` 包裹，支持直接回车换行）
    const NOTES = [
      {
        id: "note-1",
        title: "如何维护这个静态站点",
        date: "2026-12-30",
        category: "建站记录",
        summary: "记录如何在 GitHub 网页端直接添加新书签和新笔记。",
        content: `1. 打开仓库中的 index.html，点击右上角的铅笔图标进入编辑模式。

2. 找到代码里的 BOOKMARKS 数组，仿照已有格式粘贴一组 { title, url, category, desc } 即可新增书签。

3. 找到 NOTES 数组，新增一条记录并给它一个不重复的 id，正文写在反引号内部，直接回车就能分段。

4. 点击 Commit changes 保存，等待 1-2 分钟刷新网址即可生效。`
      },
      {
        id: "note-2",
        title: "GitHub 常用基础概念速查",
        date: "2026-12-30",
        category: "学习笔记",
        summary: "整理 Repository、README、Star、Fork、Issue 和 Release 的含义。",
        content: `Repository（仓库）：存放单个项目文件和历史记录的空间。

README.md：项目主页展示的说明书。

Release（发行版）：作者打包好的成品安装包，想直接用软件时优先看这里。

Issue（议题）：用于反馈 Bug、搜索报错解决方案或提出建议。`
      }
    ];

    // =====================================================
    // 👆 以上为内容配置区；下方为页面交互逻辑，一般无需修改
    // =====================================================

    const state = {
      tab: "links",
      category: "全部",
      keyword: "",
      activeNoteId: null
    };

    document.title = SITE_CONFIG.title;
    document.getElementById("site-title").textContent = SITE_CONFIG.title;
    document.getElementById("site-subtitle").textContent = SITE_CONFIG.subtitle;

    const toolbarEl = document.getElementById("toolbar");
    const categoriesEl = document.getElementById("categories");
    const contentEl = document.getElementById("content");
    const searchInput = document.getElementById("search-input");

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function getCurrentList() {
      return state.tab === "links" ? BOOKMARKS : NOTES;
    }

    function renderCategories() {
      const items = getCurrentList();
      const cats = ["全部", ...new Set(items.map((item) => item.category))];
      if (!cats.includes(state.category)) {
        state.category = "全部";
      }

      categoriesEl.innerHTML = cats
        .map(
          (cat) => `
          <button class="cat-btn ${cat === state.category ? "active" : ""}" data-cat="${escapeHtml(cat)}">
            ${escapeHtml(cat)}
          </button>`
        )
        .join("");
    }

    function render() {
      // 如果正在阅读某篇笔记
      if (state.tab === "notes" && state.activeNoteId !== null) {
        const note = NOTES.find((n) => n.id === state.activeNoteId);
        if (note) {
          toolbarEl.style.display = "none";
          categoriesEl.style.display = "none";
          contentEl.innerHTML = `
            <article class="reader">
              <button class="back-btn" id="back-btn">← 返回列表</button>
              <h2>${escapeHtml(note.title)}</h2>
              <div class="note-meta">
                <span>${escapeHtml(note.date)}</span>
                <span class="tag">${escapeHtml(note.category)}</span>
              </div>
              <div class="reader-body">${escapeHtml(note.content)}</div>
            </article>
          `;
          document.getElementById("back-btn").addEventListener("click", () => {
            state.activeNoteId = null;
            render();
          });
          return;
        }
      }

      toolbarEl.style.display = "flex";
      categoriesEl.style.display = "flex";
      renderCategories();

      const kw = state.keyword.trim().toLowerCase();
      const filtered = getCurrentList().filter((item) => {
        const matchCat = state.category === "全部" || item.category === state.category;
        const text = `${item.title} ${item.category} ${item.desc || ""} ${item.summary || ""} ${item.content || ""}`.toLowerCase();
        const matchKw = !kw || text.includes(kw);
        return matchCat && matchKw;
      });

      if (filtered.length === 0) {
        contentEl.innerHTML = `<div class="empty">没有找到匹配的内容</div>`;
        return;
      }

      if (state.tab === "links") {
        contentEl.innerHTML = `
          <div class="grid">
            ${filtered
              .map(
                (item) => `
              <a class="card" href="${escapeHtml(item.url)}" target="_blank" rel="noopener noreferrer">
                <div class="card-top">
                  <span class="card-title">${escapeHtml(item.title)}</span>
                  <span class="tag">${escapeHtml(item.category)}</span>
                </div>
                <p class="card-desc">${escapeHtml(item.desc)}</p>
              </a>`
              )
              .join("")}
          </div>
        `;
      } else {
        contentEl.innerHTML = `
          <div class="note-list">
            ${filtered
              .map(
                (note) => `
              <div class="note-item" data-id="${escapeHtml(note.id)}">
                <div class="note-meta">
                  <span>${escapeHtml(note.date)}</span>
                  <span class="tag">${escapeHtml(note.category)}</span>
                </div>
                <h3 class="note-title">${escapeHtml(note.title)}</h3>
                <p class="card-desc">${escapeHtml(note.summary)}</p>
              </div>`
              )
              .join("")}
          </div>
        `;
      }
    }

    // 绑定事件
    document.querySelectorAll(".tab-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab-btn").forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        state.tab = btn.dataset.tab;
        state.category = "全部";
        state.activeNoteId = null;
        render();
      });
    });

    categoriesEl.addEventListener("click", (e) => {
      if (e.target.classList.contains("cat-btn")) {
        state.category = e.target.dataset.cat;
        render();
      }
    });

    contentEl.addEventListener("click", (e) => {
      const card = e.target.closest(".note-item");
      if (card) {
        state.activeNoteId = card.dataset.id;
        render();
      }
    });

    searchInput.addEventListener("input", (e) => {
      state.keyword = e.target.value;
      render();
    });

    render();
  </script>
</body>
</html>
