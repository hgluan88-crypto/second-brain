# Hồ sơ web: yamako.vn

Hồ sơ cho skill `viet-seo`. Lập ngày 15/12/2026 từ trang chủ, trang giới thiệu, trang liên hệ, chân trang, sitemap, một số bài và trang sản phẩm của yamako.vn, cùng các điều anh đã xác nhận trong `CLAUDE.md`, `seo/chien-luoc-6-thang.md`. Sửa cùng ngày sau khi kiểm tra chéo.

Anh xác nhận ngày: **chưa** (cần anh xác nhận các mục đánh dấu "hỏi anh" trước bài đầu tiên).

## 1. Thương hiệu

- Tên thương hiệu: Yamako. Web: yamako.vn (của anh Luận).
- Sản phẩm: áo điều hòa Yamako (các mẫu có danh mục riêng: Super Cooling 12V 20.000mAh, Super Pro 17V 30.000mAh, Hero Light 2025, bản rời), áo sưởi ấm Yamako, phụ kiện (pin, quạt, dây nối, phích cắm, đá khô). Web không bán giày.
- Quan hệ thương hiệu (anh xác nhận 13/11/2026): Yamako là **thương hiệu độc lập, không thuộc chuỗi cửa hàng Vua Bảo Hộ**. Vua Bảo Hộ là **nhà phân phối** Yamako. Trong bài trên yamako.vn, Vua Bảo Hộ chỉ xuất hiện như một điểm bán (nêu tên, không kèm link), không dùng hotline và cửa hàng Vua Bảo Hộ làm liên hệ của hãng.
- Câu giới thiệu hãng: **hỏi anh** (Yamako là thương hiệu của ai, sản xuất ở đâu). Web đang tự gọi là "tổng đại lý", "đơn vị phân phối", có "kí kết chuyển giao thương hiệu công nghệ", chưa khớp với "thương hiệu độc lập". Chưa có câu anh duyệt thì chỉ viết "thương hiệu áo điều hòa, áo sưởi Yamako".
- Web cùng chủ: vuabaoho.com. Chia vai theo mục "Định vị" trong `seo/chien-luoc-6-thang.md`:
  - yamako.vn giữ từ khóa thương hiệu ("Yamako", "áo điều hòa Yamako", "áo sưởi Yamako", tên từng mẫu, bảo hành Yamako, đại lý Yamako) và "mua áo điều hòa ở Hà Nội".
  - Từ khóa chung ("áo điều hòa", "áo điều hòa Nhật Bản", "áo điều hòa cho công nhân"…) và từ khóa Nam Định, Nghệ An là của vuabaoho.com: tra `seo/tu-khoa-muc-tieu.md` trước khi chọn từ khóa.
  - Không chép bài giữa hai web (xem mục 9: hiện đã trùng rất nhiều).

## 2. Thông tin liên hệ dùng trong bài

Theo chân trang yamako.vn (đọc ngày 15/12/2026). Ghi ở phần kết của bài:

- Tên: Yamako
- Địa chỉ: 304 Đường Chiến Thắng, Văn Quán, Hà Đông, Hà Nội. **Hỏi anh**: địa chỉ theo tên phường mới sau sáp nhập năm 2025 để ghi kèm.
- Điện thoại: 0838.828.118
- Email: có ở chân trang và trang /lien-he. **Hỏi anh** có ghi trong bài không.
- Kênh có link trên trang chủ: TikTok @aodieuhoayamako, YouTube @yamakovietnam7672, Facebook, Shopee. **Hỏi anh** kênh nào là kênh chính thức để ghi trong bài.
- Số, nút liên hệ trên web mà bài không dùng:
  - Nút Zalo trên trang chủ dẫn tới một số khác số điện thoại ở chân trang; đó là số cũ mà `seo/gop-bai-ao-dieu-hoa-chi-tiet.md` ghi là không dùng nữa trên vuabaoho.com. **Hỏi anh** số nào ghi trong bài; chưa rõ thì không ghi Zalo.
  - Trang sản phẩm có dòng "Gọi đặt mua 1900.6750". Theo kết quả tìm kiếm, đây là số chăm sóc khách hàng của Sapo, có lẽ là số mặc định của giao diện: không dùng.
  - Trang chủ có link Facebook của đơn vị làm giao diện và tài khoản TikTok @60giay.com: không dùng.

## 3. Cách đăng bài

- Nền tảng: Sapo. Sitemap ngày 15/12/2026 (`/sitemap.xml` chỉ là danh sách sitemap con): 500 bài viết trong hai blog (/tin-tuc, /tin-tuc-moi), 62 sản phẩm (có 4 trang "copy-of-" trùng), 16 danh mục, 16 trang.
- Kết nối đăng bài: chưa có kết nối dùng được. Môi trường có một kết nối Sapo thứ hai nhưng bị từ chối (lỗi 401, ngày 15/12/2026), chưa rõ của web nào: **hỏi anh**. Chưa có kết nối thì giao bài dạng HTML để dán.
- Không dùng `seo/scripts/sapo.py create-article` cho yamako.vn: script đang ghi cứng tác giả "Vua Bảo Hộ", tự gắn tag `seo-tu-dong` và mặc định dùng kho ảnh của vuabaoho.com. Khi có mã API của yamako.vn, phải sửa script cho tác giả và tag theo từng web, và tạo một sản phẩm ẩn làm kho ảnh trên yamako.vn trước. Các biến `SAPO_STORE`, `SAPO_SITE`, `SAPO_BLOG_ID`, `SAPO_KHO_ANH_ID` chỉ đặt ngay trước từng lệnh, không đặt thành biến của môi trường, vì lịch đăng bài vuabaoho.com chạy cùng script. Web có hai blog: **hỏi anh** đăng vào blog nào.
- Giao diện tự lấy tiêu đề làm H1: có (kiểm tra 15/12/2026). Nội dung bài không có thẻ H1. Thân bài nằm trong khối `div.rte`.
- Dữ liệu có cấu trúc giao diện tự sinh: BreadcrumbList (JSON-LD) và Article (microdata: tiêu đề, tác giả, ảnh, ngày đăng, đơn vị đăng). Bài không thêm Article JSON-LD; FAQPage tùy chọn; Product chỉ khi bài nói về một sản phẩm cụ thể.
- Tiêu đề không được có dấu ngoặc kép ("): giao diện chèn tiêu đề vào BreadcrumbList và Article mà không thoát ký tự, làm hỏng schema.
- Tên tác giả hiện ngay dưới tiêu đề, là tên tài khoản Sapo đăng bài.

## 4. Giọng văn

- Xưng hô: trang giới thiệu dùng "bạn". **Hỏi anh** muốn dùng "bạn" hay "anh chị".
- Tác giả: trang giới thiệu có câu chuyện người sáng lập (kể ở ngôi thứ nhất, từng sống và làm việc tại Nhật Bản), không nêu tên. Bài hiện ghi tác giả theo tài khoản đăng bài, không thống nhất. **Hỏi anh** người hoặc đơn vị đứng tên tác giả. Đơn vị thì ghi tên đơn vị; nhân viên đứng tên thì chỉ ghi vai trò, tên lưu ở Notion. Không chép tên tài khoản đang hiện dưới bài vào đây.
- Tên sản phẩm trong bài: "áo điều hòa Yamako Super Pro 17V 30.000mAh", "áo điều hòa Yamako Super Cooling 12V 20.000mAh", "áo điều hòa Yamako Hero Light", "áo sưởi Yamako Super Heating 9 vùng sưởi". Không thêm "Nhật Bản", "nhập khẩu" vào tên khi anh chưa gửi giấy tờ xuất xứ, dù tên trên web đang có.

## 5. Trang đích theo nhóm

| Nhóm | Trang đích | Đang hiện? |
|---|---|---|
| Áo điều hòa Yamako | /ao-dieu-hoa-yamako | có trong sitemap 15/12/2026 |
| Áo sưởi ấm Yamako | /ao-suoi-am-yamako | có trong sitemap 15/12/2026 |
| Phụ kiện | /phu-kien, /pin, /quat | có trong sitemap 15/12/2026 |
| Bảo hành | /baohanhaodieuhoa (hiện chỉ là mẫu đăng ký, chưa có điều khoản bảo hành) | có trong sitemap 15/12/2026 |

Kiểm tra mã 200 trước khi đặt link.

## 6. Sổ từ khóa

Chưa lập. Lần đầu viết hoặc lập kế hoạch cho yamako.vn thì liệt kê 500 bài theo nhóm ý định trước (nhiều bài đã trùng ý, xem mục 9). Bài có giá thì ghi "có giá" ở cột ghi chú.

| Từ khóa chính | Trang hoặc bài | Ghi chú |
|---|---|---|

## 7. Điều không được viết

- Mặc định: như mẫu hồ sơ (không bịa giá, khuyến mãi, chính sách, chứng nhận, giải thưởng, số năm, số khách hàng; không gán cho sản phẩm tác dụng chữa, phòng hay giảm nguy cơ bệnh).
- Câu đang có trên web nhưng **cần nguồn độc lập hoặc giấy tờ anh gửi** trước khi đưa vào bài:
  - Xuất xứ: "Nhật Bản" trong tên sản phẩm và danh mục, "Xuất xứ: Nhật Bản", "chất liệu nhập khẩu (hoàn toàn từ) Nhật Bản", "thương hiệu đến từ Nhật Bản", "Tổng đại lý áo điều hòa Nhật Bản Yamako chính hãng Việt Nam". Chỉ ghi theo giấy tờ của hãng.
  - "Đơn vị phân phối áo điều hòa đầu tiên tại Việt Nam", "top 10 thương hiệu quốc gia", "hàng triệu khách hàng", "tổng đại lý", "chuyển giao công nghệ", "kí kết chuyển giao thương hiệu".
  - "Phóng sự VTV đưa tin", "lễ tôn vinh", "đại diện cấp cao từ các nhãn hàng của Nhật", "chuỗi cửa hàng Yamako", "showroom Yamako".
- "Giày bảo hộ nhập khẩu Yamako" (mô tả trang chủ): sai, web không bán giày.
- Chuyện người phát minh áo điều hòa trên trang giới thiệu ("ông Kutoda", "Cool Wear", 1999, 2004) không khớp nguồn độc lập: theo nippon.com và WIPO, áo quạt thương mại đầu tiên (năm 2004) là của ông Hiroshi Ichigaya, cựu kỹ sư Sony, người lập công ty Kuchofuku. Không dùng chuyện trên web làm nguồn.
- Câu về sức khỏe đang có trên web, không đưa vào bài: "lưu thông đường huyết", "giảm các bệnh về hô hấp, viêm phổi, cảm, ho", "giảm nguy cơ say nắng, sốc nhiệt", "ngăn chặn đột quỵ do nóng", "chống sốc nhiệt", "chống cảm cúm", "giảm thiểu nguy cơ viêm", "kháng khuẩn" (khi chưa có kết quả thử nghiệm). Khi chấm bài cũ, sửa các câu này trước.
- Giá, khuyến mãi, bảo hành trên web chưa thống nhất: trang sản phẩm có giá gạch và phần trăm giảm, khối "Nhập mã YAMAKO / đổi trả trong 30 ngày / pin quạt bảo hành lên tới 18 tháng / miễn phí ship từ 1.000.000đ"; trang Hero Light ghi 18 tháng ở khối này nhưng 12 tháng ở phần mô tả; các thẻ chính sách ghi "Nội dung đang được cập nhật". Bài chỉ ghi giá bán đang hiện kèm chữ "tham khảo"; bảo hành, đổi trả chờ anh xác nhận trang chính sách.
- Không viết Yamako thuộc chuỗi cửa hàng Vua Bảo Hộ hay là thương hiệu con của Vua Bảo Hộ.

## 8. Nguồn ảnh thật

- Ảnh sản phẩm trên yamako.vn. Ảnh dùng trong bài phải tải lên kho ảnh Sapo của yamako.vn (nhiều bài hiện đang dùng ảnh nằm ở kho ảnh của vuabaoho.com).
- Google Drive: **hỏi anh** thư mục ảnh Yamako.
- Ảnh không được dùng: ảnh có watermark VUBAHO hoặc logo Vua Bảo Hộ; ảnh catalogue của hãng khác; ảnh đồ họa do AI tạo có chữ sai chính tả hoặc nội dung trái với bài.

## 9. Ghi chú kiểm tra web (15/12/2026)

- Mô tả trang chủ (meta description), og:description và một H1 ẩn trên trang chủ đang ghi "thuộc chuỗi cửa hàng bảo hộ của Vua Bảo Hộ" (sai so với điều anh xác nhận) và "Giày bảo hộ nhập khẩu Yamako" (web không bán giày). Sửa mô tả cửa hàng trong cài đặt Sapo (việc của người).
- **Trùng bài với vuabaoho.com**: 382/500 bài có cùng đường dẫn với một bài trên vuabaoho.com. Các cặp em so đều trùng nội dung; cả hai bản đều đặt canonical về chính mình và để Google lập chỉ mục. Nhiều bài trên yamako.vn dùng ảnh nằm ở kho ảnh của vuabaoho.com. 6 bài nhắm Nam Định, Nghệ An (từ khóa của vuabaoho.com). Cần anh quyết bài nào giữ ở web nào trước khi viết thêm.
- 327/500 bài có ngày cập nhật cuối trong tháng 5–8/2025: số lượng lớn trong thời gian ngắn, nên rà bài trùng ý và nội dung na ná nhau (rủi ro với các đợt cập nhật spam của Google).
- Nhóm bài trùng ý ngay trong yamako.vn (nhận theo đường dẫn, mới mở một phần):
  - Giặt, vệ sinh áo điều hòa: ít nhất 6 bài (/ve-sinh-ao-dieu-hoa, /huong-dan-giat-ao-dieu-hoa-dung-cach, /cach-lam-sach-ao-dieu-hoa-ma-khong-lam-hu-linh-kien, /luu-y-khi-giat-ao-dieu-hoa-tranh-hu-hong-linh-kien-dien-tu, /giat-ao-dieu-hoa-bang-tay-hay-may, /ao-dieu-hoa-ngan-tay-co-the-giat-khong-cach-su-dung-dung-cach).
  - Bảo quản áo điều hòa: /bao-quan-ao-dieu-hoa và /bao-quan-ao-dieu-hoa-1 gần như trùng.
  - Pin (dùng bao lâu, sạc thế nào): ít nhất 6 bài, ví dụ /ao-dieu-hoa-yamako-pin-dung-bao-lau, /ao-dieu-hoa-dung-pin-gi-bao-lau-phai-sac-lai, /ao-dieu-hoa-nen-sac-pin-bao-lau-thi-du, /sac-pin-ao-dieu-hoa-nhu-the-nao-la-dung-cach, /sac-pin-ao-dieu-hoa-dung-cach-chi-tiet-nhat.
- Sitemap có trang thử nghiệm hoặc trang đích na ná nhau (/test, /aosuoiam, /aosuoiam-1, /aosuoiam-2, /aosuoiam-3…) và 4 sản phẩm "copy-of-": nên ẩn hoặc gộp trang không còn dùng.
- Article do giao diện sinh có lỗi: ảnh ghi "https:https://…", ngày dạng "07-08-2025" (không theo chuẩn ISO 8601), mô tả trống; tiêu đề có dấu ngoặc kép làm hỏng BreadcrumbList và Article. Cần sửa trong theme (việc của người).
- Chân trang và nút mạng xã hội: icon Facebook dẫn tới trang của đơn vị làm giao diện; trang chủ có link tài khoản TikTok @60giay.com (hỏi anh có giữ không); icon Instagram (ghi "instgram") dẫn tới YouTube; huy hiệu Bộ Công Thương dẫn tới một link rút gọn của Shopee; có thẻ H3 ẩn chữ "abc"; dòng "Cung cấp bởi Japan". Trang sản phẩm ghi "Gọi đặt mua 1900.6750" (có lẽ số mặc định của Sapo): cần thay bằng số của Yamako. Việc của người.
- Tên tác giả dưới bài là tên tài khoản Sapo đăng bài (có bài ghi "QUÀ TẶNG YAMAKO"): nên thống nhất một tác giả theo mục 4.
- Mã sót khi dán từ ChatGPT (thuộc tính `data-start`, `data-end`) trong bài, ví dụ /ve-sinh-ao-dieu-hoa có 118 chỗ. Có bài dùng ảnh đồ họa do AI tạo, chữ tiếng Việt sai chính tả và các bước trái với bài.

## 10. Kế hoạch nội dung

Chưa lập.
