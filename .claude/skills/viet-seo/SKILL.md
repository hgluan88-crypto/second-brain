---
name: viet-seo
description: Viết bài SEO chuẩn Google và AI (AI Overviews, AI Mode, ChatGPT, Gemini) cho bất kỳ website nào anh Luận đưa ra; chấm và sửa một bài có sẵn; hoặc lập cụm chủ đề cho một web. Dùng khi anh nhờ viết, chấm, sửa bài SEO hay lên kế hoạch nội dung cho một tên miền như yamako.vn hoặc web khác. Lịch tự động và việc đăng bài lên vuabaoho.com dùng skill dang-bai-seo.
---

# Viết SEO cho mọi website

Anh gọi bằng `/viet-seo` kèm tên miền và việc cần làm, hoặc nói tự nhiên. Ví dụ:
- `/viet-seo yamako.vn viết bài: áo điều hòa dùng pin được bao lâu`
- `/viet-seo chấm https://yamako.vn/ve-sinh-ao-dieu-hoa`
- `/viet-seo yamako.vn kế hoạch: áo sưởi ấm`

Đọc trước: `seo/kien-thuc/tan-lam-seo.md` (SEO và GEO năm 2026), `tieu-chi-cham.md` cùng thư mục (bảng chấm), hồ sơ web `seo/web/<tên-miền>.md`.

**vuabaoho.com**: viết và đăng theo skill `dang-bai-seo`, chấm theo `seo/tieu-chi-duyet-bai.md`. Skill này chỉ dùng để góp ý thêm theo `seo/kien-thuc/`, không đổi điểm đạt của web đó.

## Ba việc

| Việc | Anh đưa | Em giao |
|---|---|---|
| Viết bài mới | Tên miền + chủ đề hoặc từ khóa | Bài HTML sẵn dán, thông tin SEO, schema, kết quả chấm, gợi ý video và ảnh |
| Chấm và sửa bài có sẵn | Link bài | Điểm từng mục, lỗi, việc cần sửa theo thứ tự tác động, bản sửa nếu anh muốn |
| Kế hoạch cụm chủ đề | Tên miền + nhóm sản phẩm | Trang trụ cột, bài vệ tinh, mỗi từ khóa một trang |

## Nguyên tắc cho mọi web

1. **Không bịa.** Điều gì không kiểm chứng được thì không viết. Giá lấy từ trang sản phẩm của web, ghi tháng năm.
2. **Mỗi từ khóa chỉ một trang.** Đã có bài cùng ý định thì sửa bài cũ, không viết bài mới.
3. **Viết cho người đọc trước.** Cấu trúc dễ trích dẫn (trả lời thẳng, đoạn ngắn) là để người đọc nhanh; không băm nhỏ, không nhồi từ khóa hay tên thương hiệu để chiều AI. Google không đòi mẹo riêng cho AI; nền vẫn là SEO chuẩn.
4. **Có điều chỉ web này nói được**: kinh nghiệm thật, ảnh thật, dữ liệu riêng. Không có thì báo anh, không bịa trải nghiệm.
5. **Ảnh thật.** Không ảnh kho, không ảnh AI giả làm ảnh thật, không ảnh của web khác.
6. **Thông tin liên hệ và quan hệ thương hiệu đúng hồ sơ web.**
7. **Không tự đăng.** Chỉ tạo bản nháp ẩn khi web có kết nối đăng bài; đăng khi anh bảo.
8. **Repo để public**: không ghi mã API, mật khẩu, dữ liệu nội bộ (doanh thu, lương, thông tin nhân viên) vào repo, hồ sơ web hay bài viết.

Làm việc trong thư mục tạm của phiên (scratchpad). Không commit bài viết vào repo.

## Bước 0. Hồ sơ web

1. Có `seo/web/<tên-miền>.md` thì đọc; các mục ghi "hỏi anh" mà bài cần đến thì hỏi anh trước khi viết.
2. Chưa có thì lập hồ sơ trước:
   - Đọc trang chủ, giới thiệu, liên hệ, chân trang, vài bài blog và `/sitemap.xml` bằng `curl -sL -A "Mozilla/5.0 ..."` (nhiều web chặn User-Agent mặc định).
   - Mạng của môi trường chặn tên miền đó (proxy trả 403) thì đề nghị thêm đúng tên miền ấy vào môi trường; anh bấm duyệt rồi làm tiếp.
   - Chép `ho-so-web-mau.md` (cùng thư mục) thành `seo/web/<tên-miền>.md`, chỉ ghi điều đọc được hoặc anh nói, chưa rõ thì ghi "chưa rõ".
   - Gửi anh tóm tắt 4–6 dòng (thương hiệu, quan hệ với thương hiệu khác, liên hệ, người đứng tên tác giả, nền tảng web) và hỏi điểm chưa rõ. Ghi ngày anh xác nhận vào hồ sơ.

## Bước 1. Ý định tìm kiếm và câu hỏi nối tiếp

1. Chốt từ khóa chính (cụm người dùng thật sự gõ hoặc hỏi) và ý định: tìm hiểu, so sánh, mua, tìm cửa hàng.
   - Ý định mua hoặc tìm cửa hàng ("mua", "giá", "ở đâu", kèm tên tỉnh): Google ưu tiên trang sản phẩm, danh mục, trang cửa hàng. Đề xuất anh làm hoặc sửa trang đó thay vì viết bài blog nhắm thẳng từ khóa ấy.
2. Tìm từ khóa chính và 1–2 biến thể bằng WebSearch: các trang đứng đầu viết dạng gì, cùng nói gì, còn thiếu gì.
3. Liệt kê 3–5 **câu hỏi nối tiếp** người đọc sẽ hỏi sau câu hỏi chính (giá, cách chọn, so sánh, lỗi hay gặp, dùng và bảo quản, mua ở đâu). Bài trả lời các câu đó; câu nào đủ lớn để thành bài riêng thì ghi vào kế hoạch.
4. Chốt **điều chỉ web này nói được**: kinh nghiệm tư vấn, bán hàng, ảnh tự chụp, số liệu riêng được phép công bố, tình huống khách thật (không nêu tên khách). Thiếu thì ghi vào mục "cần anh bổ sung" của báo cáo.

## Bước 2. Chống trùng bài

- Tìm bài cũ cùng ý định: sitemap của web, sổ từ khóa trong hồ sơ web, WebSearch `site:<tên-miền> <từ khóa>`.
- Hai web cùng chủ (ví dụ yamako.vn và vuabaoho.com) không viết hai bài cùng ý định: tra `seo/tu-khoa-muc-tieu.md` và phần chia vai trong hồ sơ web.
- Đã có bài cùng ý định: chuyển sang chế độ chấm và sửa bài đó.

## Bước 3. Thu thập dữ liệu

- Thông số, giá: trang sản phẩm của chính web.
- Quy định, tiêu chuẩn, số liệu ngành: văn bản gốc hoặc nguồn chính thức, ghi link. Văn bản pháp luật kiểm tra còn hiệu lực.
- Ảnh: ảnh sản phẩm của web, ảnh anh gửi, Google Drive của anh nếu có connector (xem ảnh trước khi dùng để alt mô tả đúng cái nhìn thấy).

## Bước 4. Dàn ý

- Tiêu đề nói rõ người đọc được gì, có từ khóa chính.
- Mở bài 2–3 câu trả lời thẳng câu hỏi chính.
- 4–7 mục H2, ưu tiên đặt theo câu hỏi thật; mỗi mục mở bằng câu trả lời 1–2 câu rồi mới giải thích.
- Một đoạn kinh nghiệm thực tế có dữ liệu riêng của web.
- Bảng khi so sánh, danh sách khi liệt kê bước.
- Câu hỏi thường gặp 4–6 câu, chọn từ các câu hỏi nối tiếp.
- Kết bài: hành động tiếp theo theo hồ sơ web (gọi, nhắn, ghé cửa hàng, xem sản phẩm, xin báo giá).
- Bài dạng Top hoặc so sánh: theo mục "Bài dạng Top và so sánh" trong `tieu-chi-cham.md`.

## Bước 5. Viết

- Giọng văn, xưng hô, thuật ngữ theo hồ sơ web. Câu ngắn, rõ; không sáo rỗng, không phóng đại.
- Độ dài theo nhu cầu của câu hỏi, thường 900–1.800 chữ; không độn chữ.
- Từ khóa chính có trong tiêu đề, 100 chữ đầu, ít nhất một H2 và mô tả SEO, dùng tự nhiên. Tên thương hiệu đi cùng chủ đề ngành ở mở bài hoặc đoạn kinh nghiệm, và ở phần liên hệ.
- 2–4 link nội bộ tới trang đang hiện (`curl -s -o /dev/null -w "%{http_code}"` phải ra 200), có link về trang đích của nhóm. Link ra ngoài chỉ tới nguồn gốc của số liệu, quy định.
- Ảnh trong `<figure>`, alt tả cụ thể (màu, chất liệu, chi tiết), tên file không dấu theo nội dung, có `width`, `height`; ảnh đầu `loading="eager"`, các ảnh sau `lazy`.
- Không có thẻ `<h1>` trong nội dung nếu giao diện tự lấy tiêu đề làm H1 (hồ sơ web ghi; chưa rõ thì bỏ H1).
- Schema JSON-LD ở cuối bài: `Article` (headline, author theo hồ sơ web, datePublished, dateModified, publisher) và `FAQPage` cho phần câu hỏi; `HowTo`, `Product` chỉ khi đúng loại nội dung. Chỉ đánh dấu điều hiện trên trang. Bỏ `Article` nếu giao diện đã tự sinh.
- Thông tin SEO: tiêu đề dưới 70 ký tự; meta title dưới 60; meta description 140–160; đường dẫn không dấu, gạch nối, dưới 70 ký tự; tóm tắt 1–2 câu.

## Bước 6. Duyệt (tối đa 3 vòng)

Chấm theo `tieu-chi-cham.md` bằng **hai agent riêng, lần lượt**:
1. **Agent kiểm tra** (biên tập viên khó tính): đưa đường dẫn bảng chấm, hồ sơ web, file bài và ghi chú nguồn. Yêu cầu kiểm chứng bằng WebSearch mọi số liệu, quy định, tiêu chuẩn (ghi URL), kiểm tra link trả 200, rồi trả JSON đúng định dạng cuối bảng chấm.
2. **Agent phản biện**: nhận bài và kết quả của agent kiểm tra, tự kiểm chứng lại từng lỗi nghiêm trọng (người trước có thể nhầm), chỉ giữ lỗi chắc chắn, chấm lại. Kết quả cuối là của agent phản biện.

Đạt khi từ 85 điểm và không có lỗi nghiêm trọng. Chưa đạt thì sửa, chấm lại cả hai agent. Sau 3 vòng vẫn chưa đạt: vẫn giao bài, ghi rõ chưa đạt và lý do. Người chấm chỉ góp ý: điều trái với dữ liệu đã kiểm chứng thì giữ bản đúng, ghi lý do.

## Bước 7. Giao bài

1. Ghi vào thư mục tạm của phiên:
   - `bai.html`: nội dung bài sẵn dán vào trình soạn thảo HTML của web, đã gắn schema.
   - `thong-tin-seo.md`: tiêu đề, meta title, meta description, đường dẫn, tóm tắt, tag, ảnh đại diện và alt, link nội bộ, nguồn tham khảo, điểm và người chấm.
2. Gửi anh hai file. Web có kết nối đăng bài (hồ sơ web ghi): tạo bài ở chế độ ẩn để anh xem; chỉ đăng khi anh bảo.
3. Kèm phần **đưa bài ra ngoài web** (để được AI nhắc tên, không chỉ để lên top):
   - 1–3 ý video ngắn TikTok hoặc YouTube từ bài: câu mở đầu, 3 ý chính, cảnh cần quay thật.
   - Ảnh nên chụp thêm.
   - Ngày nên làm mới bài: bài chủ lực 3 tháng một lần; bài có giá, quy định thì làm mới khi có thay đổi; bài khác 6–12 tháng.

## Bước 8. Báo cáo

Ngắn, tiếng Việt, xưng "em" gọi "anh": tiêu đề, từ khóa chính, điểm và người chấm, lỗi đã sửa, điều cần anh bổ sung (trải nghiệm thật, ảnh, xác nhận thông tin), file đã gửi, gợi ý video, ngày làm mới. Khi anh đồng ý đăng: thêm từ khóa và đường dẫn vào sổ từ khóa của hồ sơ web.

## Chế độ chấm và sửa bài có sẵn

1. Tải bài. Lấy ra: tiêu đề, meta title, meta description, H1–H3, nội dung chính, ảnh và alt, link, schema JSON-LD (kiểm tra JSON hợp lệ), ngày đăng hoặc cập nhật, tác giả.
2. Chấm theo bảng bằng hai agent như bước 6; thêm phần kỹ thuật: độ dài tiêu đề và mô tả, cấp heading, link hỏng, schema lỗi, ảnh thiếu alt.
3. Giao: điểm từng mục, lỗi nghiêm trọng, 5–10 việc sửa xếp theo tác động. Anh muốn thì viết lại phần cần sửa, **giữ nguyên đường dẫn cũ** để không mất thứ hạng, ghi ngày cập nhật.

## Chế độ kế hoạch cụm chủ đề

1. Liệt kê câu hỏi khách hỏi theo hành trình: tìm hiểu, so sánh, chọn, mua, dùng, bảo quản, bảo hành. Nguồn: WebSearch, gợi ý tìm kiếm, câu khách hỏi thật (anh hoặc nhân viên cung cấp).
2. Gom thành cụm: một trang trụ cột (thường là danh mục hoặc hướng dẫn tổng) và 6–15 bài vệ tinh; mỗi bài một ý định, link về trang trụ cột và link qua lại khi liên quan.
3. Bảng kế hoạch: tiêu đề dự kiến, từ khóa chính, câu hỏi nối tiếp, dạng nội dung, trang đích để link, dữ liệu riêng cần có, mức ưu tiên (mùa vụ, doanh thu).
4. Ghi vào mục "Kế hoạch nội dung" của hồ sơ web; đối chiếu bài đã có để không trùng.

## Không làm

- Đăng, sửa, xóa bài, sản phẩm, cài đặt trên web khi anh chưa bảo.
- Mua bán link, thuê đánh giá, viết đánh giá hay lời khen giả, tạo hàng loạt trang chỉ đổi tên tỉnh hay từ khóa.
- Chép nội dung của web khác, kể cả viết lại câu chữ; dùng ảnh của web khác.
- Ghi mã API, mật khẩu, dữ liệu nội bộ vào repo, hồ sơ web hay bài viết.
