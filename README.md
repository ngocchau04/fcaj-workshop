# FCAJ Workshop

**GitHub dự án FCAJ RAG Chat:** [ngocchau04/fcaj-rag-chat](https://github.com/ngocchau04/fcaj-rag-chat)

Website báo cáo thực tập và workshop của chương trình **First Cloud AI Journey (FCAJ)**. Website được xây dựng bằng [Hugo](https://gohugo.io/) và hỗ trợ hai ngôn ngữ:

- English: ngôn ngữ mặc định
- Tiếng Việt: truy cập qua đường dẫn `/vi/`

## Yêu cầu

- Git
- Hugo Extended `0.134.3`

Kiểm tra phiên bản Hugo:

```bash
hugo version
```

Kết quả cần có `v0.134.3` và từ `extended`, ví dụ:

```text
hugo v0.134.3 ... extended ...
```

Tham khảo hướng dẫn cài đặt Hugo tại [gohugo.io/installation](https://gohugo.io/installation/).

## Tải mã nguồn

Theme `hugo-theme-learn` được khai báo dưới dạng Git submodule. Khi clone lần đầu, sử dụng:

```bash
git clone --recurse-submodules <repository-url>
cd fcaj-workshop
```

Nếu đã clone repository nhưng thư mục theme chưa có nội dung, chạy:

```bash
git submodule update --init --recursive
```

## Chạy website trên máy local

Tại thư mục gốc của dự án, chạy:

```bash
hugo server -D
```

Sau khi server khởi động, mở:

- English: <http://localhost:1313/>
- Tiếng Việt: <http://localhost:1313/vi/>

Hugo tự động theo dõi thay đổi. Khi chỉnh sửa file trong `content/`, trình duyệt sẽ được tải lại tự động.

Nhấn `Ctrl+C` trong terminal để dừng server.

### Chạy trên một cổng khác

Nếu cổng `1313` đang được sử dụng:

```bash
hugo server -D --port 1314
```

Sau đó truy cập <http://localhost:1314/>.

## Build website

Build bản production:

```bash
hugo --minify
```

Các file tĩnh được sinh vào thư mục `public/`.

Để kiểm tra bản build mà không ghi lại thư mục `public/`:

```bash
hugo --renderToMemory --printPathWarnings
```

## Cấu trúc chính

```text
.
├── config.toml                 # Cấu hình Hugo và ngôn ngữ
├── content/                    # Nội dung Markdown Anh/Việt
├── layouts/                    # Layout và shortcode tùy chỉnh
├── static/                     # CSS, font và hình ảnh
├── themes/hugo-theme-learn/    # Hugo theme
├── public/                     # Kết quả build
└── .github/workflows/hugo.yml  # GitHub Actions deploy
```

Quy ước file nội dung:

```text
_index.md       # Bản tiếng Anh
_index.vi.md    # Bản tiếng Việt
```

Hình ảnh đặt trong `static/images/` và được tham chiếu từ Markdown bằng đường dẫn:

```markdown
![Mô tả ảnh](/images/ten-thu-muc/ten-anh.png)
```

Không thêm `static` vào URL của ảnh.

## Deploy

Workflow `.github/workflows/hugo.yml` tự động:

1. Chạy khi có commit được push lên nhánh `main`.
2. Cài Hugo Extended `0.134.3`.
3. Build website bằng `hugo --minify`.
4. Đưa nội dung thư mục `public/` lên nhánh `gh-pages`.

Để GitHub Pages hoạt động, repository cần cho phép GitHub Actions ghi nội dung và cấu hình Pages sử dụng nhánh `gh-pages`.

## Xử lý lỗi thường gặp

### `hugo: command not found`

Hugo chưa được cài đặt hoặc chưa có trong biến môi trường `PATH`. Cài Hugo Extended, mở terminal mới và chạy lại:

```bash
hugo version
```

### `failed to locate a valid config file`

Lệnh đang được chạy sai thư mục. Chuyển đến thư mục có file `config.toml`:

```bash
cd fcaj-workshop
hugo server -D
```

### Không tìm thấy theme

Khởi tạo lại Git submodule:

```bash
git submodule update --init --recursive
```

Sau đó xác nhận thư mục `themes/hugo-theme-learn/` đã có nội dung.

### Hình ảnh không hiển thị

Kiểm tra:

- File ảnh tồn tại trong `static/images/`.
- URL bắt đầu bằng `/images/`.
- Tên file và tên thư mục khớp chính xác, bao gồm chữ hoa/chữ thường.

## Tác giả thực hiện: Đàm Thị Ngọc Châu
