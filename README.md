# Khung LaTeX: Survey "Hallucination trong LLM"

Template ACL (style chính thức từ github.com/acl-org/acl-style-files), bài viết bằng **tiếng Anh**, biên dịch bằng **pdfLaTeX**. Bài trình bày **hai cột** theo đúng template ACL gốc. Hình và bảng rộng dùng `figure*`/`table*` để trải hai cột.

## Cấu trúc thư mục

```
main.tex                  # File ghép chính (chỉ TV1 sửa)
preamble.tex              # Gói lệnh, macro, thuật ngữ dùng chung
references.bib            # 26 bài trong plan + 2 nguồn ví dụ mở bài
acl.sty, acl_natbib.bst   # Style ACL, không sửa
sections/
  00_abstract.tex         # TV1 (viết cuối cùng)
  01_introduction.tex     # TV1  Section 1. Introduction
  02_taxonomy.tex         # TV1  Section 2. Definitions and Taxonomy
  03_causes.tex           # TV2  Section 3. Why LLMs Hallucinate
  04_detection.tex        # TV3  Section 4. Detection
  05_mitigation.tex       # TV4  Section 5. Mitigation (5.1, 5.2, 5.4)
  05_3_rag.tex            # TV5  Section 5.3. RAG (được \input trong 05_mitigation)
  06_benchmarks.tex       # TV5  Section 6. Evaluation and Benchmarks
  07_discussion.tex       # TV2  Section 7. Discussion and Open Challenges
  08_conclusion.tex       # TV1  Section 8. Conclusion
  09_limitations.tex      # TV1  Limitations (không đánh số, chuẩn ACL)
  10_acknowledgments.tex  # TV1  Acknowledgments
tables/
  tab1_taxonomy.tex       # TV1  Bảng 1
  tab2_detection.tex      # TV3  Bảng 2
  tab3_mitigation.tex     # TV4 (+TV5 hàng RAG)  Bảng 3
  tab4_benchmarks.tex     # TV5  Bảng 4
figures/
  fig1_taxonomy.tex       # TV1  Hình 1: cây taxonomy (forest)
  fig2_causes.tex         # TV2  Hình 2: nguyên nhân theo vòng đời (TikZ)
appendix/
  A_methodology.tex       # TV1  Appendix A: Literature Collection
  B_glossary.tex          # TV1  Appendix B: Terminology
```

## Quy tắc

1. Mỗi người chỉ sửa file của mình. Gói lệnh mới thêm vào `preamble.tex` (báo TV1).
2. Chữ xám nghiêng (`\outline{...}`) là dàn ý từ plan; viết đoạn văn thật rồi xóa dòng `\outline` đó.
3. `\TODO{...}` hiện chữ đỏ. Trước khi nộp, đổi `\showtodostrue` thành `\showtodosfalse` trong `preamble.tex`.
4. Tham chiếu chéo bằng `\cref{...}` (tự ra "Section 3", "Table 2"). Nhãn có sẵn: `sec:intro`, `sec:taxonomy`, `sec:causes`, `sec:detection`, `sec:mitigation`, `sec:mitig-rag`, `sec:benchmarks`, `sec:discussion`, `sec:conclusion`, `tab:taxonomy`, `tab:detection`, `tab:mitigation`, `tab:benchmarks`, `fig:taxonomy`, `fig:causes`.
5. Trích dẫn: `\citet{key}` cho "Author (year)", `\citep{key}` cho "(Author, year)". Khóa xem trong `references.bib`.
6. Thuật ngữ: dùng macro `\factuality`, `\faithfulness`, `\rag`... để cả bài gọi cùng một tên.
7. Chế độ review chéo (ẩn tên, có số dòng): đổi `\usepackage[preprint]{acl}` thành `[review]` trong `main.tex`.

## Biên dịch

- Overleaf: tải zip lên (New Project > Upload Project), Menu > Compiler = pdfLaTeX.
- Máy cá nhân: `pdflatex main && bibtex main && pdflatex main && pdflatex main`.
- Ngôn ngữ chính đã đặt là tiếng Anh trong `preamble.tex`, nên không cần bọc mục trong `otherlanguage` hay đặt lại tên `\cref`.
