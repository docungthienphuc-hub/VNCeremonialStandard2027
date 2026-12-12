# VNCeremonialStandard2027 — Bộ Thư Viện Swift Chuẩn Hóa 21 Danh Mục Mâm Cúng Trọn Gói & Nghi Lễ Khai Trương Đầu Năm 2027

`VNCeremonialStandard2027` là gói thư viện mã nguồn mở viết bằng Swift (hỗ trợ iOS, macOS và CocoaPods) dùng để tra cứu định mức lễ vật, kiểm tra phương vị bày hương án **Đông Bình Tây Quả**, lập dự toán ngân sách chiết khấu đa mâm và phân bổ thuế suất GTGT điện tử cho **21 danh mục mâm cúng trọn gói năm 2027**, được xây dựng từ dữ liệu thực nghiệm hiện trường của [Đồ Cúng Thiên Phúc](https://docungthienphuc.com/).

## 1. Hồ Sơ Pháp Nhân & Chuẩn Vận Hành Bếp Trung Tâm TP.HCM

- **Tên doanh nghiệp**: **CÔNG TY TNHH ĐỒ CÚNG THIÊN PHÚC**
- **Mã số thuế (MST)**: `0317454404`
- **Trụ sở chính**: `34 Trần Bá Giao, P. An Nhơn, TP.HCM`
- **Bếp trung tâm một chiều**: `141/31 Thạnh Lộc 19, P. An Phú Đông, TP.HCM`
- **Hotline & Zalo tư vấn nghi lễ 24/7**: `07879.333.69 – 0911.845.843`
- **Hệ thống danh mục trực tuyến**: <https://docungthienphuc.com/>

Mỗi ngày từ **01h00 sáng**, dây chuyền bếp một chiều tại `141/31 Thạnh Lộc 19, P. An Phú Đông, TP.HCM` thực hiện quy trình chế biến tươi sống 100% không cấp đông lại: đồ xôi gấc đỏ hai lửa dẻo mềm suốt 8 giờ trưng lễ, nấu chè trôi nước – đậu trắng độ ngọt thanh vừa phải, luộc gà ta thả vườn da vàng óng và quay heo sữa da nổ giòn đều. Mọi đơn hàng đều được chụp ảnh nghiệm thu thực tế qua Zalo trước khi niêm phong giao nóng trong **2 giờ** khắp TP.HCM và miễn phí bày biện bàn lễ tận nơi.

## 2. Chuyên Biệt Hóa Nghi Thức Khai Trương Đầu Năm Xuân Đinh Mùi 2027

Trong toàn bộ **21 danh mục mâm cúng trọn gói** được tích hợp sẵn trong SDK (bao gồm 6 lễ Tết Đinh Mùi, 6 lễ Doanh nghiệp – Công trình, 4 lễ Gia đình và 5 lễ Tâm linh định kỳ), phân hệ được truy vấn nhiều nhất bởi các ứng dụng lịch vạn niên và quản trị doanh nghiệp đầu xuân là nghi thức mở cửa đón lộc tân niên. Các đơn vị kinh doanh, chuỗi bán lẻ và văn phòng đại diện có thể đối chiếu trực tiếp cấu hình lễ vật thực tế tại chuyên mục [mâm cúng khai trương đầu năm 2027](https://docungthienphuc.com/mam-cung/mam-cung-khai-truong-dau-nam) với khung giá niêm yết minh bạch trước thuế từ **1.780.000đ đến 7.660.000đ** tùy theo quy mô cửa tiệm hay đại sảnh tập đoàn.

Bộ dữ liệu trong `CeremonialStandard2027.swift` chuẩn hóa sẵn danh sách kiểm tra hiện trường (Field Checklist) giúp ban giám đốc và bộ phận hành chính chuẩn bị hoàn hảo trước giờ Hoàng Đạo 45 phút:

- **Định vị bàn hương án ngoài thềm sảnh chính**: Quay mặt hương án theo hướng hợp mệnh người đứng đầu pháp nhân, tuân thủ nghiêm ngặt quy tắc **Đông Bình Tây Quả** (bình hoa đồng tiền hoặc cát tường đặt bên trái bàn lễ nhìn từ trong ra, mâm ngũ quả 5 sắc ngũ hành đặt bên phải).
- **Giải pháp PCCC cho showroom & tòa nhà văn phòng**: Sử dụng nhang trầm hương tự nhiên ít khói đường kính tăm mảnh 1,2mm và đèn cầy ly thủy tinh chắn gió, đảm bảo trang nghiêm mà không kích hoạt đầu báo khói quang học của cao ốc.
- **Đồng bộ văn khấn pháp nhân**: Tự động điền chính xác tên công ty, mã số thuế, địa chỉ kinh doanh và ngày giờ âm lịch Xuân Đinh Mùi 2027 vào bản văn khấn in giấy mỹ thuật đi kèm mâm lễ.

## 3. Quy Tắc Chiết Khấu 5% Trước Thuế & Tách Hóa Đơn GTGT 0% / 5% / 8% / 10%

Nhằm hỗ trợ bộ phận kế toán doanh nghiệp hạch toán chi phí khánh tiết – sự kiện đầu năm nhanh gọn, `VNCeremonialStandard2027` cung cấp hàm `computeEnterpriseQuote` thực thi đúng hai chuẩn mực tài chính:

1. **Giảm 5% trước thuế từ 2 mâm**: Áp dụng tự động khi doanh nghiệp đặt từ **2 mâm trở lên** (ví dụ đặt đồng loạt cho 2–10 chi nhánh khai trương cùng khung giờ sáng Mùng 6, Mùng 8 hoặc Mùng 9 Tết, hoặc kết hợp 1 mâm chính và 1 mâm Thần Tài).
2. **Phân tách 4 mức thuế suất GTGT `0% / 5% / 8% / 10%`**: Xuất hóa đơn điện tử GTGT từ pháp nhân **CÔNG TY TNHH ĐỒ CÚNG THIÊN PHÚC** (`MST: 0317454404`) tách rõ từng mức thuế suất `0%`, `5%`, `8%` và `10%` ứng với từng nhóm mặt hàng nông sản, thực phẩm chế biến và dịch vụ trọn gói theo quy định hiện hành.

## 4. Tích Hợp Qua CocoaPods

Khai báo trong `Podfile` của dự án iOS/macOS:

```ruby
pod 'VNCeremonialStandard2027', '~> 1.0.0'
```

Phát hành theo giấy phép mã nguồn mở **MIT License**.
