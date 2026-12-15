---
name: viet-seo
description: Viết bài SEO chuẩn Google và AI (AI Overviews, AI Mode, ChatGPT, Gemini) cho bất kỳ website nào anh Luận đưa ra; chấm và sửa một bài có sẵn, kể cả bài cũ trên vuabaoho.com; hoặc lập cụm chủ đề cho một web. Dùng khi anh nhờ viết, chấm, sửa bài SEO hay lên kế hoạch nội dung cho một tên miền như yamako.vn hoặc web khác. Bài mới cho vuabaoho.com (theo lịch hoặc anh nhờ) dùng skill dang-bai-seo.
---

# Viết SEO cho mọi website

Anh gọi bằng `/viet-seo` kèm tên miền và việc cần làm, hoặc nói tự nhiên. Ví dụ:
- `/viet-seo yamako.vn viết bài: pin áo điều hòa Yamako có mang lên máy bay được không`
- `/viet-seo chấm https://yamako.vn/ve-sinh-ao-dieu-hoa`
- `/viet-seo yamako.vn kế hoạch: áo sưởi ấm`

Đọc trước: `seo/kien-thuc/tan-lam-seo.md` (SEO và GEO năm 2026; ý ghi "kênh cho rằng" là nhận định của kênh, dùng làm gợi ý, không phải quy tắc), `tieu-chi-cham.md` cùng thư mục (bảng chấm), hồ sơ web `seo/web/<tên-miền>.md`.

**vuabaoho.com**: không lập `seo/web/vuabaoho.com.md`, bỏ qua Bước 0.
- Viết bài mới (theo lịch hoặc anh nhờ) và sửa bài do lịch tự động tạo (tag `seo-tu-dong`): skill `dang-bai-seo`.
- Chấm bài cũ, sửa bài cũ khác: chế độ chấm của skill này. Chấm theo các mục và lỗi nghiêm trọng của `seo/tieu-chi-duyet-bai.md` thay cho `tieu-chi-cham.md`; người chấm vẫn trả JSON theo định dạng cuối `tieu-chi-cham.md`, phần điểm từng mục theo các mục của `seo/tieu-chi-duyet-bai.md`. Chỉ sửa trên web khi anh bảo.
- Kế hoạch: gửi anh duyệt rồi mới ghi vào `seo/ke-hoach-noi-dung.md` (lịch 7h50 đọc file này).
- Chỗ nào trong skill nói "hồ sơ web": liên hệ, quan hệ thương hiệu, giao diện xem `CLAUDE.md` (mục "Liên hệ công khai", "Website (Sapo)"); chia vai, việc kỹ thuật xem `seo/chien-luoc.md`, `seo/chien-luoc-6-thang.md`; sổ từ khóa là `seo/tu-khoa-muc-tieu.md`; web cùng chủ là yamako.vn (`seo/web/yamako.vn.md`). Lỗi giao diện và điều mới biết về giao diện chỉ ghi trong báo cáo, đề xuất thêm vào mục 6 "Sửa kỹ thuật" của `seo/chien-luoc-6-thang.md` hoặc mục "Website (Sapo)" của `CLAUDE.md`; anh duyệt mới sửa.

## Ba việc

| Việc | Anh đưa | Em giao |
|---|---|---|
| Viết bài mới | Tên miền + chủ đề hoặc từ khóa | Bài HTML sẵn dán, thông tin SEO, schema, kết quả chấm, gợi ý video và ảnh |
| Chấm và sửa bài có sẵn | Link bài | Điểm từng mục, lỗi, việc cần sửa theo thứ tự tác động, điều cần anh xác nhận, lỗi giao diện; bản viết lại nếu anh muốn |
| Kế hoạch cụm chủ đề | Tên miền + nhóm sản phẩm | Trang trụ cột, bài vệ tinh, mỗi từ khóa một trang |

## Nguyên tắc cho mọi web

1. **Không bịa.** Điều gì không kiểm chứng được thì không viết. Giá: chỉ ghi giá bán đang hiện trên trang sản phẩm, kèm chữ "tham khảo", tháng năm và link về trang sản phẩm. Không ghi giá gạch, phần trăm giảm, quà tặng, mã giảm giá, miễn phí giao hàng. Bảo hành, đổi trả chỉ ghi theo trang chính sách anh xác nhận, kèm ngày đọc.
2. **Mỗi ý định tìm kiếm chỉ một trang**, tính cả web cùng chủ (ví dụ yamako.vn và vuabaoho.com). Đã có bài cùng ý định thì sửa bài cũ, không viết bài mới. Không chép bài giữa hai web.
3. **Viết cho người đọc trước.** Cấu trúc dễ trích dẫn (trả lời thẳng, đoạn ngắn) là để người đọc nhanh; không băm nhỏ, không nhồi từ khóa hay tên thương hiệu để chiều AI. Google không đòi mẹo riêng cho AI; nền vẫn là SEO chuẩn.
4. **Có điều chỉ web này nói được**: kinh nghiệm thật, ảnh thật, dữ liệu riêng. Không có thì báo anh, không bịa trải nghiệm.
5. **Ảnh thật.** Không ảnh kho, không ảnh AI giả làm ảnh thật, không ảnh của web khác, không ảnh có watermark hay logo của web, cửa hàng khác đóng lên ảnh (logo của hãng in trên sản phẩm thì không tính).
6. **Thông tin liên hệ và quan hệ thương hiệu đúng hồ sơ web.**
7. **Không tự đăng, không tự sửa bài đang hiện.** Chỉ tạo bản nháp ẩn khi web có kết nối đăng bài; đăng hay sửa bài trên web khi anh bảo.
8. **Repo để public**: không ghi mã API, mật khẩu, dữ liệu nội bộ (doanh thu, lương) vào repo, hồ sơ web hay bài viết; không ghi tên, số điện thoại cá nhân hay thông tin khác của nhân viên vào repo.

**Lưu trữ.** Bài viết làm trong thư mục tạm của phiên (scratchpad), không đưa vào repo. Hồ sơ web, sổ từ khóa, kế hoạch nội dung là file trong repo: sửa xong thì báo anh phần thay đổi. Anh đồng ý mới commit, push lên nhánh làm việc và mở yêu cầu gộp (pull request) vào nhánh mặc định của repo (nhánh mà phiên mới tải về), để các phiên sau đọc được. Chưa commit thì ghi rõ trong báo cáo là thay đổi chưa được lưu. Web không phải của anh (khách, đối tác): ghi chú kiểm tra và kế hoạch nội dung lưu ở Notion hoặc thư mục tạm, không đưa vào repo khi repo còn để public.

## Bước 0. Hồ sơ web

1. Có `seo/web/<tên-miền>.md` thì đọc. Mục ghi "hỏi anh" mà việc cần đến:
   - Viết bài: hỏi anh trước khi viết.
   - Chấm bài: không dừng chờ. Chấm theo điều đọc được, ghi riêng mục "cần anh xác nhận" (điều gì, ảnh hưởng mục chấm nào, điểm đổi thế nào nếu anh trả lời khác).
2. Chưa có thì lập hồ sơ trước:
   - Web không phải của anh (khách, đối tác): hỏi anh trước khi lập hồ sơ trong repo. Ghi chú kiểm tra và kế hoạch nội dung của web đó lưu ở Notion hoặc thư mục tạm, không đưa vào repo khi repo còn để public.
   - Đọc trang chủ, giới thiệu, liên hệ, chân trang, vài bài blog và sitemap bằng `curl -sL -A "Mozilla/5.0 ..."` (nhiều web chặn User-Agent mặc định). `/sitemap.xml` thường chỉ là danh sách sitemap con: mở tiếp các sitemap con (trên Sapo: `sitemap_blogs_1.xml`, `sitemap_products_1.xml`…).
   - Mạng của môi trường chặn tên miền đó (proxy trả 403) thì đề nghị thêm đúng tên miền ấy vào môi trường; anh bấm duyệt rồi làm tiếp.
   - Mở 2–3 bài để biết giao diện tự làm gì: có tự lấy tiêu đề làm H1 không, tự sinh dữ liệu có cấu trúc nào (JSON-LD hay microdata) và có lỗi không, tên tác giả hiện thế nào. Ghi vào mục 3 hồ sơ; lỗi của giao diện ghi vào mục 9. Không ghi tên người hay số điện thoại cá nhân; chỉ ghi kiểu "tác giả đang hiện tên tài khoản đăng bài".
   - Chép `ho-so-web-mau.md` (cùng thư mục) thành `seo/web/<tên-miền>.md`, chỉ ghi điều đọc được hoặc anh nói, chưa rõ thì ghi "chưa rõ".
   - Gửi anh tóm tắt 4–6 dòng (thương hiệu, quan hệ với thương hiệu khác, liên hệ, người đứng tên tác giả, nền tảng web) và hỏi điểm chưa rõ. Ghi ngày anh xác nhận vào hồ sơ, lưu theo đoạn "Lưu trữ".

## Bước 1. Ý định tìm kiếm và câu hỏi nối tiếp

1. Chốt từ khóa chính (cụm người dùng thật sự gõ hoặc hỏi) và ý định: tìm hiểu, so sánh, mua, tìm cửa hàng.
   - Ý định mua hoặc tìm cửa hàng ("mua", "giá", "ở đâu", kèm tên tỉnh): Google ưu tiên trang sản phẩm, danh mục, trang cửa hàng. Đề xuất anh làm hoặc sửa trang đó thay vì viết bài blog nhắm thẳng từ khóa ấy.
2. Xem các trang đang nói về từ khóa chính và 1–2 biến thể bằng WebSearch: viết dạng gì, cùng nói gì, còn thiếu gì. WebSearch không phải kết quả Google Việt Nam: không kết luận thứ hạng từ đây; thứ hạng thật lấy từ Search Console khi có.
3. Liệt kê 3–5 **câu hỏi nối tiếp** người đọc sẽ hỏi sau câu hỏi chính (giá, cách chọn, so sánh, lỗi hay gặp, dùng và bảo quản, mua ở đâu). Bài trả lời các câu đó; câu nào đủ lớn để thành bài riêng thì ghi vào kế hoạch.
4. Chốt **điều chỉ web này nói được**: kinh nghiệm tư vấn, bán hàng, ảnh tự chụp, số liệu riêng được phép công bố, tình huống khách thật (không nêu tên khách). Thiếu thì ghi vào mục "cần anh bổ sung" của báo cáo.

## Bước 2. Chống trùng bài

- Tìm bài trùng bằng sitemap trước: tải sitemap bài viết của web (`/sitemap.xml`, rồi các sitemap con của blog; trên Sapo là `sitemap_blogs_1.xml`). Lọc đường dẫn theo từ gốc của từ khóa và biến thể (ví dụ: ve-sinh, giat, lam-sach, bao-quan), mở bài nghi trùng để đọc tiêu đề và ý chính. Sau đó tra sổ từ khóa (mục 6 hồ sơ web). Tìm `site:<tên-miền> <từ khóa>` chỉ để tham khảo: không thấy kết quả thì chưa kết luận là không có bài trùng.
- Web cùng chủ (hồ sơ web ghi, ví dụ yamako.vn và vuabaoho.com): làm như trên với sitemap của web kia. Web kia đã có bài cùng ý định thì chia theo phần chia vai trong hồ sơ web, mục "Định vị" trong `seo/chien-luoc-6-thang.md` và `seo/tu-khoa-muc-tieu.md`; chưa rõ thì hỏi anh. Không chép, không viết lại câu chữ của bài bên kia.
- Đã có bài cùng ý định trên chính web: chuyển sang chế độ chấm và sửa bài đó.

## Bước 3. Thu thập dữ liệu

- Thông số: trang sản phẩm của chính web, ghi "theo thông số của hãng". Giá: theo nguyên tắc 1.
- Câu khẳng định của chính web (xuất xứ, "đầu tiên", giải thưởng, báo đài đưa tin, lịch sử ngành…) chỉ dùng khi có nguồn độc lập hoặc giấy tờ anh gửi.
- Quy định, tiêu chuẩn, số liệu ngành: văn bản gốc hoặc nguồn chính thức, ghi link. Văn bản pháp luật kiểm tra còn hiệu lực.
- Nguồn bị mạng chặn (proxy trả 403): đề nghị anh mở đúng tên miền đó một lần (ví dụ vbpl.vn, thuvienphapluat.vn). Chưa mở được thì chỉ dẫn điều đọc được trong kết quả WebSearch, ghi "đối chiếu qua kết quả tìm kiếm" trong ghi chú nguồn, và không khẳng định văn bản còn hiệu lực.
- Ảnh: ảnh sản phẩm của web, ảnh anh gửi, Google Drive của anh nếu có connector (xem ảnh trước khi dùng để alt mô tả đúng cái nhìn thấy). Web không phải vuabaoho.com thì không dùng ảnh có watermark hay logo của web khác, kể cả ảnh Vua Bảo Hộ (chữ VUBAHO).

## Bước 4. Dàn ý

- Tiêu đề nói rõ người đọc được gì, có từ khóa chính.
- Mở bài 2–3 câu trả lời thẳng câu hỏi chính.
- 4–7 mục H2, ưu tiên đặt theo câu hỏi thật; mỗi mục mở bằng câu trả lời 1–2 câu rồi mới giải thích.
- Một đoạn kinh nghiệm thực tế có dữ liệu riêng của web.
- Bảng khi so sánh, danh sách khi liệt kê bước.
- Câu hỏi thường gặp 4–6 câu, chọn từ các câu hỏi nối tiếp.
- Kết bài: hành động tiếp theo (gọi, nhắn, ghé cửa hàng, xem sản phẩm, xin báo giá) và thông tin liên hệ theo hồ sơ web (tên, điện thoại, địa chỉ hoặc link trang liên hệ). Liên hệ ở chân trang của giao diện không thay được phần này.
- Bài dạng Top hoặc so sánh: theo mục "Bài dạng Top và so sánh" trong `tieu-chi-cham.md`.

## Bước 5. Viết

- Giọng văn, xưng hô, thuật ngữ, tên sản phẩm theo hồ sơ web. Câu ngắn, rõ; không sáo rỗng, không phóng đại.
- Độ dài theo nhu cầu của câu hỏi, thường 900–1.800 chữ; không độn chữ.
- Từ khóa chính có trong tiêu đề, 100 chữ đầu, ít nhất một H2 và mô tả SEO, dùng tự nhiên. Tên thương hiệu đi cùng chủ đề ngành ở mở bài hoặc đoạn kinh nghiệm, và ở phần liên hệ.
- 2–4 link nội bộ tới trang đang hiện (`curl -s -o /dev/null -w "%{http_code}"` phải ra 200), có link về trang đích của nhóm. Link ra ngoài chỉ tới nguồn gốc của số liệu, quy định.
- Ảnh trong `<figure>`, alt tả cụ thể (màu, chất liệu, chi tiết), tên file không dấu theo nội dung, có `width`, `height`; ảnh đầu `loading="eager"`, các ảnh sau `lazy`. Ảnh tải lên kho ảnh của chính web đó, không dùng link ảnh nằm ở web khác.
- Không có thẻ `<h1>` trong nội dung nếu giao diện tự lấy tiêu đề làm H1 (hồ sơ web ghi; chưa rõ thì bỏ H1).
- Tiêu đề không dùng dấu ngoặc kép ("): nhiều giao diện chèn tiêu đề vào schema mà không thoát ký tự, làm hỏng schema.
- Dữ liệu có cấu trúc (JSON-LD ở cuối bài), chỉ đánh dấu điều hiện trên trang:
  - `Article` (headline, image, author có `@type` đúng: Person cho người, Organization cho đơn vị, kèm `url` trang giới thiệu tác giả ở mục 4 hồ sơ web; datePublished, dateModified, publisher), trừ khi giao diện đã tự sinh Article (hồ sơ web mục 3 ghi).
  - `Product` chỉ khi bài nói về một sản phẩm cụ thể (ví dụ bài đánh giá một mẫu).
  - `FAQPage` cho phần câu hỏi: tùy chọn. Từ 07/05/2026 Google không còn hiện kết quả dạng hỏi đáp; để lại không có hại nhưng không tạo hiển thị gì trên Google.
  - Không cần `HowTo`: Google bỏ kết quả dạng hướng dẫn từ 9/2023.
  - Ngày theo ISO 8601 (ví dụ 2026-12-15). datePublished, dateModified ghi đúng ngày anh đăng hoặc sửa; giao bài để dán thì nhắc anh sửa ngày khi đăng.
- HTML sạch: không còn thuộc tính `data-start`, `data-end` (dán từ ChatGPT), style và thẻ thừa (dán từ Word).
- Thông tin SEO: tiêu đề dưới 70 ký tự; meta title dưới 60; meta description 140–160; đường dẫn không dấu, gạch nối, dưới 70 ký tự; tóm tắt 1–2 câu.
- Trước khi chấm, ghi `thong-tin-seo.md` trong thư mục tạm: từ khóa chính, tiêu đề, meta title, meta description, đường dẫn, tóm tắt, 1–3 ý video.

## Bước 6. Duyệt (tối đa 3 vòng)

Chấm theo `tieu-chi-cham.md` bằng **hai agent riêng, lần lượt**:
1. **Agent kiểm tra** (biên tập viên khó tính): đưa đường dẫn bảng chấm, hồ sơ web, file bài, `thong-tin-seo.md` và ghi chú nguồn. Yêu cầu kiểm chứng bằng WebSearch mọi số liệu, quy định, tiêu chuẩn (ghi URL), kiểm tra link trả 200, rồi trả JSON đúng định dạng cuối bảng chấm. Nguồn chưa mở được trang gốc thì ghi "đối chiếu qua kết quả tìm kiếm", không tính là đã đọc trang gốc.
2. **Agent phản biện**: nhận bài, `thong-tin-seo.md` và kết quả của agent kiểm tra, tự kiểm chứng lại từng lỗi nghiêm trọng (người trước có thể nhầm), chỉ giữ lỗi chắc chắn, chấm lại. Kết quả cuối là của agent phản biện.

Đạt khi từ 85 điểm và không có lỗi nghiêm trọng. Chưa đạt thì sửa, chấm lại cả hai agent. Sau 3 vòng vẫn chưa đạt: vẫn giao bài, ghi rõ chưa đạt và lý do. Người chấm chỉ góp ý: điều trái với dữ liệu đã kiểm chứng thì giữ bản đúng, ghi lý do.

## Bước 7. Giao bài

1. Ghi vào thư mục tạm của phiên:
   - `bai.html`: nội dung bài sẵn dán vào trình soạn thảo HTML của web, đã gắn schema.
   - `thong-tin-seo.md`: cập nhật bản đã ghi ở bước 5 theo bài cuối, thêm tag, ảnh đại diện và alt, link nội bộ, nguồn tham khảo, điểm và người chấm.
2. Gửi anh hai file. Web có kết nối đăng bài (hồ sơ web ghi): tạo bài ở chế độ ẩn để anh xem; chỉ đăng khi anh bảo.
3. Kèm phần **đưa bài ra ngoài web** (để được AI nhắc tên, không chỉ để lên top):
   - 1–3 ý video ngắn TikTok hoặc YouTube từ bài: câu mở đầu, 3 ý chính, cảnh cần quay thật.
   - Ảnh nên chụp thêm.
   - Ngày nên làm mới bài: bài chủ lực 3 tháng một lần; bài có giá, quy định thì làm mới khi có thay đổi; bài khác 6–12 tháng. Chỉ đổi ngày cập nhật khi nội dung đổi thật.

## Bước 8. Báo cáo

Ngắn, tiếng Việt, xưng "em" gọi "anh": tiêu đề, từ khóa chính, điểm và người chấm, lỗi đã sửa, điều cần anh bổ sung (trải nghiệm thật, ảnh, xác nhận thông tin), file đã gửi, gợi ý video, ngày làm mới. Khi anh đồng ý đăng: thêm từ khóa và đường dẫn vào sổ từ khóa của hồ sơ web (bài có giá thì ghi "có giá" ở cột ghi chú để rà lại mỗi tháng), lưu theo đoạn "Lưu trữ".

## Chế độ chấm và sửa bài có sẵn

1. **Tải và tách bài.** Tải trang vào thư mục tạm bằng `curl -sL -A "Mozilla/5.0 ..."`. Lấy ra: tiêu đề, meta title, meta description, ngày đăng hoặc cập nhật, tác giả, và phần nội dung bài tách khỏi giao diện (trên Sapo thường là khối `div.rte`): mọi heading H1–H6 theo thứ tự, ảnh và alt, link trong bài. H1 do giao diện sinh từ tiêu đề bài thì tính là H1 của bài. Heading và link của menu, cột bên, "Tin liên quan", khung bình luận, chân trang không tính cho bài.
   - Dữ liệu có cấu trúc: cả JSON-LD (JSON hợp lệ) và microdata (`itemscope`, `itemprop`). Kiểm tra giá trị: ngày theo ISO 8601 (ví dụ 2025-08-07), URL ảnh mở được, tác giả đúng hồ sơ web. Ghi rõ phần nào do giao diện sinh. Giao diện đã sinh Article thì không đề xuất thêm Article JSON-LD; Article của giao diện sai thì đề xuất sửa trong giao diện (sửa một lần cho mọi bài) và ghi vào mục 9 hồ sơ web.
   - Mở xem từng ảnh, đọc chữ trong ảnh.
   - Tìm mã sót: `data-start`, `data-end`, style dán từ Word, ghi chú nội bộ.
2. **Từ khóa và bài trùng.** Xác định từ khóa chính của bài theo tiêu đề, đường dẫn, thẻ keywords. Chưa chắc thì chọn theo tiêu đề và ghi vào mục cần anh xác nhận, không dừng chờ. Làm Bước 1 (ý định, câu hỏi nối tiếp) và Bước 2 (bài trùng) cho từ khóa đó, gồm cả web cùng chủ: mở bài cùng đường dẫn ở web kia; thân bài giống nhau thì ghi lỗi nghiêm trọng "trùng nội dung với <web kia>". Thấy bài cùng ý định thì không chuyển sang chấm bài kia: ghi cả nhóm vào lỗi trùng ý định, cách xử lý theo mục 5 (Giao) của chế độ này.
3. **Chấm một lượt** bằng hai agent như Bước 6, theo bảng chấm của web (vuabaoho.com: `seo/tieu-chi-duyet-bai.md`; web khác: `tieu-chi-cham.md`). Đưa cho agent: file HTML đã tải, bản trích nội dung, kết quả tra ý định và bài trùng (thay cho file bài và ghi chú nguồn). Chế độ này không có vòng sửa; chỉ khi anh bảo viết lại mới chấm bản viết lại theo Bước 6.
4. **Lỗi giao diện.** Lỗi của giao diện hoặc toàn web (dữ liệu có cấu trúc do giao diện sinh, menu, chân trang, tên tác giả mặc định của tài khoản đăng bài): không trừ điểm bài, liệt kê riêng trong báo cáo, đề xuất ghi vào mục 9 hồ sơ web. Điều mới biết về giao diện (có tự sinh H1 không, sinh schema nào) đề xuất ghi vào mục 3. Không ghi tên người hay số điện thoại cá nhân vào hồ sơ.
5. **Giao** trong thư mục tạm: `cham-bai.md` (điểm từng mục, lỗi nghiêm trọng, 5–10 việc sửa theo thứ tự tác động, cần anh xác nhận, lỗi giao diện) và JSON của người chấm.
   - Bài trùng ý định với bài khác: đề xuất một bài chính cho ý định đó, theo Search Console nếu có và theo chia vai trong hồ sơ web. Trùng trong cùng web: đưa ý hay sang bài chính, ẩn bài còn lại, chuyển hướng 301. Trùng với web cùng chủ: sửa bài cho đúng vai của web (ví dụ trên yamako.vn viết riêng cho áo Yamako); chỉ chuyển hướng sang web kia khi anh quyết. Bài kia ở vuabaoho.com thì đối chiếu `seo/gop-bai-ao-dieu-hoa.md`. Chưa xem Search Console thì chỉ đề xuất, chưa gộp. Anh quyết từng nhóm.
   - Anh muốn viết lại thì giao `bai.html` để anh xem và dán, ghi ngày cập nhật. Chỉ giữ nguyên đường dẫn cũ khi bài được giữ làm bài chính. Không sửa thẳng bài đang hiện khi anh chưa duyệt bản viết lại.

## Chế độ kế hoạch cụm chủ đề

1. Liệt kê câu hỏi khách hỏi theo hành trình: tìm hiểu, so sánh, chọn, mua, dùng, bảo quản, bảo hành. Nguồn: WebSearch, gợi ý tìm kiếm, câu khách hỏi thật (anh hoặc nhân viên cung cấp).
2. Gom thành cụm: một trang trụ cột (thường là danh mục hoặc hướng dẫn tổng) và 6–15 bài vệ tinh; mỗi bài một ý định, link về trang trụ cột và link qua lại khi liên quan.
3. Bảng kế hoạch: tiêu đề dự kiến, từ khóa chính, câu hỏi nối tiếp, dạng nội dung, trang đích để link, dữ liệu riêng cần có, mức ưu tiên (mùa vụ, doanh thu).
4. Đối chiếu bài đã có trên web và web cùng chủ (như Bước 2) để không trùng. Ghi vào mục "Kế hoạch nội dung" của hồ sơ web (vuabaoho.com: gửi anh duyệt rồi ghi vào `seo/ke-hoach-noi-dung.md`; web không phải của anh: lưu ở Notion hoặc thư mục tạm, không đưa vào repo), lưu theo đoạn "Lưu trữ".

## Không làm

- Đăng, sửa, xóa bài, sản phẩm, cài đặt trên web khi anh chưa bảo.
- Mua bán link, thuê đánh giá, viết đánh giá hay lời khen giả, tạo hàng loạt trang chỉ đổi tên tỉnh hay từ khóa.
- Chép nội dung của web khác, kể cả web cùng chủ, kể cả viết lại câu chữ; dùng ảnh của web khác.
- Dùng `seo/scripts/sapo.py create-article` cho web không phải vuabaoho.com: script ghi cứng tác giả "Vua Bảo Hộ", tự gắn tag `seo-tu-dong` và mặc định dùng kho ảnh của vuabaoho.com.
- Ghi mã API, mật khẩu, dữ liệu nội bộ vào repo, hồ sơ web hay bài viết.
