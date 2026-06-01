# Editor 3: Liệt kê tài nguyên web

Bài tập tạo trang HTML liệt kê 5 loại tài nguyên web: **HTML, CSS, JavaScript, Image, Font** — dùng danh sách, bảng hoặc card, có thể thêm tương tác.

---

## Yêu cầu bài tập

- **TODO 1**: Viết cấu trúc HTML chính
- **TODO 2**: Bổ sung nội dung bảng, danh sách hoặc card theo đề
- **TODO 3**: Thêm script nếu đề yêu cầu tương tác
- Tự gõ, test trên editor online, đẩy lên GitHub Pages, nộp 2 link

---

## Cấu trúc file

```
project/
├── index.html
└── style.css   (tuỳ chọn)
```

---

## Mã HTML mẫu đầy đủ

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tài nguyên Web</title>
  <style>
    /* TODO 1 — CSS nền */
    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: sans-serif;
      background: #f0f4f8;
      color: #1a202c;
      padding: 2rem;
    }

    h1 {
      text-align: center;
      margin-bottom: 0.5rem;
    }

    .subtitle {
      text-align: center;
      color: #666;
      margin-bottom: 2rem;
      font-size: 0.9rem;
    }

    /* TODO 2 — Lưới card */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1rem;
      margin-bottom: 2rem;
    }

    .card {
      background: white;
      border-radius: 12px;
      border: 1px solid #e2e8f0;
      padding: 1.25rem;
    }

    .card-icon {
      font-size: 2rem;
      margin-bottom: 0.5rem;
    }

    .card h2 {
      font-size: 1rem;
      margin-bottom: 0.25rem;
    }

    .card .type {
      font-size: 0.8rem;
      color: #888;
      margin-bottom: 0.75rem;
    }

    .ext-list {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
      margin-bottom: 0.75rem;
    }

    .ext {
      font-family: monospace;
      font-size: 0.75rem;
      background: #f7fafc;
      border: 1px solid #e2e8f0;
      padding: 2px 8px;
      border-radius: 4px;
    }

    .card p {
      font-size: 0.85rem;
      color: #555;
      line-height: 1.5;
    }

    /* TODO 2 — Bảng thứ tự tải */
    .table-wrap {
      background: white;
      border-radius: 12px;
      border: 1px solid #e2e8f0;
      padding: 1.25rem;
      overflow-x: auto;
      margin-bottom: 2rem;
    }

    .table-wrap h2 {
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: #888;
      margin-bottom: 1rem;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
    }

    th {
      text-align: left;
      padding: 8px 12px;
      background: #f7fafc;
      border-bottom: 2px solid #e2e8f0;
      color: #555;
      white-space: nowrap;
    }

    td {
      padding: 9px 12px;
      border-bottom: 1px solid #f0f0f0;
      vertical-align: top;
    }

    tr:last-child td { border-bottom: none; }

    td code {
      font-family: monospace;
      font-size: 0.8rem;
      background: #f7fafc;
      padding: 1px 6px;
      border-radius: 4px;
    }

    /* TODO 3 — Lọc theo loại */
    .filters {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      justify-content: center;
      margin-bottom: 1.5rem;
    }

    .filter-btn {
      padding: 5px 16px;
      border: 1px solid #ddd;
      border-radius: 20px;
      background: white;
      cursor: pointer;
      font-size: 0.85rem;
      transition: all 0.2s;
    }

    .filter-btn:hover,
    .filter-btn.active {
      background: #3182ce;
      color: white;
      border-color: #3182ce;
    }
  </style>
</head>
<body>

  <!-- TODO 1: Cấu trúc HTML chính -->
  <h1>Tài nguyên Web</h1>
  <p class="subtitle">5 loại tài nguyên chính mà trình duyệt tải khi mở một trang web</p>

  <!-- TODO 3: Nút lọc (JavaScript) -->
  <div class="filters">
    <button class="filter-btn active" onclick="filter('all', this)">Tất cả</button>
    <button class="filter-btn" onclick="filter('html', this)">HTML</button>
    <button class="filter-btn" onclick="filter('css', this)">CSS</button>
    <button class="filter-btn" onclick="filter('js', this)">JavaScript</button>
    <button class="filter-btn" onclick="filter('img', this)">Image</button>
    <button class="filter-btn" onclick="filter('font', this)">Font</button>
  </div>

  <!-- TODO 2: Card cho từng loại tài nguyên -->
  <div class="grid" id="card-grid">

    <div class="card" data-type="html">
      <div class="card-icon">📄</div>
      <h2>HTML</h2>
      <div class="type">Cấu trúc trang</div>
      <div class="ext-list">
        <span class="ext">.html</span>
        <span class="ext">.htm</span>
      </div>
      <p>Xương sống của trang web. Chứa nội dung và liên kết tới tất cả tài nguyên khác qua các thẻ.</p>
    </div>

    <div class="card" data-type="css">
      <div class="card-icon">🎨</div>
      <h2>CSS</h2>
      <div class="type">Kiểu dáng, bố cục</div>
      <div class="ext-list">
        <span class="ext">.css</span>
        <span class="ext">&lt;style&gt;</span>
      </div>
      <p>Định dạng màu sắc, font, khoảng cách, animation. Nhúng qua thẻ <code>&lt;link&gt;</code> trong <code>&lt;head&gt;</code>.</p>
    </div>

    <div class="card" data-type="js">
      <div class="card-icon">⚡</div>
      <h2>JavaScript</h2>
      <div class="type">Tương tác, xử lý</div>
      <div class="ext-list">
        <span class="ext">.js</span>
        <span class="ext">&lt;script&gt;</span>
      </div>
      <p>Xử lý sự kiện click, cập nhật nội dung động, gọi API. Đặt cuối body hoặc dùng thuộc tính <code>defer</code>.</p>
    </div>

    <div class="card" data-type="img">
      <div class="card-icon">🖼️</div>
      <h2>Image</h2>
      <div class="type">Hình ảnh</div>
      <div class="ext-list">
        <span class="ext">.jpg</span>
        <span class="ext">.png</span>
        <span class="ext">.svg</span>
        <span class="ext">.webp</span>
      </div>
      <p>Nhúng qua thẻ <code>&lt;img src="..."&gt;</code> hoặc CSS <code>background-image</code>. Tải bất đồng bộ, không chặn render.</p>
    </div>

    <div class="card" data-type="font">
      <div class="card-icon">🔤</div>
      <h2>Font</h2>
      <div class="type">Phông chữ</div>
      <div class="ext-list">
        <span class="ext">.woff2</span>
        <span class="ext">.ttf</span>
        <span class="ext">Google Fonts</span>
      </div>
      <p>Tải qua <code>@font-face</code> hoặc link Google Fonts trong <code>&lt;head&gt;</code>. Ảnh hưởng trực tiếp đến tốc độ hiển thị chữ.</p>
    </div>

  </div>

  <!-- TODO 2: Bảng thứ tự tải -->
  <div class="table-wrap">
    <h2>Thứ tự tải trong trình duyệt</h2>
    <table>
      <thead>
        <tr>
          <th>#</th>
          <th>Tài nguyên</th>
          <th>Thẻ nhúng</th>
          <th>Ghi chú</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>1</td>
          <td><strong>HTML</strong></td>
          <td>(file chính)</td>
          <td>Tải đầu tiên, parse từ trên xuống dưới</td>
        </tr>
        <tr>
          <td>2</td>
          <td><strong>CSS</strong></td>
          <td><code>&lt;link rel="stylesheet"&gt;</code></td>
          <td>Chặn render — phải đặt trong &lt;head&gt;</td>
        </tr>
        <tr>
          <td>3</td>
          <td><strong>Font</strong></td>
          <td><code>@font-face</code></td>
          <td>Tải sau CSS, có thể gây flash chữ (FOUT)</td>
        </tr>
        <tr>
          <td>4</td>
          <td><strong>JavaScript</strong></td>
          <td><code>&lt;script src="..."&gt;</code></td>
          <td>Đặt cuối body hoặc dùng <code>defer</code></td>
        </tr>
        <tr>
          <td>5</td>
          <td><strong>Image</strong></td>
          <td><code>&lt;img src="..."&gt;</code></td>
          <td>Tải bất đồng bộ, không chặn render trang</td>
        </tr>
      </tbody>
    </table>
  </div>

  <!-- TODO 3: Script lọc card -->
  <script>
    function filter(type, btn) {
      document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');

      document.querySelectorAll('.card').forEach(card => {
        card.style.display =
          (type === 'all' || card.dataset.type === type) ? 'block' : 'none';
      });
    }
  </script>

</body>
</html>
```

---

## Giải thích các TODO

| TODO | Nội dung | Đã làm |
|------|----------|--------|
| TODO 1 | Viết cấu trúc HTML chính | `body`, `h1`, layout grid |
| TODO 2 | Bổ sung nội dung bảng/danh sách | 5 card tài nguyên + bảng thứ tự tải |
| TODO 3 | Thêm script tương tác | Nút lọc hiện/ẩn card theo loại |

---

## Kiến thức cốt lõi: 5 loại tài nguyên web

| Tài nguyên | Phần mở rộng | Thẻ HTML nhúng | Vai trò |
|------------|-------------|----------------|---------|
| HTML | `.html`, `.htm` | (file chính) | Cấu trúc, khung trang |
| CSS | `.css` | `<link rel="stylesheet">` | Kiểu dáng, bố cục |
| JavaScript | `.js` | `<script src="...">` | Tương tác, xử lý động |
| Image | `.jpg` `.png` `.svg` `.webp` | `<img src="...">` | Hình ảnh minh họa |
| Font | `.woff2` `.ttf` | `@font-face` / Google Fonts | Phông chữ tùy chỉnh |

---

## Cách nộp bài

1. Tạo repo mới trên GitHub
2. Upload `index.html`
3. **Settings → Pages → Branch: main → Save**
4. Nộp 2 link:
   - Repo: `https://github.com/username/repo-name`
   - Pages: `https://username.github.io/repo-name`

---

## Checklist trước khi nộp

- [ ] File tên là `index.html`
- [ ] Có đủ 5 loại tài nguyên: HTML, CSS, JS, Image, Font
- [ ] Có bảng hoặc danh sách rõ ràng
- [ ] Nút lọc hoạt động (nếu có script)
- [ ] Trang chạy đúng trên editor online
- [ ] GitHub Pages truy cập được
- [ ] Đã nộp đủ 2 link
