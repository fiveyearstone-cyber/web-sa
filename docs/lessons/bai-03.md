# Bài 3 — Database tổng quan và DDD tổng quan

> Bắt đầu 2026-12-16. Phần A (database) đã giảng. Phần B (DDD tổng quan) chưa giảng.
> Thứ tự do người học chọn: lý thuyết → thực hành nhỏ → ôn lại phần còn yếu.

## Mục tiêu

- Hiểu vì sao cần database và mô hình quan hệ (bảng, khoá, quan hệ, ràng buộc).
- Hiểu transaction, ACID, index ở mức khái niệm.
- Biết chọn SQL hay NoSQL, và vì sao dự án dùng PostgreSQL.

---

# PHẦN A — Database tổng quan

## A1. Vì sao không lưu dữ liệu vào file

Giả sử lưu đơn hàng vào một file JSON. Bốn vấn đề:

1. **Tìm chậm:** file lớn dần, tìm một đơn phải đọc cả file.
2. **Ghi đè nhau:** hai request cùng ghi file, cái sau xoá thay đổi của cái trước (lost update của Bài 2).
3. **Hỏng giữa chừng:** mất điện khi đang ghi, file chỉ còn một nửa.
4. **Không ai chặn dữ liệu sai:** ghi tồn kho -5 cũng được.

Hệ quản trị cơ sở dữ liệu (DBMS) giải cả bốn. PostgreSQL là một DBMS.

## A2. Mô hình quan hệ

| Khái niệm | Nghĩa | Ví dụ |
|---|---|---|
| Bảng (table) | Danh sách một loại thứ | Bảng đơn hàng |
| Hàng (row) | Một bản ghi | Đơn số 1001 |
| Cột (column) | Một thuộc tính, có kiểu dữ liệu | Tổng tiền, ngày tạo |
| **Khoá chính** (primary key) | Cột định danh duy nhất mỗi hàng | Mã đơn |
| **Khoá ngoại** (foreign key) | Cột trỏ tới khoá chính bảng khác | Mã khách trong bảng đơn |

Ba loại quan hệ:

| Quan hệ | Ví dụ | Cách biểu diễn |
|---|---|---|
| 1–1 | Khách – hồ sơ | Khoá ngoại, có thể trùng khoá chính |
| 1–n | Khách – nhiều đơn | Khoá ngoại nằm ở phía "n" (bảng đơn) |
| n–n | Đơn – sản phẩm | Cần **bảng trung gian** (dòng đơn): mỗi hàng là một cặp đơn–sản phẩm kèm số lượng, giá |

## A3. Ràng buộc: hàng rào cuối cùng

| Ràng buộc | Chặn gì | Ví dụ |
|---|---|---|
| NOT NULL | Thiếu giá trị | Đơn phải có khách |
| UNIQUE | Trùng | Idempotency key, email |
| CHECK | Giá trị sai điều kiện | Số lượng tồn >= 0 |
| FOREIGN KEY | Trỏ vào hàng không tồn tại | Dòng đơn trỏ sản phẩm đã xoá |

Quy tắc nghiệp vụ nằm ở Domain, nhưng ràng buộc của database là **lớp bảo vệ cuối**: code có lỗi hoặc hai request đua nhau thì database vẫn chặn được. Hai lớp bổ sung nhau, không thay thế nhau.

Hai điều bạn đã tự đề xuất ở Bài 1–2 chính là ràng buộc: idempotency key (UNIQUE) và kho không âm (CHECK).

## A4. Chuẩn hoá và cố ý lặp dữ liệu

**Chuẩn hoá:** mỗi sự thật lưu ở **một chỗ**, chỗ khác chỉ trỏ tới bằng khoá. Sửa tên khách một nơi là xong.

Ngoại lệ có chủ đích: dòng đơn hàng **chép lại** tên và giá sản phẩm lúc đặt (câu hỏi "đơn cũ hiển thị giá nào" ở Bài 2). Đó là bản chụp lịch sử, không phải lặp dữ liệu vô ý.

## A5. SQL là gì

SQL là ngôn ngữ **khai báo**: bạn nói "muốn gì", database tự chọn "làm thế nào". Tương tự LINQ sau này.

- Nhóm đọc: lấy, lọc, sắp xếp, tổng hợp.
- Nhóm ghi: thêm, sửa, xoá.
- Nhóm định nghĩa cấu trúc: tạo bảng, ràng buộc, index.
- **JOIN**: ghép các bảng theo khoá, ví dụ ghép đơn với khách.

Học chi tiết và thực hành ở Giai đoạn 4.

## A6. Transaction và ACID

**Transaction (giao dịch):** gói nhiều bước thành một. Hoặc tất cả thành công, hoặc không bước nào có hiệu lực. Giống chuyển khoản: trừ tiền người gửi và cộng tiền người nhận không thể chỉ làm một nửa.

Đặt hàng gồm 3 bước: tạo đơn, trừ kho, xoá giỏ. Gói thành một giao dịch thì lỗi giữa chừng không để lại đơn mà kho chưa trừ.

| Chữ | Tên | Nghĩa |
|---|---|---|
| **A** | Atomicity (nguyên tử) | Tất cả hoặc không gì cả |
| **C** | Consistency (nhất quán) | Xong giao dịch thì mọi ràng buộc vẫn đúng |
| **I** | Isolation (cô lập) | Giao dịch chạy đồng thời không thấy kết quả dở dang của nhau |
| **D** | Durability (bền) | Đã xác nhận thì mất điện vẫn còn |

**Đồng thời** là chỗ khó nhất. Hai người mua món cuối cùng:

- Cách sai: đọc tồn kho (còn 1), kiểm tra, rồi mới ghi (trừ 1). Hai người cùng đọc "còn 1" nên cả hai qua.
- Cách đúng: gộp kiểm tra và trừ thành **một thao tác nguyên tử** ("trừ 1 nếu còn đủ"), hoặc dùng ràng buộc CHECK, hoặc khoá lạc quan (ConcurrencyStamp bạn từng dùng).

Mức cô lập (isolation level) là mức "cô lập" nhiều hay ít giữa các giao dịch. Bốn mức, đánh đổi giữa an toàn và tốc độ: Read Uncommitted, Read Committed (**mặc định của PostgreSQL**), Repeatable Read, Serializable. Học sâu ở GĐ 4.

## A7. Index

**Index** giống mục lục cuốn sách: tìm theo mục lục thay vì lật từng trang.

- Không có index: database đọc **cả bảng** (full scan).
- Có index: nhảy thẳng tới hàng cần tìm (thường dùng cấu trúc cây B-tree).
- **Cái giá:** tốn dung lượng, mỗi lần thêm/sửa/xoá phải cập nhật cả index, nên ghi chậm hơn.
- Nên đặt cho cột hay dùng để lọc, ghép (khoá ngoại), sắp xếp. Không nên đặt cho bảng nhỏ hoặc cột chỉ có vài giá trị khác nhau (ví dụ giới tính).
- Khoá chính và UNIQUE tự có index.

## A8. SQL hay NoSQL, và vì sao PostgreSQL

| Loại | Ví dụ | Mạnh ở | Trong e-commerce |
|---|---|---|---|
| Quan hệ (SQL) | PostgreSQL, SQL Server, MySQL | Quan hệ, ràng buộc, giao dịch | **Gần như toàn bộ nghiệp vụ** |
| Document | MongoDB | Dữ liệu dạng cây, thay đổi cấu trúc liên tục | Ít cần |
| Key-value | Redis | Cực nhanh, dữ liệu tạm | Cache, giỏ hàng tạm (GĐ 7) |
| Tìm kiếm | Elasticsearch | Tìm văn bản, lọc nhiều chiều | Tìm sản phẩm khi lớn (GĐ 8) |

**Elasticsearch** (hỏi thêm 2026-12-16) là **công cụ tìm kiếm** xây trên Lucene, không phải nguồn dữ liệu gốc. Lưu dạng tài liệu (document) và dùng **inverted index** (từ → danh sách tài liệu chứa từ đó, như mục tra từ cuối sách). Mạnh ở tìm văn bản, xếp hạng độ khớp, gõ sai, gợi ý, lọc nhiều chiều; yếu ở giao dịch và ràng buộc, dữ liệu mới có độ trễ. Thực tế: dữ liệu gốc ở PostgreSQL rồi **sao chép sang** Elasticsearch (đồng bộ bằng outbox, GĐ 8). Catalog nhỏ/vừa thì tìm kiếm văn bản có sẵn của PostgreSQL là đủ. Giấy phép đã đổi nhiều lần (có bản fork OpenSearch), xem kỹ khi dùng.

Chọn PostgreSQL: miễn phí, mã nguồn mở với giấy phép rộng rãi, đầy đủ tính năng giao dịch và ràng buộc, hỗ trợ dữ liệu JSON, rất phổ biến và có provider tốt cho EF Core. Cài trực tiếp trên máy, không dùng Docker (theo phạm vi khoá học).

## A9. Database trong kiến trúc đã học

- Truy cập database là việc của **Infrastructure** (cửa ra). Domain và Application không biết PostgreSQL.
- Modular monolith: mỗi module **làm chủ dữ liệu riêng**. Cách thực tế: cùng một database nhưng mỗi module một nhóm bảng riêng (schema), module khác không đọc thẳng bảng của nhau. Giữ được điều này thì sau này mới tách service được.

---

## Thực hành nhỏ A (trên giấy, khoảng 30 phút, chưa cần cài PostgreSQL)

Thiết kế các bảng cho 2 module:

- **Catalog:** sản phẩm, danh mục.
- **Ordering:** đơn hàng, dòng đơn hàng.

Với mỗi bảng ghi:
- Tên bảng; các cột (tên và kiểu dữ liệu mô tả bằng lời: số nguyên, chuỗi, số tiền, thời điểm...).
- Khoá chính, khoá ngoại.

**Tiêu chí hoàn thành:**
1. Có ít nhất 4 bảng, và sơ đồ quan hệ (ASCII hoặc Mermaid) ghi rõ 1–n hoặc n–n.
2. Có ít nhất **3 ràng buộc ngoài khoá**, trong đó có ràng buộc chặn "số lượng tồn âm" hoặc "số lượng đặt hàng <= 0".
3. Trả lời: dòng đơn hàng lưu giá ở đâu, vì sao không chỉ trỏ tới giá của sản phẩm?
4. Trả lời: bảng dòng đơn hàng có nên có khoá ngoại trỏ sang bảng sản phẩm của Catalog không? Nêu lợi và hại của hai lựa chọn.
5. Idempotency key của lệnh đặt hàng lưu ở bảng nào, và dùng ràng buộc gì để chặn đặt trùng?

## Ôn lại phần còn yếu (làm sau thực hành)

Danh sách đã ghi: cặp 409/412 và mã 428, các trường ProblemDetails, idempotency key khi hoàn tiền, composition root (Api tham chiếu Infrastructure), cohesion.

---

# PHẦN B — DDD tổng quan (giảng 2026-12-16)

## B1. DDD là gì

**DDD (Domain-Driven Design, thiết kế hướng nghiệp vụ)**, do Eric Evans đề xuất năm 2003: thiết kế phần mềm xoay quanh **mô hình của nghiệp vụ**. Vấn đề nó giải: lập trình viên và người làm nghiệp vụ hiểu khác nhau, nên code sai ý. Hai nửa:

| Nửa | Trả lời | Học ở |
|---|---|---|
| **Strategic** (chiến lược) | Chia hệ thống thành các vùng nghiệp vụ thế nào, chúng nói chuyện với nhau ra sao | GĐ 8 |
| **Tactical** (chiến thuật) | Viết bên trong một vùng thế nào | GĐ 6 |

## B2. Ngôn ngữ chung (ubiquitous language)

Cả nhóm dùng **một bộ từ**, từ cuộc họp tới tài liệu tới tên trong code. Shop nói "huỷ đơn" mà code có thao tác "xoá đơn" là lệch ngôn ngữ, về sau sẽ hiểu sai. Trạng thái "Giao thất bại" ở Bài 2 là một từ trong ngôn ngữ chung.

## B3. Bounded context và subdomain

- **Bounded context (ngữ cảnh có ranh giới):** vùng mà một từ có **một nghĩa duy nhất**. "Sản phẩm" ở Catalog là tên, ảnh, giá; ở Inventory là số lượng, vị trí kho. Trong modular monolith, thường **một module = một bounded context**.
- **Subdomain (miền con)** chia theo giá trị với kinh doanh:

| Loại | Nghĩa | Ví dụ e-commerce | Xử lý |
|---|---|---|---|
| Core | Tạo lợi thế cạnh tranh | Ordering, khuyến mãi, định giá | Đầu tư công sức, tự làm |
| Supporting | Cần nhưng không đặc thù | Catalog, Inventory | Làm gọn |
| Generic | Ai cũng giống nhau | Thanh toán, thông báo, đăng nhập | Dùng sẵn hoặc mua |

## B4. Các khối xây bên trong (tactical)

| Khối | Nghĩa | Ví dụ |
|---|---|---|
| **Entity** | Có **danh tính**; đổi thuộc tính vẫn là nó | `Order` mã 1001, khách đổi địa chỉ vẫn là khách đó |
| **Value Object** | Không có danh tính, **xác định bằng giá trị**, bất biến | `Money` 100.000 VND, `Address`. Hai tờ 100k đổi cho nhau được |
| **Aggregate** | Nhóm đối tượng coi như **một khối nhất quán**, truy cập qua **aggregate root** | `Order` (root) + các dòng đơn bên trong |
| **Domain Event** | Điều **đã xảy ra** trong nghiệp vụ, tên ở quá khứ | "Đơn đã được đặt", "Đơn đã bị huỷ" |
| **Domain Service** | Logic nghiệp vụ không thuộc riêng entity nào | Hiếm dùng, đừng lạm dụng |
| Repository | Lấy/lưu **aggregate** (đã học) | `IOrderRepository`, không có repository riêng cho dòng đơn |

Quy tắc aggregate:
1. Muốn sửa dòng đơn phải **đi qua `Order`**, vì chỉ `Order` mới biết tổng tiền đúng, đơn đã giao chưa.
2. Một giao dịch chỉ sửa **một** aggregate.
3. Aggregate khác chỉ tham chiếu bằng **ID**, không giữ nguyên đối tượng. `Order` giữ mã sản phẩm, không giữ cả `Product`.
4. Aggregate là **ranh giới giao dịch và khoá đồng thời**: ConcurrencyStamp đặt ở root.

Domain Event giải bài toán "gửi thông báo lỗi thì không được huỷ đơn" (Bài 2): đơn đặt xong phát ra sự kiện, Notification lắng nghe và xử lý riêng.

**Rich model và anemic model:**
- **Anemic:** entity chỉ chứa dữ liệu, logic nằm ở service hoặc repository. Đây là kiểu "logic nằm trong repository" mà bạn thấy không đúng.
- **Rich:** `Order` **tự biết** mình huỷ được hay không. Hợp với hướng DDD.

## B5. Khi nào KHÔNG dùng DDD

- CRUD đơn giản, ít quy tắc: DDD thừa.
- Không có người am hiểu nghiệp vụ để trao đổi: mất phần giá trị chính.
- Prototype ngắn hạn.

Cái giá: học khó, mất thời gian mô hình hoá, nhiều lớp và khái niệm. **Áp dụng chọn lọc**: không cần DDD tactical cho cả hệ thống, chỉ dùng đầy đủ ở subdomain core (Ordering). Catalog có thể làm CRUD đơn giản.

## B6. Ánh xạ vào project

| DDD | Trong 4 project |
|---|---|
| Entity, Value Object, Aggregate, Domain Event | **Domain** |
| Use case (application service) | **Application** |
| Repository (interface) | Application (hoặc Domain), cài đặt ở **Infrastructure** |
| Bounded context | Mỗi **module** |

Lộ trình: `record` và immutability (GĐ 2) giúp viết Value Object; DDD tactical (GĐ 6); DDD strategic (GĐ 8).

**Chưa kiểm tra:** người học bỏ qua thực hành nhỏ A và bài ôn, chuyển sang vào code (2026-12-16).
