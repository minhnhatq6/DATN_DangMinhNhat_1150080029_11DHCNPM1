# FireWatch NG — Hệ thống giám sát cháy rừng thông minh

> Tài liệu đặc tả và bàn giao cho người/agent triển khai dự án. README này là nguồn tham chiếu chính về phạm vi, nghiệp vụ, dữ liệu, AI, kiến trúc, API, kiểm thử và tiêu chí nghiệm thu.

**Tên đề tài:** Xây dựng hệ thống giám sát cháy rừng thông minh  
**Tên sản phẩm:** FireWatch NG  
**Sinh viên:** Đặng Minh Nhật  
**Giảng viên hướng dẫn:** TS. Dương Thị Thúy Nga  
**Đơn vị:** Khoa Công nghệ thông tin, Trường Đại học Tài nguyên và Môi trường Thành phố Hồ Chí Minh  
**Thời gian đồ án theo đăng ký:** 24/08/2026–08/01/2027  
**Giai đoạn phát triển và hoàn thiện bản thảo chính:** 24/08/2026–04/12/2026  
**Bảo vệ dự kiến:** 28/12/2026–01/01/2027  
**Hoàn tất hồ sơ:** 15/01/2027  
**Phiên bản tài liệu:** 1.0 — 17/09/2026

---

## 1. Cách sử dụng tài liệu này

README này được viết để một người chưa biết dự án vẫn có thể:

1. Hiểu đúng vấn đề, phạm vi và giá trị của hệ thống.
2. Biết dữ liệu nào được sử dụng, dữ liệu nào dùng để huấn luyện AI.
3. Triển khai theo đúng thứ tự mà không tự mở rộng phạm vi.
4. Xây dựng cơ sở dữ liệu, API, giao diện và tác vụ nền nhất quán.
5. Kiểm thử và chuẩn bị được một kịch bản bảo vệ hoàn chỉnh.

Các từ khóa yêu cầu trong tài liệu:

- **BẮT BUỘC / MUST:** phải thực hiện để được xem là đúng đặc tả.
- **NÊN / SHOULD:** nên thực hiện; nếu bỏ phải ghi rõ lý do kỹ thuật.
- **CÓ THỂ / MAY:** tùy chọn khi phần cốt lõi đã ổn định.
- **P0:** bắt buộc cho bản bảo vệ.
- **P1:** hoàn thiện sau khi P0 ổn định, ưu tiên nếu còn thời gian.
- **P2:** hướng phát triển, không triển khai trong phạm vi đồ án hiện tại.

Nếu tài liệu này mâu thuẫn với mã nguồn, agent phải dừng, ghi nhận mâu thuẫn và hỏi người phụ trách; không được tự ý đổi nghiệp vụ.

---

## 2. Những quyết định không được hiểu sai

1. **Không thêm “khu vực Tây Nguyên” vào tên đề tài.** Phương pháp và phần mềm được thiết kế tổng quát; Tây Nguyên chỉ là khu vực thử nghiệm mô hình.
2. **Không tuyên bố mô hình huấn luyện tại Tây Nguyên hoạt động chính xác cho mọi nơi.** Khi chuyển khu vực, dữ liệu và mô hình phải được đánh giá, hiệu chỉnh hoặc huấn luyện lại.
3. **FWI là nguồn đánh giá nguy cơ vận hành chính.** Random Forest là mô hình nghiên cứu bổ sung, chỉ chạy trong vùng thử nghiệm có dữ liệu phù hợp.
4. **Điểm nóng không đồng nghĩa với cháy rừng đã được xác minh.** Hệ thống phải phân biệt rõ dự báo nguy cơ, điểm nóng vệ tinh, báo cáo cộng đồng và sự cố đã xác minh.
5. **Giai đoạn 2015–2025 chỉ là phạm vi dữ liệu lịch sử cho mô hình**, không phải giới hạn thời gian của phần mềm và không được hard-code vào giao diện.
6. **Trợ lý không phải chatbot LLM.** Nó dùng mô hình embedding đa ngôn ngữ có sẵn để nhận diện ý định và tìm hướng dẫn; không sinh câu trả lời tự do, không tự suy diễn nghiệp vụ.
7. **Không phụ thuộc bắt buộc vào API trả phí.** Phiên bản đồ án phải chạy được trên máy cá nhân bằng công nghệ mã nguồn mở và nguồn dữ liệu miễn phí/nghiên cứu.
8. **Không làm 3D, UAV, GIS Editor đầy đủ, deep learning, LLM/RAG hoàn chỉnh, SMS hoặc dự báo AI toàn quốc** trong phạm vi hiện tại.

---

## 3. Bài toán và mục tiêu

### 3.1. Bài toán

Dữ liệu phục vụ giám sát cháy rừng thường nằm ở nhiều nguồn riêng biệt: điểm nóng vệ tinh, dữ liệu khí tượng, bản đồ nguy cơ, ảnh viễn thám và báo cáo hiện trường. Người dùng khó tổng hợp, phân biệt mức độ tin cậy và theo dõi quá trình xử lý một sự cố từ lúc phát hiện đến khi đóng hồ sơ.

FireWatch NG hợp nhất các nguồn này trên một WebGIS, hỗ trợ toàn bộ chuỗi:

**đánh giá nguy cơ → phát hiện điểm nóng → xác minh → quản lý sự cố → đánh giá sau cháy**.

### 3.2. Mục tiêu tổng quát

Xây dựng một ứng dụng WebGIS giúp theo dõi điểm nóng, xem nguy cơ cháy, nhận báo cáo hiện trường, quản lý sự cố và phân tích ảnh sau cháy; tích hợp AI ở mức vừa đủ để minh họa khả năng dự báo và hỗ trợ thao tác bằng câu lệnh.

### 3.3. Mục tiêu cụ thể

- Hiển thị bản đồ, lớp dữ liệu và khu vực quan tâm (AOI).
- Đồng bộ và khử trùng lặp điểm nóng từ NASA FIRMS.
- Hiển thị FWI và nguồn/thời hạn hiệu lực của dự báo.
- Xây dựng một mô hình Random Forest thử nghiệm dự báo khả năng xuất hiện điểm nóng trong 3 ngày tiếp theo trên lưới ô 5km × 5km tại vùng Pilot AOI.
- **Kịch bản dự báo What-if (What-if Scenario Simulation):** Cho phép người dùng tùy chỉnh tham số thời tiết (nhiệt độ, độ ẩm, mưa, gió) để mô phỏng tức thời xác suất cháy theo thời gian thực.
- **Dự báo chuỗi thời gian & Bản đồ nhiệt không gian (Temporal & Spatial Heatmap/Choropleth):** Hỗ trợ xem chuỗi thời gian (lịch sử + dự báo t+1, t+2, t+3) cho từng ô lưới và kết xuất lớp phủ màu phân cấp nguy cơ (Xanh lá, Vàng, Cam, Đỏ) toàn vùng.
- **Ứng dụng Di động PWA (Mobile PWA & Responsive Field App):** Hỗ trợ PWA cài đặt trên di động với giao diện tối ưu cho Báo cáo hiện trường (GPS + Camera) và xem Bản đồ cảnh báo.
- Tiếp nhận báo cáo hiện trường có vị trí, hình ảnh và mô tả.
- Quản lý vòng đời sự cố và lưu lịch sử thay đổi.
- Tính NDVI, NBR, dNBR cho một quy trình đánh giá sau cháy tối thiểu.
- Cung cấp dashboard và xuất số liệu.
- Tích hợp trợ lý nhận diện câu lệnh và bộ hướng dẫn sử dụng.

### 3.4. Tỷ trọng dự án

- Khoảng **80–85%** khối lượng là thiết kế và phát triển ứng dụng.
- Khoảng **15–20%** là AI và thực nghiệm dữ liệu.
- Không tối ưu thành một công trình thuần AI; đóng góp chính là tích hợp dữ liệu và quy trình nghiệp vụ.

---

## 4. Phạm vi

### 4.1. Phạm vi không gian

- Kiến trúc và quy trình phải dùng được cho nhiều khu vực nếu có đủ dữ liệu đầu vào.
- Người dùng có thể vẽ/chọn AOI trên bản đồ ở nơi nguồn dữ liệu hỗ trợ.
- Một vùng rừng đại diện tại Tây Nguyên được cấu hình làm **pilot AOI** để chuẩn bị dữ liệu, huấn luyện và đánh giá Random Forest.
- Không hard-code tên tỉnh, tọa độ hoặc ranh giới Tây Nguyên trong logic nghiệp vụ. Pilot AOI phải được nạp từ GeoJSON hoặc bản ghi cấu hình có phiên bản.

### 4.2. Phạm vi thời gian

- Dữ liệu lịch sử phục vụ Random Forest: **2015–2025**.
- Dữ liệu 2026 và dữ liệu mới hơn: vận hành, kiểm thử và demo.
- Khoảng thời gian truy vấn trên giao diện do người dùng chọn, bị giới hạn bởi khả năng của từng nguồn dữ liệu.
- Tất cả thời gian lưu trong cơ sở dữ liệu ở UTC; giao diện hiển thị theo `Asia/Ho_Chi_Minh` hoặc múi giờ người dùng.

### 4.3. Phạm vi chức năng theo ưu tiên

| Mức | Phạm vi |
|---|---|
| **P0** | Auth/RBAC; WebGIS/AOI; danh mục lớp; FIRMS ingest và khử trùng lặp; FWI; Random Forest pilot (lưới 5km × 5km); **Kịch bản What-if (What-if Scenario Simulation)**; **Dự báo chuỗi thời gian & Bản đồ nhiệt không gian (Spatial Heatmap/Choropleth)**; **Ứng dụng Di động (Mobile PWA & Responsive Field App cho Báo cáo & Bản đồ)**; báo cáo hiện trường; vòng đời sự cố; dashboard cơ bản; CSV; trợ lý câu lệnh và hướng dẫn; audit; kịch bản demo ngoại tuyến |
| **P0 tối thiểu cho viễn thám** | Chọn ảnh trước/sau, tính NBR/dNBR cho một AOI, thống kê diện tích theo cấp cháy và lưu kết quả |
| **P1** | COG/GeoTIFF export; WebSocket/SSE; PDF; thông báo trình duyệt; Google Sign-In; phân tích NDVI nâng cao; tối ưu raster tile |
| **P2** | 3D, UAV/OpenDroneMap, GIS Editor đầy đủ, SMS, mô hình sâu, LLM/RAG đầy đủ, dự báo AI toàn quốc, cloud GPU |

### 4.4. Ngoài phạm vi

- Không cung cấp kết luận chuyên môn thay cơ quan quản lý rừng.
- Không điều phối chữa cháy ngoài thực địa.
- Không dự báo hướng lan truyền vật lý của đám cháy.
- Không huấn luyện mô hình ảnh như YOLO/CNN.
- Không sinh văn bản tư vấn bằng LLM.
- Không tự động gửi SMS hay sử dụng dịch vụ phải trả phí.

---

## 5. Khái niệm nghiệp vụ bắt buộc phân biệt

| Khái niệm | Ý nghĩa |
|---|---|
| **Nguy cơ (risk)** | Khả năng tương đối xảy ra điểm nóng/cháy trong tương lai, từ FWI hoặc mô hình thử nghiệm |
| **Điểm nóng (hotspot)** | Dị thường nhiệt do vệ tinh phát hiện; có thể là cháy rừng hoặc một nguồn nhiệt khác |
| **Báo cáo hiện trường (community report)** | Thông tin do người dùng gửi; chưa được xác minh mặc định |
| **Sự cố (incident)** | Hồ sơ nghiệp vụ hợp nhất hotspot, báo cáo và thông tin xác minh |
| **Vùng cháy (burned area)** | Khu vực đã bị ảnh hưởng, ước tính từ ảnh viễn thám hoặc dữ liệu xác minh |
| **AOI** | Area of Interest — vùng người dùng chọn để truy vấn hoặc phân tích |

Giao diện, API và database không được dùng một loại đối tượng thay cho loại khác.

---

## 6. Nhóm người dùng và quyền

| Vai trò | Quyền chính |
|---|---|
| **Guest** | Xem lớp công khai, FWI, hotspot đã công khai và hướng dẫn |
| **Reporter** | Quyền Guest; tạo và theo dõi báo cáo của chính mình |
| **Verifier** | Xem hàng chờ; xác minh/từ chối báo cáo; liên kết báo cáo với sự cố |
| **Analyst** | Chạy dự báo, phân tích NDVI/NBR/dNBR, tạo kết quả và xuất dữ liệu |
| **Officer** | Tạo/cập nhật sự cố, phân công, thay đổi trạng thái và mức độ |
| **Admin** | Quản lý người dùng, vai trò, cấu hình nguồn dữ liệu, ngưỡng, quota và audit |

Quy tắc:

- Phải kiểm tra quyền ở backend, không chỉ ẩn nút frontend.
- Quyền với từng đối tượng phải được kiểm tra theo chủ sở hữu/phạm vi vai trò.
- Hành động nhạy cảm phải ghi audit log.
- Guest không được xem vị trí chính xác hoặc metadata nhạy cảm của báo cáo cá nhân.

---

## 7. Luồng nghiệp vụ chính

### 7.1. Dự báo một khu vực, Chuỗi thời gian & Kịch bản What-if

1. Người dùng vẽ/chọn AOI và chọn ngày dự báo.
2. Backend kiểm tra geometry, diện tích, quyền và khả năng dữ liệu.
3. Hệ thống tải/lấy lớp FWI phù hợp, thời điểm tạo và thời hạn hiệu lực.
4. Nếu AOI giao với pilot AOI và model đang ở trạng thái `active`, hệ thống tạo tác vụ Random Forest cho tập hợp các ô lưới (`PilotGridCell` 5km × 5km) thuộc AOI.
5. **Dự báo chuỗi thời gian (Temporal Forecasting):** Đối với mỗi ô lưới được chọn, hệ thống cung cấp chuỗi thời gian nguy cơ (lịch sử 7 ngày gần nhất + dự báo các mốc $t+1, t+2, t+3$).
6. **Bản đồ nhiệt không gian (Spatial Heatmap / Choropleth):** Từ kết quả dự báo của toàn bộ các ô lưới tại mốc thời gian $T$, hệ thống kết xuất lớp phủ màu liên tục theo 4 cấp nguy cơ chuẩn:
   - Thấp: Xanh lá (`#2ecc71`)
   - Trung bình: Vàng (`#f1c40f`)
   - Cao: Cam (`#e67e22`)
   - Rất cao: Đỏ (`#e74c3c`)
7. **Kịch bản mô phỏng What-if (What-if Scenario Simulation):** Người dùng (Analyst/Officer) có thể click chọn 1 ô lưới hoặc vùng quan tâm, điều chỉnh các thanh trượt tham số thời tiết giả định:
   - Nhiệt độ (`temperature_max`, `temperature_mean`)
   - Độ ẩm tương đối (`relative_humidity_mean`)
   - Lượng mưa tích lũy (`rain_1d`, `rain_3d`, `rain_7d`)
   - Tốc độ gió (`wind_speed_max`, `wind_speed_mean`)
   Gửi yêu cầu tới `POST /api/v1/risk/simulate` để nhận lại xác suất cháy mô phỏng ngay lập tức (real-time inference) và phân tích các yếu tố đóng góp (top drivers).
8. Nếu ngoài pilot AOI, hệ thống chỉ trả FWI và thông báo rõ “không có mô hình RF cho khu vực này”.
9. Kết quả được lưu theo phiên bản; không ghi đè kết quả cũ.

```mermaid
flowchart TD
    A["Chọn AOI / Ô lưới & Ngày"] --> B["Kiểm tra dữ liệu"]
    B --> C["Nạp lớp FWI"]
    B --> D{"Nằm trong pilot AOI?"}
    D -- Có --> E["Chạy Random Forest theo lưới 5km"]
    D -- Không --> F["Chỉ trả FWI"]
    E --> G["Kết xuất Chuỗi thời gian (t..t+3)"]
    E --> H["Render Spatial Choropleth/Heatmap"]
    E --> I["Mô phỏng What-if (POST /risk/simulate)"]
    G --> J["Tổng hợp kết quả & Top Drivers"]
    H --> J
    I --> J
    F --> J
    C --> J
    J --> K["Hiển thị nguồn, độ tin cậy và giới hạn"]
```

### 7.2. Từ điểm nóng đến sự cố

1. Job nền lấy dữ liệu FIRMS theo cửa sổ thời gian cấu hình.
2. Chuẩn hóa tọa độ, thời gian, cảm biến, confidence và FRP.
3. Tạo `source_uid`, bỏ trùng và lưu bản ghi mới.
4. Kiểm tra giao với lớp rừng và AOI đăng ký.
5. Gom cụm theo khoảng cách/thời gian để hỗ trợ đánh giá; không tự kết luận là cháy.
6. Verifier/Officer xem điểm nóng, báo cáo gần đó và quyết định tạo/cập nhật incident.

### 7.3. Báo cáo hiện trường

1. Reporter chọn vị trí hoặc dùng GPS.
2. Nhập thời điểm quan sát, loại dấu hiệu, mô tả và ảnh.
3. Backend kiểm tra tệp, loại bỏ metadata công khai nhạy cảm và tìm báo cáo gần giống.
4. Báo cáo vào trạng thái `submitted` rồi `under_review`.
5. Verifier chọn `verified`, `rejected` hoặc yêu cầu bổ sung; có thể liên kết với incident.

### 7.4. Vòng đời sự cố

```mermaid
stateDiagram-v2
    [*] --> Detected
    Detected --> Suspected
    Detected --> FalseAlarm
    Suspected --> Verified
    Suspected --> FalseAlarm
    Verified --> Active
    Verified --> Closed
    Active --> Contained
    Contained --> Active: Tái bùng phát
    Contained --> Closed
    Closed --> [*]
    FalseAlarm --> [*]
```

Tên lưu trong API/database nên dùng snake_case:

`detected`, `suspected`, `verified`, `active`, `contained`, `closed`, `false_alarm`.

Mọi thay đổi trạng thái phải có người thực hiện, thời gian, trạng thái cũ/mới và ghi chú.

### 7.5. Đánh giá sau cháy

1. Analyst chọn incident/AOI, khoảng trước cháy và sau cháy.
2. Hệ thống tìm ảnh Sentinel-2 phù hợp, lọc mây và tạo composite.
3. Tính `NBR_pre`, `NBR_post`, sau đó `dNBR = NBR_pre - NBR_post`.
4. Phân cấp theo bộ ngưỡng có cấu hình; ghi rõ ngưỡng và phiên bản.
5. Tính diện tích từng cấp, lưu raster/vector kết quả và metadata.
6. Cho phép xem so sánh trước/sau; P1 mới yêu cầu xuất COG/GeoTIFF đầy đủ.

---

## 8. Yêu cầu chức năng chi tiết

### 8.1. Tài khoản và phân quyền — P0

- Đăng nhập email/mật khẩu.
- Access token ngắn hạn và refresh token có thể thu hồi.
- Đăng xuất một phiên hoặc toàn bộ phiên.
- Đổi mật khẩu; reset mật khẩu có thể dùng console email trong môi trường demo.
- Khóa/mở tài khoản.
- Gán nhiều vai trò.
- Trang hồ sơ cá nhân.
- Audit các thao tác đăng nhập, quản trị và nghiệp vụ quan trọng.
- Google Sign-In chỉ là P1.

### 8.2. WebGIS và AOI — P0

- Bản đồ nền OSM hoặc nguồn miễn phí có attribution.
- Layer tree: bật/tắt, opacity, thứ tự, chú giải.
- Vẽ point/line/polygon; AOI dùng polygon/multipolygon hợp lệ.
- Chọn AOI từ đối tượng có sẵn hoặc GeoJSON nhỏ.
- Lọc theo thời gian, nguồn, confidence, trạng thái và mức nguy cơ.
- Popup phải hiển thị nguồn và thời gian dữ liệu.
- Lưu khung nhìn/AOI cho người dùng đăng nhập.
- Đo khoảng cách/diện tích là MAY.
- Không tải raster lớn vào GeoJSON; dùng tile/COG/WMS thích hợp.

### 8.3. Điểm nóng FIRMS — P0

- Hỗ trợ dữ liệu VIIRS; MODIS là nguồn bổ sung.
- Lưu: cảm biến, vệ tinh, `acq_datetime`, confidence, FRP, tọa độ, nguồn và thời điểm ingest.
- `source_uid` và unique constraint để ingest idempotent.
- Phân biệt dữ liệu NRT và dữ liệu archive/science-quality.
- Bộ lọc confidence cấu hình được; mặc định nghiên cứu ưu tiên `nominal` và `high`.
- Không xóa lịch sử khi dữ liệu được làm mới; nếu thay thế NRT bằng science-quality phải lưu lineage.
- Cho phép replay một gói dữ liệu mẫu khi không có mạng.

### 8.4. FWI — P0

- FWI là lớp nguy cơ vận hành chính.
- Hiển thị tối thiểu: giá trị/cấp FWI, nguồn mô hình khí tượng, thời điểm tạo, thời hạn dự báo và độ phân giải nguồn.
- Ngưỡng phân cấp phải nằm trong cấu hình/dataset metadata, không rải rác trong frontend.
- Nếu nguồn không khả dụng, dùng cache cuối cùng và hiển thị nhãn `stale`; không giả lập dữ liệu như dữ liệu thật.

### 8.5. Random Forest & Hệ Thống Dự Báo Không Gian/Thời Gian — P0 nghiên cứu

- **Khu vực thử nghiệm (Pilot AOI):** Chỉ phục vụ vùng Pilot AOI (khu vực rừng trọng điểm Tây Nguyên) được chia thành lưới các ô chuẩn 5km × 5km (`PilotGridCell`), mỗi ô là một điểm ảnh dự báo (super-pixel).
- **Horizon dự báo:** Dự báo nguy cơ xuất hiện điểm nóng/cháy trong **3 ngày tiếp theo** ($t+1, t+2, t+3$).
- **Huấn luyện ngoại tuyến:** Huấn luyện offline với bộ dữ liệu chuẩn hóa, lưu model artifact và metadata; không online learning.
- **Quản lý phiên bản Model:** Mỗi model có `version` (ví dụ `rf_v1.0.0`), `feature_schema` (16 biến), `metrics` (PR-AUC, F1, Brier Score), `thresholds`, và cờ `is_active`. Chỉ model `active` được phục vụ inference.
- **Kịch bản mô phỏng What-if (What-if Scenario Simulation):**
  - Cho phép người dùng ghi đè (override) các tham số thời tiết đầu vào (`temperature_max`, `temperature_mean`, `relative_humidity_mean`, `rain_1d`, `rain_3d`, `rain_7d`, `wind_speed_max`, `wind_speed_mean`) qua giao diện thanh trượt trên UI.
  - Backend thực hiện suy luận tức thời (`POST /api/v1/risk/simulate`) mà không cần retrain, trả về xác suất mới và so sánh với baseline.
- **Dự báo chuỗi thời gian (Temporal Forecasting):**
  - Khi click vào 1 ô lưới, hiển thị biểu đồ diễn tiến nguy cơ theo chuỗi thời gian (lịch sử 7 ngày + hôm nay + dự báo $t+1, t+2, t+3$).
- **Bản đồ nhiệt không gian (Spatial Heatmap / Choropleth):**
  - Kết xuất lớp phủ màu phân cấp nguy cơ liên tục cho toàn bộ các ô lưới trên bản đồ OpenLayers theo 4 mức chuẩn:
    * Thấp (Low): Xanh lá (`#2ecc71`)
    * Trung bình (Moderate): Vàng (`#f1c40f`)
    * Cao (High): Cam (`#e67e22`)
    * Rất cao (Critical): Đỏ (`#e74c3c`)
- Kết quả phải ghi rõ đây là mô hình thử nghiệm và nhãn gốc là điểm nóng vệ tinh.

### 8.6. Báo cáo hiện trường — P0

- Vị trí, thời gian quan sát, loại dấu hiệu (`smoke`, `flame`, `ash`, `burned_vegetation`, `other`), mô tả và ảnh.
- Trạng thái: `submitted`, `under_review`, `verified`, `rejected`, `needs_more_info`.
- Tìm trùng sơ bộ theo khoảng cách, thời gian và nội dung.
- Người gửi xem được lịch sử báo cáo của mình.
- Hạn chế kích thước và loại tệp; kiểm tra MIME thực tế.
- Vị trí công khai có thể được làm mờ/generalize.

### 8.7. Quản lý sự cố — P0

- Tạo incident từ hotspot, report hoặc thủ công bởi người có quyền.
- Liên kết nhiều hotspot và nhiều report.
- Geometry có thể bắt đầu là point, sau đó cập nhật polygon.
- Mức độ: `low`, `moderate`, `high`, `critical` — cấu hình được.
- Phân công Officer.
- Timeline sự kiện và ghi chú.
- Đính kèm ảnh/tài liệu.
- Không hard delete incident; dùng trạng thái và audit.

### 8.8. Dashboard và xuất dữ liệu — P0/P1

P0:

- Số hotspot mới.
- Incident theo trạng thái và mức độ.
- Báo cáo chờ xác minh.
- Thời gian từ phát hiện đến xác minh.
- Tỷ lệ false alarm.
- Biểu đồ nguy cơ theo thời gian.
- Xuất CSV theo bộ lọc hiện tại.

P1:

- Báo cáo PDF.
- Ảnh bản đồ kèm chú giải.
- GeoTIFF/COG và GeoPackage.

### 8.9. Trợ lý câu lệnh và hướng dẫn — P0

- Không gọi LLM bên ngoài.
- Dùng sentence embedding đa ngôn ngữ, mặc định đề xuất `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` hoặc model tương đương được cấu hình.
- Tập trung 10–12 intent, không trò chuyện mở.
- Entity extraction bằng regex, từ điển địa danh và parser ngày/giờ.
- Câu trả lời dùng template được duyệt.
- Nếu confidence dưới ngưỡng, hỏi lại hoặc mở danh sách gợi ý; không tự đoán.
- Lệnh thay đổi dữ liệu phải yêu cầu xác nhận.
- Lệnh ngoài allowlist không được ánh xạ thành API tùy ý.

Intent tối thiểu:

| Intent | Ví dụ | Hành động |
|---|---|---|
| `help` | “Tôi có thể làm gì?” | Mở danh sách khả năng |
| `search_help` | “Cách gửi báo cáo?” | Tìm bài hướng dẫn |
| `go_to_location` | “Đi đến Buôn Ma Thuột” | Pan/zoom bản đồ |
| `show_hotspots` | “Hiện điểm nóng 3 ngày qua” | Bật/lọc hotspot |
| `show_fwi` | “Mở lớp nguy cơ cháy” | Bật FWI |
| `forecast_selected_area` | “Dự báo vùng đang chọn” | Mở/chạy luồng dự báo |
| `show_active_incidents` | “Có sự cố nào đang hoạt động?” | Lọc incident active |
| `create_report` | “Tạo báo cáo tại đây” | Mở form; cần xác nhận khi gửi |
| `open_incident` | “Mở sự cố FW-0012” | Mở chi tiết incident |
| `run_postfire_analysis` | “Phân tích dNBR vùng này” | Mở form phân tích |
| `export_current_view` | “Xuất danh sách này” | Tạo export |
| `layer_control` | “Ẩn lớp báo cáo cộng đồng” | Bật/tắt layer |

### 8.10. Quản trị — P0

- Người dùng, vai trò và khóa tài khoản.
- Nguồn dữ liệu và trạng thái đồng bộ.
- Ngưỡng confidence, mức nguy cơ và giới hạn AOI.
- Model version và thao tác activate/deactivate có audit.
- Processing jobs, lỗi và retry có kiểm soát.
- Quota upload và dung lượng.
- Audit log chỉ đọc đối với người không phải Admin.

---

## 9. Bộ dữ liệu

### 9.1. Danh mục nguồn dữ liệu

| Nguồn | Nội dung | Độ phân giải/nhịp | Vai trò |
|---|---|---|---|
| NASA FIRMS VIIRS S-NPP | Điểm nóng/dị thường nhiệt | Khoảng 375 m; theo lần quan sát | Nhãn lịch sử và hotspot vận hành |
| NASA FIRMS MODIS | Điểm nóng bổ sung | Khoảng 1 km | Đối chiếu/bổ sung |
| GWIS | Fire Weather Index và thông tin nguy cơ | Theo sản phẩm nguồn | Lớp nguy cơ chính |
| ERA5-Land | Nhiệt độ, điểm sương/độ ẩm, mưa, gió | Khoảng 9 km, theo giờ; tổng hợp ngày | Feature khí tượng lịch sử |
| MODIS MOD13Q1 | NDVI/EVI | 250 m, 16 ngày | Feature thảm thực vật |
| MODIS MCD12Q1 | Lớp phủ bề mặt | 500 m, theo năm | Forest mask và loại lớp phủ |
| SRTM DEM | Độ cao | Khoảng 30 m, tĩnh | Tạo độ cao/độ dốc |
| Sentinel-2 | Ảnh quang học | Theo cảnh ảnh | NDVI/NBR/dNBR sau cháy |
| OpenStreetMap | Đường/khu dân cư | Dữ liệu vector cập nhật | Feature tùy chọn và nền tham chiếu |
| Người dùng | Report, ảnh, vị trí | Theo sự kiện | Xác minh thực địa |

### 9.2. Phân biệt dữ liệu huấn luyện và dữ liệu vận hành

- **Huấn luyện:** ưu tiên dữ liệu archive/science-quality, bất biến theo dataset version.
- **Vận hành:** dùng dữ liệu gần thời gian thực; có thể chưa đạt chất lượng science archive.
- Không lấy dữ liệu vận hành mới rồi âm thầm sửa dataset cũ.
- Mọi dataset huấn luyện cần manifest chứa nguồn, truy vấn, thời gian lấy, checksum và quy tắc xử lý.

### 9.3. Đơn vị mẫu Random Forest

- Không huấn luyện trên ảnh nguyên bản.
- Pilot AOI được chia thành lưới **5 km × 5 km** trong hệ tọa độ phù hợp để bảo đảm diện tích.
- Một dòng dữ liệu = một `grid_cell` tại một `observation_date`.
- Geometry kết quả được chuyển về EPSG:4326 để phục vụ API/bản đồ.

### 9.4. Feature schema tối thiểu

| Trường | Kiểu | Mô tả |
|---|---|---|
| `grid_id` | string | ID ổn định của ô lưới |
| `observation_date` | date | Ngày dự báo gốc |
| `centroid_lat`, `centroid_lon` | float | Tâm ô phục vụ kiểm tra |
| `temperature_mean`, `temperature_max` | float | Nhiệt độ ngày |
| `relative_humidity_mean` | float | Độ ẩm tương đối |
| `rain_1d`, `rain_3d`, `rain_7d` | float | Mưa tích lũy quá khứ |
| `wind_speed_mean`, `wind_speed_max` | float | Gió ngày |
| `ndvi_latest` | float | NDVI mới nhất có trước/tại ngày dự báo |
| `ndvi_delta` | float/null | Biến đổi NDVI so với kỳ trước |
| `elevation_mean` | float | Độ cao trung bình ô |
| `slope_mean` | float | Độ dốc trung bình ô |
| `landcover_class` | category | Loại lớp phủ theo năm gần nhất hợp lệ |
| `hotspot_count_7d` | int | Hotspot trong 7 ngày trước |
| `hotspot_count_30d` | int | Hotspot trong 30 ngày trước |
| `month`, `day_of_year` | int | Đặc trưng mùa vụ |
| `fire_next_3d` | 0/1 | Nhãn mục tiêu |

Feature tùy chọn như khoảng cách đến đường/khu dân cư chỉ được thêm khi có thể mô tả nguồn, thời điểm và hạn chế; không được thêm chỉ để tăng số lượng biến.

### 9.5. Tạo nhãn

Với ô `g` tại ngày `t`:

- `fire_next_3d = 1` nếu có ít nhất một hotspot VIIRS hợp lệ giao với forest mask của ô trong khoảng `(t, t + 3 ngày]`.
- `fire_next_3d = 0` nếu không có.
- Điểm confidence thấp có thể bị loại theo cấu hình dataset.
- Phải khử trùng lặp trước khi gán nhãn.
- Tên nghiệp vụ trên UI có thể là “nguy cơ điểm nóng/cháy”, nhưng tài liệu model phải ghi rõ ground truth là hotspot vệ tinh.

### 9.6. Chống rò rỉ dữ liệu

Mỗi nguồn cần hai mốc:

- `event_time`: thời điểm dữ liệu mô tả.
- `available_time`: thời điểm dữ liệu thực sự có thể được dùng.

Feature tại `t` chỉ được lấy từ dữ liệu có `available_time <= t`. Không được:

- dùng hotspot thuộc 3 ngày tương lai làm feature;
- dùng composite ảnh được tạo sau thời điểm dự báo mà không mô phỏng độ trễ;
- chuẩn hóa/tính trung bình bằng toàn bộ train + test;
- chia ngẫu nhiên toàn bộ chuỗi thời gian rồi gọi là test tương lai.

### 9.7. Chia tập

- Train: **2015–2022**.
- Validation: **2023–2024**.
- Test: **2025**.
- Có thể thêm spatial holdout nếu pilot AOI đủ lớn.
- Mọi thay đổi mốc chia phải được ghi trong dataset manifest và model card.

### 9.8. Mất cân bằng lớp

- Dự kiến số mẫu `0` lớn hơn rất nhiều mẫu `1`.
- Dùng `class_weight`, negative sampling có kiểm soát hoặc threshold tuning.
- Không dùng Accuracy làm chỉ số chính.
- Báo cáo tối thiểu: PR-AUC, Precision, Recall, F1, Brier score/calibration và confusion matrix ở threshold được chọn.

### 9.9. Tổ chức dữ liệu trên đĩa

```text
data/
├── demo/           # Gói nhỏ được phép commit để chạy demo ngoại tuyến
├── manifests/      # Nguồn, checksum, license, truy vấn, thời gian
├── raw/            # Dữ liệu gốc, bất biến, gitignored
├── interim/        # Dữ liệu đã chuẩn hóa từng nguồn, gitignored
├── processed/      # Feature table và split Parquet, gitignored
└── README.md       # Hướng dẫn lấy/tái tạo dữ liệu
```

Không commit dữ liệu lớn, thông tin cá nhân hoặc credential vào Git.

### 9.10. Dữ liệu trợ lý

- Khoảng 300–500 câu mẫu cho 10–12 intent.
- Trường tối thiểu: `text`, `intent`, `entities`, `expected_action`, `split`.
- Bộ hướng dẫn: khoảng 15–20 bài ngắn, có `title`, `slug`, `content`, `keywords`, `updated_at`, `version`.
- Dữ liệu test phải chứa cách diễn đạt không trùng nguyên văn với mẫu prototype.

---

## 10. Thiết kế AI

### 10.1. Random Forest

Pipeline chuẩn:

1. Tải/đóng băng raw data.
2. Chuẩn hóa không gian và thời gian.
3. Tạo lưới, forest mask và feature theo ngày.
4. Tạo nhãn 3 ngày.
5. Chia train/validation/test theo thời gian.
6. Huấn luyện baseline trước, Random Forest sau.
7. Chọn threshold trên validation, không chọn trên test.
8. Đánh giá một lần trên test và lưu artifact.
9. Đăng ký model version; chỉ activate sau khi đủ metadata.

Baseline tối thiểu:

- prevalence/seasonal baseline;
- FWI hoặc cấp nguy cơ FWI làm đối chiếu vận hành.

Artifact model:

```text
artifacts/models/<model_version>/
├── model.joblib
├── metadata.json
├── feature_schema.json
├── metrics.json
├── thresholds.json
└── model_card.md
```

`metadata.json` phải chứa dataset version, code commit, ngày train, pilot AOI version, horizon, library versions và checksum.

Không cần deep learning, XGBoost hay LightGBM trong P0. Không được thêm mô hình chỉ để làm đề tài trông “nhiều AI” hơn.

### 10.2. Cấp nguy cơ từ xác suất RF

Ngưỡng phải được chọn trên validation và lưu theo model version. Có thể khởi tạo cấu hình minh họa nhưng không được coi là kết quả khoa học trước khi đánh giá:

- thấp;
- trung bình;
- cao;
- rất cao.

UI luôn hiển thị xác suất, cấp, model version, ngày tạo và giới hạn áp dụng.

### 10.3. Giải thích mô hình

P0 chỉ cần:

- feature importance toàn cục;
- top yếu tố góp phần vào kết quả theo quy tắc có thể giải thích;
- cảnh báo rằng importance không chứng minh quan hệ nhân quả.

SHAP cục bộ là P1 nếu hiệu năng và thời gian cho phép.

### 10.4. Trợ lý câu lệnh

Pipeline:

1. Chuẩn hóa câu nhập.
2. Tạo embedding.
3. So sánh với prototype/intent index bằng cosine similarity.
4. Trích xuất entity.
5. Kiểm tra confidence và quyền.
6. Tạo `proposed_action` từ allowlist.
7. Nếu read-only và rõ nghĩa: có thể thực hiện.
8. Nếu thay đổi dữ liệu: yêu cầu xác nhận.
9. Trả lời bằng template và đường dẫn hướng dẫn.

API trợ lý không được nhận tên endpoint/method từ nội dung người dùng rồi gọi động. Intent phải ánh xạ tĩnh sang action handler.

---

## 11. Kiến trúc hệ thống

### 11.1. Kiến trúc logic

```mermaid
flowchart TD
    A["Nguồn dữ liệu ngoài"] --> B["Ingestion và chuẩn hóa"]
    B --> C["PostgreSQL/PostGIS"]
    B --> D["Object Storage"]
    C --> E["Django REST API"]
    D --> F["Raster/Tile Service"]
    E --> G["React WebGIS"]
    F --> G
    E --> H["Celery Workers"]
    H --> C
    H --> D
    I["Random Forest và Assistant"] --> E
```

### 11.2. Nguyên tắc kiến trúc

- Bắt đầu bằng **modular monolith**, không chia microservice tùy tiện.
- Backend là nguồn kiểm soát quyền và nghiệp vụ.
- Tác vụ nặng chạy bất đồng bộ qua Celery/Redis.
- Raster/tệp lớn lưu object storage; PostGIS lưu metadata và vector.
- API có version `/api/v1`.
- Cấu hình và secret qua biến môi trường.
- Mọi tích hợp ngoài có timeout, retry, cache và trạng thái nguồn.

### 11.3. Công nghệ đề xuất

| Thành phần | Công nghệ |
|---|---|
| Frontend | React + TypeScript + Vite |
| UI | Material UI hoặc Ant Design — chọn một |
| Bản đồ | OpenLayers |
| Backend | Python + Django REST Framework + GeoDjango |
| Database | PostgreSQL + PostGIS |
| Queue/cache | Celery + Redis |
| Object storage | MinIO |
| Raster/GIS | GDAL, Rasterio, GeoPandas, Shapely, PyProj |
| Raster tile | TiTiler hoặc dịch vụ tương đương, P1 nếu cần |
| ML | Pandas/Polars, Scikit-learn, Joblib |
| Assistant | Sentence-Transformers + cosine similarity |
| Realtime | Django Channels/WebSocket hoặc SSE, P1; polling fallback P0 |
| Container | Docker Compose |
| Reverse proxy | Nginx cho bản đóng gói |

Không khóa phiên bản cụ thể trong README; agent phải pin các phiên bản tương thích vào lockfile và ghi trong tài liệu cài đặt.

---

## 12. Cấu trúc repository mục tiêu

```text
firewatch-ng/
├── README.md
├── .env.example
├── .gitignore
├── docker-compose.yml
├── Makefile
├── docs/
│   ├── architecture.md
│   ├── api.md
│   ├── data-dictionary.md
│   ├── model-card-template.md
│   ├── user-guide.md
│   ├── deployment.md
│   ├── demo-script.md
│   └── decisions/
├── frontend/
│   ├── src/
│   ├── public/
│   └── tests/
├── backend/
│   ├── config/
│   ├── apps/
│   │   ├── accounts/
│   │   ├── catalog/
│   │   ├── hotspots/
│   │   ├── risk/
│   │   ├── reports/
│   │   ├── incidents/
│   │   ├── analysis/
│   │   ├── assistant/
│   │   ├── jobs/
│   │   └── audit/
│   └── tests/
├── ml/
│   ├── configs/
│   ├── pipelines/
│   ├── training/
│   ├── evaluation/
│   └── tests/
├── data_pipeline/
│   ├── firms/
│   ├── weather/
│   ├── vegetation/
│   ├── terrain/
│   └── features/
├── data/
│   ├── demo/
│   └── manifests/
├── infra/
│   ├── nginx/
│   └── docker/
├── scripts/
└── tests/
    └── e2e/
```

Agent có thể điều chỉnh tên thư mục nhưng phải giữ ranh giới module và cập nhật README khi thay đổi.

---

## 13. Cơ sở dữ liệu dự kiến

Quy ước chung:

- Primary key UUID.
- Geometry lưu SRID 4326 và có GIST index.
- Bảng mutable có `created_at`, `updated_at`; bản ghi nghiệp vụ quan trọng không hard delete.
- Tên bảng/trường snake_case.
- Mọi migration phải nằm trong version control.

| Nhóm | Bảng chính | Nội dung |
|---|---|---|
| Tài khoản | `users`, `roles`, `user_roles`, `refresh_sessions` | Xác thực và RBAC |
| Audit | `audit_logs` | Ai làm gì, với đối tượng nào, trước/sau |
| Danh mục | `dataset_collections`, `raster_assets`, `vector_layers`, `layer_versions` | Metadata và phiên bản dữ liệu |
| AOI | `areas_of_interest`, `aoi_subscriptions` | Khu vực đã lưu/đăng ký |
| Hotspot | `hotspots`, `hotspot_clusters` | Điểm nóng chuẩn hóa và cụm |
| Báo cáo | `community_reports`, `report_media`, `report_verifications`, `report_duplicates` | Báo cáo hiện trường |
| Sự cố | `incidents`, `incident_events`, `incident_assignments`, `incident_media` | Hồ sơ và timeline |
| Liên kết | `incident_hotspots`, `incident_reports` | Quan hệ nhiều-nhiều |
| ML | `risk_pilot_grid_cells`, `risk_model_versions`, `risk_grid_cell_forecasts`, `training_datasets` | Ô lưới 5km, model version, dự báo chuỗi thời gian & heatmap |
| Xử lý | `processing_jobs`, `processing_outputs`, `export_jobs` | Tác vụ bất đồng bộ |
| Thông báo | `notification_subscriptions`, `notifications`, `notification_deliveries` | Cảnh báo |
| Trợ lý | `assistant_intents`, `assistant_examples`, `help_articles`, `assistant_action_logs` | Intent, hướng dẫn và lịch sử action |

Ràng buộc quan trọng:

- `hotspots.source_uid` unique.
- `model_versions.version` unique; chỉ một model `active` cho cùng pilot/horizon nếu nghiệp vụ không cho phép ensemble.
- `risk_grid_cell_forecasts` có `UniqueConstraint(grid_cell, target_date, model_version)`.
- `risk_forecasts` lưu `valid_from`, `valid_to`, `source`, `model_version_id` và `aoi_version`.
- `incident_events` append-only.
- Media lưu object key, checksum, MIME, kích thước; không lưu binary lớn trong PostgreSQL.

---

## 14. API dự kiến

Base path: `/api/v1`.

| Endpoint | Chức năng |
|---|---|
| `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/me` | Xác thực |
| `/users`, `/roles` | Quản trị tài khoản |
| `/catalog/collections`, `/layers` | Danh mục dữ liệu |
| `/aois` | AOI đã lưu |
| `/hotspots` | Truy vấn hotspot |
| `/hotspots/sync` | Kích hoạt sync có quyền |
| `/risk/fwi` | Metadata/lớp FWI |
| `/risk/grid-cells` | Danh sách ô lưới 5km × 5km và đặc trưng tĩnh |
| `/risk/grid-forecasts` | Dữ liệu dự báo chuỗi thời gian & heatmap không gian |
| `/risk/simulate` | Mô phỏng kịch bản What-if theo thời gian thực với tham số thời tiết |
| `/risk/forecasts` | Tạo và truy vấn forecast theo AOI |
| `/models`, `/models/{id}/activate` | Quản lý model |
| `/reports`, `/reports/{id}/verify` | Báo cáo và xác minh |
| `/incidents`, `/incidents/{id}/events` | Sự cố và timeline |
| `/analysis/dnbr` | Tạo job dNBR |
| `/jobs/{id}` | Trạng thái job |
| `/dashboard/summary` | KPI/dashboard |
| `/exports` | Tạo export |
| `/assistant/query` | Phân tích câu lệnh |
| `/assistant/confirm` | Xác nhận action có thay đổi dữ liệu |
| `/admin/source-status` | Trạng thái nguồn ngoài |

### 14.1. Quy ước API

- Geometry trao đổi bằng GeoJSON EPSG:4326.
- Danh sách có pagination, filtering và ordering.
- Tác vụ nặng trả HTTP `202 Accepted` cùng `job_id`.
- Validation error phải chỉ rõ trường, mã lỗi và thông báo tiếng Việt có thể hiển thị.
- Không trả stack trace hoặc secret.
- OpenAPI schema phải được sinh và kiểm tra trong CI.

Ví dụ tạo dự báo:

```json
POST /api/v1/risk/forecasts
{
  "aoi": {
    "type": "Polygon",
    "coordinates": []
  },
  "forecast_date": "2026-11-15",
  "horizon_days": 3,
  "requested_sources": ["fwi", "random_forest"]
}
```

Phản hồi:

```json
{
  "job_id": "a-valid-uuid",
  "status": "queued",
  "progress": 0
}
```

Ví dụ trợ lý:

```json
POST /api/v1/assistant/query
{
  "message": "Dự báo khu vực tôi vừa chọn",
  "map_context": {
    "aoi_id": "a-valid-uuid",
    "selected_feature_id": null
  }
}
```

```json
{
  "intent": "forecast_selected_area",
  "confidence": 0.91,
  "reply": "Tôi đã nhận diện khu vực đang chọn. Bạn muốn chạy dự báo 3 ngày chứ?",
  "proposed_action": {
    "type": "run_forecast",
    "parameters": {"aoi_id": "a-valid-uuid", "horizon_days": 3}
  },
  "requires_confirmation": true
}
```

---

## 15. Tác vụ nền và trạng thái

Job types tối thiểu:

- `firms_ingest`
- `hotspot_deduplicate`
- `hotspot_cluster`
- `fwi_sync`
- `feature_build`
- `risk_predict`
- `model_train` — chỉ admin/dev, không cho người dùng thường
- `dnbr_analysis`
- `export_dataset`
- `media_thumbnail`

Job states:

`queued`, `running`, `succeeded`, `failed`, `cancelled`.

Mỗi job lưu:

- input đã chuẩn hóa;
- người khởi tạo hoặc `system`;
- progress 0–100;
- thời gian bắt đầu/kết thúc;
- retry count;
- lỗi an toàn cho người dùng và log kỹ thuật nội bộ;
- output IDs và checksum.

Task phải idempotent hoặc có idempotency key. Không retry vô hạn.

---

## 16. Giao diện dự kiến

### 16.1. Các trang

1. Đăng nhập/khôi phục mật khẩu.
2. Dashboard.
3. Bản đồ giám sát chính.
4. Danh sách/chi tiết báo cáo hiện trường.
5. Danh sách/chi tiết sự cố.
6. Phân tích sau cháy.
7. Lịch sử dự báo và job.
8. Hướng dẫn/trợ lý.
9. Quản trị.

### 16.2. Bố cục trang bản đồ

- Thanh trên: thời gian, tìm địa điểm, trạng thái nguồn, tài khoản.
- Trái: layer tree, bộ lọc, AOI và công cụ vẽ.
- Trung tâm: OpenLayers map.
- Phải: popup/chi tiết/forecast result.
- Góc dưới: hộp chat trợ lý có thể thu gọn.

### 16.3. Quy tắc hiển thị

- Prediction, hotspot, report và incident phải có icon/màu khác nhau.
- Luôn có legend.
- Kết quả cũ/stale phải có cảnh báo trực quan.
- Mức nguy cơ không chỉ biểu diễn bằng màu; kèm nhãn văn bản để hỗ trợ accessibility.
- Popup luôn ghi nguồn, thời gian và trạng thái xác minh.
- Không hiển thị confidence của trợ lý như độ chính xác cháy rừng; đây là hai khái niệm khác nhau.

---

## 17. Bảo mật và quyền riêng tư

- Password hash bằng thuật toán chuẩn của Django; không tự viết crypto.
- Refresh token lưu dạng hash/revocable.
- CORS/CSRF và cookie/token được cấu hình theo môi trường.
- Rate limit cho đăng nhập, upload, assistant và API công khai.
- Validate GeoJSON, diện tích AOI, số đỉnh và bounds.
- Upload kiểm tra magic bytes, MIME, phần mở rộng, kích thước và ảnh lỗi.
- Chặn path traversal, zip bomb và tệp thực thi.
- Xóa EXIF khỏi bản sao công khai; quyết định lưu bản gốc phải có chính sách rõ.
- Không log password, token, secret, vị trí nhạy cảm hoặc toàn bộ nội dung tệp.
- API ngoài phải có allowlist URL; tránh SSRF.
- Object-level permission bắt buộc.
- Audit log cho xác minh, đổi trạng thái, activate model và quản trị người dùng.
- Sao lưu Postgres và MinIO bằng script có tài liệu khôi phục.

---

## 18. Khả năng chịu lỗi và chế độ demo

- Mỗi nguồn ngoài có timeout, retry exponential backoff và circuit-breaker đơn giản.
- Lưu `last_success_at`, `last_error_at`, `status` và latency.
- Nếu nguồn lỗi, hiển thị dữ liệu cache với timestamp; không che giấu tình trạng lỗi.
- Có gói demo nhỏ trong `data/demo/` gồm hotspot, FWI mẫu, AOI, report và incident giả lập có gắn nhãn rõ ràng.
- Demo không phụ thuộc mạng trực tiếp vào ngày bảo vệ.
- Dữ liệu giả lập không được trộn với dữ liệu thật mà không có cờ `is_demo`.

---

## 19. Biến môi trường

Tạo `.env.example` không chứa secret thật:

```dotenv
APP_ENV=development
DJANGO_SECRET_KEY=change-me
DEBUG=true
ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:5173

DATABASE_URL=postgresql://firewatch:firewatch@db:5432/firewatch
REDIS_URL=redis://redis:6379/0

MINIO_ENDPOINT=minio:9000
MINIO_ACCESS_KEY=change-me
MINIO_SECRET_KEY=change-me
MINIO_BUCKET=firewatch
MINIO_SECURE=false

FIRMS_MAP_KEY=
GWIS_BASE_URL=
GEE_PROJECT_ID=

PILOT_AOI_PATH=/app/config/pilot_aoi.geojson
ACTIVE_MODEL_PATH=/app/artifacts/models/current
ASSISTANT_MODEL_NAME=sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
ASSISTANT_CONFIDENCE_THRESHOLD=0.65

MAX_AOI_KM2=10000
MAX_IMAGE_UPLOAD_MB=10
DEFAULT_TIMEZONE=Asia/Ho_Chi_Minh
```

Không commit `.env`. Credential phải được cung cấp qua môi trường chạy.

---

## 20. Trải nghiệm phát triển mục tiêu

Agent phải tạo tài liệu/lệnh để quy trình sau hoạt động sau khi mã nguồn được triển khai:

```bash
cp .env.example .env
docker compose up -d db redis minio
make bootstrap
make migrate
make dev
```

Các target nên có:

- `make bootstrap`: cài dependency/khởi tạo bucket và dữ liệu cấu hình.
- `make migrate`: migration database.
- `make seed-demo`: dữ liệu demo có thể chạy lại an toàn.
- `make dev`: chạy frontend, API và worker.
- `make test`: test chính.
- `make lint`: format/lint/type check.
- `make export-openapi`: xuất schema API.
- `make backup` và `make restore`: backup/restore local có xác nhận.

Nếu không dùng Makefile, phải cung cấp các lệnh tương đương rõ ràng trong `docs/deployment.md`.

---

## 21. Kiểm thử và đánh giá

### 21.1. Unit test

- Tạo nhãn 3 ngày.
- Rolling feature chỉ dùng quá khứ.
- Khử trùng lặp hotspot.
- Chuyển trạng thái incident.
- Permission và object ownership.
- Intent matching và confidence threshold.
- Geometry validation và tính diện tích.

### 21.2. Integration test

- FIRMS fixture → hotspot rows không trùng.
- Tạo report → xác minh → liên kết incident.
- Tạo forecast job → output layer và metadata.
- dNBR job → statistics và output asset.
- Assistant → proposed action → confirmation → API action.

### 21.3. GIS test

- CRS/bounds đúng.
- Không đổi vị trí khi reproject.
- Area dùng đơn vị phù hợp.
- Geometry hợp lệ.
- Raster NoData, pixel size và band metadata đúng.
- GeoTIFF/COG P1 mở đúng trong QGIS.

### 21.4. ML test

- Không rò rỉ tương lai.
- Split đúng mốc thời gian.
- Feature schema lúc inference khớp lúc train.
- So sánh baseline.
- Báo PR-AUC, Precision, Recall, F1 và calibration.
- Kiểm tra theo mùa/khu vực nếu đủ mẫu.
- Không che giấu kết quả xấu; nếu RF không hơn baseline, báo cáo trung thực và giữ FWI làm nguồn chính.

### 21.5. Assistant test

- Test set chứa diễn đạt mới.
- Báo accuracy/macro-F1 theo intent.
- Mục tiêu tham khảo: ≥85% intent accuracy trên tập test nhỏ được thiết kế hợp lý; đây không phải cam kết nếu dữ liệu không đạt.
- Không thực thi action ngoài allowlist.
- Lệnh thay đổi dữ liệu luôn cần xác nhận.
- Confidence thấp không được tự ý thực hiện.

### 21.6. E2E và bảo mật

- Luồng bảo vệ đầy đủ.
- Token hết hạn/thu hồi.
- Người dùng thường không xác minh được report.
- File giả, path traversal, payload lớn.
- Replay cùng hotspot không tạo trùng.
- Nguồn ngoài lỗi không làm API treo.

---

## 22. Logging, theo dõi và audit

- Log JSON có `request_id`, `job_id`, `user_id` khi phù hợp.
- Phân biệt log ứng dụng và audit nghiệp vụ.
- Metrics tối thiểu: API latency/error rate, queue depth, job duration, external source success, last ingest time.
- Health endpoints cho API, database, Redis và object storage.
- Không cần hệ quan sát cloud trả phí; có thể dùng log file + dashboard admin trong đồ án.

---

## 23. Tiêu chí nghiệm thu P0

Hệ thống được xem là đạt P0 khi:

- Chạy được bằng hướng dẫn sạch trên máy mới/Docker Compose.
- Có auth, RBAC và audit cho hành động chính.
- Bản đồ hiển thị đúng các lớp và cho phép chọn AOI.
- Đồng bộ/replay FIRMS mà không tạo hotspot trùng.
- Hiển thị FWI với nguồn và timestamp.
- Chạy được forecast 3 ngày bằng model version trong pilot AOI; ngoài pilot trả FWI và thông báo rõ.
- Có báo cáo hiện trường, xác minh và liên kết incident.
- Incident chuyển trạng thái đúng và lưu timeline.
- Có một phân tích dNBR hoàn chỉnh cho case demo.
- Dashboard và CSV hoạt động.
- Assistant nhận diện intent, tìm hướng dẫn và yêu cầu xác nhận action ghi dữ liệu.
- Có test tự động cho các luồng quan trọng.
- Có demo offline và tài liệu cài đặt/sử dụng.
- Không yêu cầu API trả phí để bảo vệ.

---

## 24. Kịch bản demo bảo vệ

1. Đăng nhập bằng tài khoản Officer/Analyst.
2. Mở bản đồ và chọn pilot AOI.
3. Hiển thị FWI, nguồn và ngày hiệu lực.
4. Nhập trong hộp chat: “Dự báo khu vực tôi vừa chọn”.
5. Xác nhận; hệ thống chạy/trả forecast 3 ngày, hiển thị RF nếu AOI hợp lệ.
6. Replay gói FIRMS để xuất hiện hotspot mới.
7. Chứng minh ingest lại không tạo trùng.
8. Reporter gửi báo cáo có ảnh và vị trí gần hotspot.
9. Verifier xác minh; Officer tạo incident và chuyển sang `active`.
10. Xem timeline và dashboard cập nhật.
11. Chạy phân tích trước/sau cháy, xem dNBR và diện tích.
12. Xuất CSV/báo cáo.
13. Đóng incident hoặc chuyển `contained` rồi `closed`.

Chuẩn bị video và ảnh chụp dự phòng cho từng bước nếu dịch vụ ngoài không khả dụng.

---

## 25. Lộ trình triển khai

| Thời gian | Kết quả cần đạt |
|---|---|
| 24/08–18/09/2026 | Chốt yêu cầu, tài liệu, nguồn dữ liệu, pilot AOI và kiến trúc |
| 19/09–02/10/2026 | Use case, database, API contract, wireframe, Docker nền tảng |
| 03/10–16/10/2026 | Auth/RBAC, audit, catalog và khung frontend/backend |
| 17/10–30/10/2026 | WebGIS, AOI, FIRMS ingest, dedup và demo replay |
| 31/10–13/11/2026 | FWI, pipeline dữ liệu lịch sử và feature table |
| 14/11–22/11/2026 | Random Forest, evaluation, model registry và assistant |
| 23/11–29/11/2026 | Report, incident, dashboard, dNBR tối thiểu và tích hợp |
| 30/11–04/12/2026 | Freeze P0, kiểm thử, báo cáo, demo và tài liệu |
| 07/12–09/12/2026 | Nộp 02 bản báo cáo theo kế hoạch Khoa |
| 10/12–27/12/2026 | Slide, video, rehearsal, sửa lỗi nghiêm trọng; không mở rộng tính năng |
| 28/12/2026–01/01/2027 | Bảo vệ theo lịch phân công |
| 02/01–14/01/2027 | Chỉnh sửa theo Hội đồng, đóng gói Word/PPT/source/hướng dẫn |
| 15/01/2027 | Nộp sản phẩm và báo cáo hoàn chỉnh |

---

## 26. Quy tắc làm việc cho agent

### 26.1. Thứ tự bắt buộc

1. Đọc toàn bộ README.
2. Kiểm tra repository và trạng thái hiện tại.
3. Viết/đọc decision log liên quan.
4. Chọn một lát cắt nhỏ có thể kiểm thử.
5. Viết migration/schema và contract trước khi nối UI.
6. Cài đặt, test, cập nhật tài liệu.
7. Chỉ chuyển sang module sau khi module hiện tại có Definition of Done.

Thứ tự module khuyến nghị:

`foundation → auth/RBAC → catalog/AOI → FIRMS → FWI → reports/incidents → RF → assistant → dNBR → dashboard/export → hardening`.

### 26.2. Không được tự ý

- Đổi tên đề tài hoặc khóa hệ thống theo Tây Nguyên.
- Thay FWI bằng RF làm nguồn duy nhất.
- Thêm LLM/API trả phí.
- Dùng dữ liệu test để chọn mô hình/threshold.
- Gọi hotspot là cháy đã xác minh.
- Commit secret hoặc dữ liệu lớn/cá nhân.
- Viết logic quyền chỉ ở frontend.
- Tạo microservice/Kubernetes khi chưa có nhu cầu thực tế.
- Mở rộng P2 trước khi P0 chạy end-to-end.

### 26.3. Definition of Done cho mỗi thay đổi

- Có acceptance criteria rõ.
- Code format/lint qua.
- Có test phù hợp và test qua.
- Migration có thể chạy từ database sạch.
- Không lộ secret.
- API/schema/tài liệu được cập nhật.
- Có empty/loading/error/permission states ở UI nếu liên quan.
- Có cách demo và rollback hợp lý.

### 26.4. Những quyết định phải hỏi người phụ trách

- Polygon chính xác của pilot AOI.
- Credential và quota nguồn dữ liệu.
- Bộ ngưỡng FWI/dNBR/RF cuối cùng.
- Chọn Material UI hay Ant Design.
- Mức công khai vị trí báo cáo.
- Môi trường triển khai ngoài laptop.
- Bất kỳ thay đổi nào làm tăng phạm vi P0 hoặc thêm chi phí.

### 26.5. Quy ước chất lượng mã nguồn

- TypeScript bật strict mode; hạn chế `any`, mọi payload API phải có kiểu.
- Python có type hint cho service/pipeline quan trọng; dùng formatter và linter thống nhất như Black/Ruff.
- Không đặt nghiệp vụ trong React component hoặc Django view quá lớn; tách service/use-case có test.
- Không truy vấn database lặp trong vòng lặp; kiểm tra N+1 và thêm index dựa trên truy vấn thực tế.
- Không sửa trực tiếp schema production; mọi thay đổi qua migration.
- Không dùng magic number cho ngưỡng khoa học/nghiệp vụ; đưa vào cấu hình có phiên bản.
- Error message cho người dùng bằng ngôn ngữ dễ hiểu; log kỹ thuật không lộ ra UI.
- Commit nhỏ, mô tả đúng thay đổi; không trộn refactor lớn với tính năng mới nếu không cần thiết.
- Dependency mới phải có lý do, license phù hợp và không trùng chức năng thư viện sẵn có.
- README, OpenAPI, data dictionary và model card phải được cập nhật cùng thay đổi liên quan.

---

## 27. Rủi ro và phương án xử lý

| Rủi ro | Giảm thiểu |
|---|---|
| Phạm vi quá rộng | Khóa P0/P1/P2; không làm P2 trước |
| Thiếu ground truth cháy đã xác minh | Gọi nhãn đúng là hotspot; bổ sung xác minh thủ công cho case demo |
| Mất cân bằng dữ liệu | Class weight, PR-AUC, sampling có kiểm soát |
| Rò rỉ tương lai | `available_time`, temporal split, pipeline test |
| API ngoài lỗi/quota | Cache, retry, fixture/replay demo |
| Ảnh nhiều mây | Composite, QA mask, ghi tỷ lệ mây và giới hạn |
| Raster lớn | AOI quota, job async, COG/windowed I/O |
| RF không hơn baseline | Báo cáo trung thực; FWI vẫn là nguồn chính |
| Trợ lý hiểu sai | Confidence threshold, allowlist và confirmation |
| Thiếu thời gian | Freeze tính năng ngày 04/12; ưu tiên luồng demo end-to-end |

---

## 28. Tài liệu khoa học và hệ thống liên quan

Không dùng luật, nghị định hoặc quyết định hành chính làm tài liệu tham khảo kỹ thuật chính.

### 28.1. Nghiên cứu trong nước

1. Lê Ngọc Hoàn, Trần Quang Bảo (2018), “Ứng dụng thuật toán trích xuất điểm dị thường nhiệt từ ảnh vệ tinh MODIS để phát hiện cháy rừng ở Việt Nam”, *Tạp chí Khoa học và Công nghệ Lâm nghiệp*, số 1, 94–102.
2. Phạm Minh Hải, Vũ Ngọc Phan (2018), “Ứng dụng công nghệ viễn thám và GIS nghiên cứu vật liệu cháy trong các kiểu rừng phục vụ công tác phòng chống cháy rừng tại tỉnh Bắc Giang”, *Tạp chí Khoa học Đo đạc và Bản đồ*, số 35, 29–37. DOI: `10.54491/jgac.2018.35.264`.
3. Đỗ Thị Phương Thảo, Nguyễn Mạnh Hải, Vũ Khánh Linh, Nguyễn Danh Đức (2017), “Phân tích đa tiêu chí trong thành lập bản đồ dự báo nguy cơ cháy rừng”, *Tạp chí Khoa học Kỹ thuật Mỏ – Địa chất*, tập 58, kỳ 4, 56–65.
4. Đoàn Thị Nam Phương, Trịnh Lê Hùng, Nguyễn Văn Trung, Lê Thị Thu Hà (2023), “Nghiên cứu xây dựng bộ dữ liệu đầu vào cho mô hình dự báo nguy cơ cháy rừng khu vực phía Tây tỉnh Nghệ An từ dữ liệu viễn thám và GIS”, *Tạp chí Khoa học Đo đạc và Bản đồ*, số 58, 10–17. DOI: `10.54491/jgac.2023.58.704`.
5. Trần Xuân Trường, Lê Thanh Nghị, Nguyễn Như Hùng, Lê Hùng Chiến (2023), “Đánh giá nguy cơ cháy rừng khu vực tỉnh Phú Yên từ dữ liệu viễn thám và GIS trên cơ sở kỹ thuật học máy Random Forest”, *Tạp chí Khoa học Đo đạc và Bản đồ*, số 57, 47–54. DOI: `10.54491/jgac.2023.57.697`.
6. Đoàn Thị Nam Phương, Trịnh Lê Hùng, Nguyễn Văn Trung, Lê Thị Thu Hà, Lê Văn Phú (2024), “Ứng dụng dữ liệu địa không gian và kỹ thuật học máy trong dự báo nguy cơ cháy rừng, thử nghiệm tại khu vực phía Tây tỉnh Nghệ An”, *Tạp chí Khoa học Kỹ thuật Mỏ – Địa chất*, tập 65, kỳ 5, 50–60. DOI: `10.46326/JMES.2024.65(5).06`.
7. Từ Bảo Nghi, Châu Hồng Thắng, Nguyễn Hồng Nhung, Đoàn Minh Duy, Trần Thị Thu Khánh (2025), “Ứng dụng hệ thống thông tin địa lí và phân tích thứ bậc đánh giá nguy cơ cháy rừng trên đất than bùn ở Vườn quốc gia U Minh Hạ, tỉnh Cà Mau”, *Tạp chí Khoa học Trường Đại học Sư phạm TP.HCM*, 22(12), 2167–2178. DOI: `10.54607/hcmue.js.22.12.4727(2025)`.

### 28.2. Hệ thống, dữ liệu và nghiên cứu quốc tế

- NASA FIRMS: <https://firms.modaps.eosdis.nasa.gov/>
- GWIS: <https://gwis.jrc.ec.europa.eu/>
- Forest Watcher: <https://forestwatcher.globalforestwatch.org/>
- ERA5-Land: <https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land>
- MOD13Q1 NDVI: <https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD13Q1>
- MCD12Q1 Land Cover: <https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MCD12Q1>
- SRTM 30 m: <https://developers.google.com/earth-engine/datasets/catalog/USGS_SRTMGL1_003>
- Jain, P. et al. (2020), “A Review of Machine Learning Applications in Wildfire Science and Management”, *Environmental Reviews*, 28(4), 478–505. DOI: `10.1139/er-2020-0019`.
- Apostolakis, A. et al. (2022), “Estimating Next Day’s Forest Fire Risk via a Complete Machine Learning Methodology”, *Remote Sensing*, 14(5), 1222. DOI: `10.3390/rs14051222`.
- Reimers, N., Gurevych, I. (2019), “Sentence-BERT: Sentence Embeddings Using Siamese BERT-Networks”, *EMNLP-IJCNLP 2019*, 3982–3992. DOI: `10.18653/v1/D19-1410`.

---

## 29. Thuật ngữ viết tắt

| Viết tắt | Nghĩa |
|---|---|
| AOI | Area of Interest |
| API | Application Programming Interface |
| COG | Cloud-Optimized GeoTIFF |
| DEM | Digital Elevation Model |
| dNBR | Differenced Normalized Burn Ratio |
| FIRMS | Fire Information for Resource Management System |
| FRP | Fire Radiative Power |
| FWI | Fire Weather Index |
| GIS | Geographic Information System |
| NBR | Normalized Burn Ratio |
| NDVI | Normalized Difference Vegetation Index |
| NRT | Near Real-Time |
| RBAC | Role-Based Access Control |
| RF | Random Forest |
| SRID | Spatial Reference System Identifier |
| VIIRS | Visible Infrared Imaging Radiometer Suite |

---

## 30. Trạng thái các quyết định còn mở

| Quyết định | Trạng thái | Người chốt |
|---|---|---|
| Tên đề tài không kèm “Tây Nguyên” | Đã chốt | GVHD/Sinh viên |
| Tây Nguyên là pilot, phương pháp tổng quát | Đã chốt | GVHD/Sinh viên |
| FWI chính, RF thử nghiệm 3 ngày | Đã chốt | Sinh viên |
| Trợ lý không dùng LLM trả phí | Đã chốt | Sinh viên |
| Pilot AOI cụ thể | Chưa chốt | Sinh viên + GVHD |
| UI library | Chưa chốt | Nhóm triển khai |
| Ngưỡng RF/dNBR cuối cùng | Chốt sau validation | Nhóm nghiên cứu |
| Môi trường triển khai ngoài máy local | Chưa cần cho P0 | Sinh viên |

Khi một quyết định được chốt, cập nhật bảng này và tạo ADR ngắn trong `docs/decisions/`.
