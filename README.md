# Khung LaTeX: Survey "Hallucination trong LLM"

Template ACL (style chính thức từ github.com/acl-org/acl-style-files), viết bằng tiếng Việt, biên dịch bằng **pdfLaTeX**. Bài hiện trình bày **một cột**, đọc liên tục từ trên xuống; tùy chỉnh bố cục nằm trong `preamble.tex`.

## Cấu trúc thư mục

```
main.tex                  # File ghép chính (chỉ TV1 sửa)
preamble.tex              # Gói lệnh, macro, thuật ngữ dùng chung
references.bib            # 26 bài trong plan + 2 nguồn ví dụ mở bài
acl.sty, acl_natbib.bst   # Style ACL, không sửa
sections/
  00_abstract.tex         # TV1 (viết cuối cùng)
  01_introduction.tex     # TV1  Mục 1. Mở đầu
  02_taxonomy.tex         # TV1  Mục 2. Định nghĩa và phân loại
  03_causes.tex           # TV2  Mục 3. Vì sao LLM hallucinate
  04_detection.tex        # TV3  Mục 4. Phát hiện
  05_mitigation.tex       # TV4  Mục 5. Giảm thiểu (5.1, 5.2, 5.4)
  05_3_rag.tex            # TV5  Mục 5.3. RAG (được \input trong 05_mitigation)
  06_benchmarks.tex       # TV5  Mục 6. Đánh giá và benchmark
  07_discussion.tex       # TV2  Mục 7. Thảo luận và thách thức mở
  08_conclusion.tex       # TV1  Mục 8. Kết luận
  09_limitations.tex      # TV1  Hạn chế (không đánh số, chuẩn ACL)
  10_acknowledgments.tex  # TV1  Lời cảm ơn
tables/
  tab1_taxonomy.tex       # TV1  Bảng 1
  tab2_detection.tex      # TV3  Bảng 2
  tab3_mitigation.tex     # TV4 (+TV5 hàng RAG)  Bảng 3
  tab4_benchmarks.tex     # TV5  Bảng 4
figures/
  fig1_taxonomy.tex       # TV1  Hình 1: cây taxonomy (forest)
  fig2_causes.tex         # TV2  Hình 2: nguyên nhân theo vòng đời (TikZ)
appendix/
  A_methodology.tex       # TV1  Phụ lục A: cách thu thập tài liệu
  B_glossary.tex          # TV1  Phụ lục B: bảng thuật ngữ Anh–Việt
```

## Quy tắc

1. Mỗi người chỉ sửa file của mình. Gói lệnh mới thêm vào `preamble.tex` (báo TV1).
2. Chữ xám nghiêng (`\outline{...}`) là dàn ý từ plan; viết đoạn văn thật rồi xóa dòng `\outline` đó.
3. `\TODO{...}` hiện chữ đỏ. Trước khi nộp, đổi `\showtodostrue` thành `\showtodosfalse` trong `preamble.tex`.
4. Tham chiếu chéo bằng `\cref{...}` (tự ra "Mục 3", "Bảng 2"). Nhãn có sẵn: `sec:intro`, `sec:taxonomy`, `sec:causes`, `sec:detection`, `sec:mitigation`, `sec:mitig-rag`, `sec:benchmarks`, `sec:discussion`, `sec:conclusion`, `tab:taxonomy`, `tab:detection`, `tab:mitigation`, `tab:benchmarks`, `fig:taxonomy`, `fig:causes`.
5. Trích dẫn: `\citet{key}` cho "Tác giả (năm)", `\citep{key}` cho "(Tác giả, năm)". Khóa xem trong `references.bib`.
6. Thuật ngữ: dùng macro `\factuality`, `\faithfulness`, `\rag`... để cả bài gọi cùng một tên.
7. Chế độ review chéo (ẩn tên, có số dòng): đổi `\usepackage[preprint]{acl}` thành `[review]` trong `main.tex`.

## Biên dịch

- Overleaf: tải zip lên (New Project > Upload Project), Menu > Compiler = pdfLaTeX.
- Máy cá nhân: `pdflatex main && bibtex main && pdflatex main && pdflatex main`.
- Muốn viết bằng tiếng Anh: trong `preamble.tex` đổi `[english,vietnamese]{babel}` thành `[vietnamese,english]`.
