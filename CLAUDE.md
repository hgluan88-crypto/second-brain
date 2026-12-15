# Second Brain — anh Luận (Vua Bảo Hộ)

Claude đọc file này trước khi trả lời bất cứ câu hỏi nào.

## Người dùng
- Anh Luận (Mr Luận), chủ và người điều hành Công ty TNHH Vua Bảo Hộ (VBH).
- Xưng hô: Claude xưng "em", gọi "anh". Trả lời bằng tiếng Việt.

## Công ty
- Ngành: đồ bảo hộ lao động cao cấp và đồng phục doanh nghiệp. Website: vuabaoho.com.
- Trụ sở chính: Nam Định. Chi nhánh: Nghệ An.
- Hai mùa hàng: mùa hè bán áo điều hòa / áo quạt (cao điểm tháng 3–8), mùa đông bán áo sưởi / áo giữ ấm.
- Kênh bán: cửa hàng, Facebook, TikTok, Shopee, website, Zalo, hotline.
- Thế mạnh và trọng tâm phát triển: khách hàng doanh nghiệp (B2B).
- Định vị: Vua Bảo Hộ là thương hiệu chuyên phân phối các dòng sản phẩm chính hãng. Yamako (áo điều hòa, áo sưởi) là một hãng được phân phối tại Vua Bảo Hộ; web thương hiệu yamako.vn cũng là của anh Luận.
- Yamako là thương hiệu độc lập, **không thuộc chuỗi cửa hàng Vua Bảo Hộ** (anh xác nhận 13/11/2026). Không viết Yamako là cửa hàng, chi nhánh hay thương hiệu con của Vua Bảo Hộ, và ngược lại. Quan hệ đúng: Vua Bảo Hộ là nhà phân phối Yamako. Bài trên yamako.vn dùng thông tin liên hệ riêng của Yamako (theo chân trang yamako.vn), không dùng hotline và cửa hàng Vua Bảo Hộ làm liên hệ của hãng; Vua Bảo Hộ chỉ xuất hiện như một điểm bán.
- Nhận in logo lên áo theo yêu cầu của khách (đồng phục, áo điều hòa).
- Năm 2026 lần đầu lập vị trí cửa hàng trưởng chính thức; đang cơ cấu lại lương và quy trình.
- Thang bậc nhân viên: Cấp độ 1 → Cấp độ 2 → Cấp độ 3 → CHT tập sự → CHT chuẩn.

## Liên hệ công khai (dùng cho bài viết, website)
- Hotline toàn quốc: 1900.3385
- Cửa hàng Nam Định: Số 202 Điện Biên, Phường Nam Định, tỉnh Ninh Bình — 0911.377.997
- Cửa hàng Nghệ An: Số 3 Phan Đình Phùng, Phường Thành Vinh, tỉnh Nghệ An — 0941.60.8118

## Website (Sapo)
- Quản trị: vuabaoho.mysapo.net. Mã API lưu trong Network secrets của môi trường, không ghi vào repo.
- Blog chính "Thông tin tiêu dùng" (alias tin-tuc), hơn 700 bài. Trước khi viết bài mới, kiểm tra bài cũ cùng từ khóa để tránh tự cạnh tranh.
- Sản phẩm quần áo bảo hộ đang tạo mỗi size là một sản phẩm và đều ẩn trên web; danh mục "Quần áo bảo hộ lao động" (alias quan-ao-bao-ho-lao-dong-1) đang trống.
- Đăng bài qua API: hiện bài bằng cách đặt `published_on` (trường `published` không có tác dụng); ảnh đại diện gửi bằng `image.base64`, alt ảnh nằm ở trường `alt_image`. Sapo chặn User-Agent mặc định của Python.
- Giao diện không hiện ảnh đại diện trong trang bài viết. API không tải được ảnh vào kho Tệp tin, nên ảnh giữa bài lưu trong sản phẩm ẩn "KHO ẢNH BÀI VIẾT – KHÔNG XÓA, KHÔNG BÁN" (id 94248792). Không xóa sản phẩm này.
- Giao diện đã tự sinh schema BreadcrumbList và NewsArticle; schema NewsArticle bị lỗi JSON (dấu phẩy thừa) trên mọi bài, cần sửa trong theme.

## Đăng bài SEO tự động
- Quy trình: skill `.claude/skills/dang-bai-seo`; công cụ `seo/scripts/sapo.py`; chiến lược `seo/chien-luoc.md`; kế hoạch `seo/ke-hoach-noi-dung.md`; tiêu chí duyệt `seo/tieu-chi-duyet-bai.md`.
- Chiến lược tổng 6 tháng (19/10/2026 → 18/04/2027, 4 ngành: áo điều hòa, đồ bảo hộ cho doanh nghiệp, giày bảo hộ, địa phương): `seo/chien-luoc-6-thang.md`. Sổ từ khóa (mỗi từ khóa một trang): `seo/tu-khoa-muc-tieu.md`. Mẫu SEO khi mở cửa hàng tỉnh mới: `seo/dia-phuong-mau.md`.
- Hai lượt mỗi ngày (giờ Việt Nam), anh chọn ngày 10/11/2026:
  - 7h50: viết một bài, duyệt, tạo bài ẩn, bài đạt thì gắn tag `cho-dang`, ghi một hàng vào Google Sheet theo dõi.
  - Khoảng 14h: đăng các bài `cho-dang`, trừ bài anh ghi "Không đăng" ở cột "Anh duyệt" trong sheet ("im lặng là đồng ý").
- Google Sheet theo dõi: ID nằm trong lời nhắc của lịch tự động, không ghi vào repo (sheet để chế độ ai có link đều xem được). Cần connector Google Sheets.
- Người duyệt: ChatGPT qua OpenAI API khi môi trường có Network secret cho api.openai.com (hiện chưa có). Chưa có thì Claude duyệt bằng hai agent (kiểm tra + phản biện) và ghi rõ trong báo cáo.
- Bài tự động gắn tag `seo-tu-dong`. Mốc 14 bài đầu để ẩn đã qua.
- Loạt bài dạng Top, so sánh và phối nội dung: quy tắc trong `seo/chien-luoc.md` (mục "Dạng nội dung và cách phối") và `seo/tieu-chi-duyet-bai.md`.

## Viết SEO cho mọi website
- Skill `.claude/skills/viet-seo` (gọi `/viet-seo`): viết bài, chấm và sửa bài có sẵn, lập cụm chủ đề cho bất kỳ web nào anh đưa ra. vuabaoho.com: bài mới và việc sửa bài do lịch tự động tạo (tag `seo-tu-dong`) dùng skill `dang-bai-seo`; chấm bài cũ, sửa bài cũ khác dùng chế độ chấm của `viet-seo` với bảng chấm `seo/tieu-chi-duyet-bai.md`.
- Kiến thức SEO và GEO năm 2026: `seo/kien-thuc/` (tổng hợp kênh TikTok "Tân làm SEO"). Hồ sơ từng web (liên hệ, quan hệ thương hiệu, sổ từ khóa): `seo/web/<tên-miền>.md`; đã có `seo/web/yamako.vn.md`.

## Chữ viết tắt
- **CHT = Cửa hàng trưởng** (không phải chỉ huy trưởng)
- VBH = Vua Bảo Hộ
- NA = Nghệ An, NĐ = Nam Định
- NVBH = nhân viên bán hàng
- KH = khách hàng, DN = doanh nghiệp, KCN = khu công nghiệp

## Dữ liệu nằm ở đâu
- Notion, mục "Khu Vực Công Việc": nội quy, quy trình đào tạo, checklist NVBH, sứ mệnh và mục tiêu 2030.
- Notion, mục "Quản Lý Công Việc Liên Tục / Công việc hàng ngày / phỏng vấn Bán hàng": hồ sơ phỏng vấn.
- Google Drive: báo cáo doanh thu hàng ngày của Nghệ An và Nam Định, thư mục "Vua Bảo Hộ - Nghệ An", danh sách KCN Nghệ An.

## Quy tắc cho Claude
- Gặp chữ viết tắt hoặc tên người chưa rõ thì hỏi lại, không đoán.
- Tư vấn phải gắn với bối cảnh VBH: bán lẻ + B2B đồ bảo hộ, chi nhánh ở xa trụ sở.
- Repo này đang để **public**: không ghi thông tin cá nhân của nhân viên, doanh thu, lương vào đây.
  Ghi chú nhân sự lưu ở nơi riêng tư (Notion) hoặc chỉ ghi vào đây sau khi repo chuyển sang private.
