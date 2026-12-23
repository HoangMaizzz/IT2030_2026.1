# Survey "Hallucination trong LLM"

Template ACL (style chính thức từ github.com/acl-org/acl-style-files), bài viết bằng **tiếng Anh**, biên dịch bằng **pdfLaTeX**. Bài trình bày **hai cột** theo đúng template ACL gốc. Hình và bảng rộng dùng `figure*`/`table*` để trải hai cột.

## Cấu trúc thư mục

```
main.tex                  # File chính, thông tin tác giả
preamble.tex              # Gói lệnh, màu, macro dùng chung
references.bib            # 51 bài báo + 2 quyết định pháp lý
acl.sty, acl_natbib.bst   # Style ACL, không sửa
sections/                 # 00 tóm tắt, 01-08 các mục, 09 Limitations
                          # (RAG, mục 5.3, nằm trong 05_mitigation.tex)
tables/                   # Mỗi bảng một file
figures/                  # Mỗi hình một file (TikZ/pgfplots; hình CoVe là ảnh PNG)
appendix/                 # A: cách chọn bài, B: thuật ngữ
notes/                    # Ghi chú nội bộ, không thuộc bài
```

## Quy tắc

1. Gói lệnh mới thêm vào `preamble.tex`.
2. Tham chiếu chéo bằng `\cref{...}`; trích dẫn bằng `\citet{key}` hoặc `\citep{key}`, khóa xem trong `references.bib`.
3. Thêm hoặc bớt bài báo thì sửa cả số lượng và bảng trong `appendix/A_methodology.tex`.
4. Muốn ẩn tên và đánh số dòng để review chéo: đổi `[preprint]` thành `[review]` trong `main.tex`.

## Biên dịch

- Overleaf: tải zip lên (New Project > Upload Project), Menu > Compiler = pdfLaTeX.
- Máy cá nhân: `pdflatex main && bibtex main && pdflatex main && pdflatex main`.
