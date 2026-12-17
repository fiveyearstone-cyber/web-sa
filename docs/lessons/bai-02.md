# Bài 2 — REST & thiết kế API, tổng quan kiến trúc, phân tích nghiệp vụ

> **Bản soạn lại ngày 2026-11-18** từ `docs/learning-log.md`. Bài giảng gốc (2026-11-16) không được lưu nguyên văn. Vì vậy câu chữ của câu hỏi và bài tập có thể khác bản gốc, nhưng chủ đề và mục tiêu giữ nguyên. Từ nay nội dung mỗi bài được lưu trong thư mục `docs/lessons/`.

## Mục tiêu

- Thiết kế được URI, method, status code cho API theo phong cách REST; biết khi nào RPC hợp lý hơn.
- Xử lý được các hành động không phải CRUD (huỷ đơn, hoàn tiền, đổi giá) và lỗi (ProblemDetails).
- Hiểu vì sao cần kiến trúc; phân biệt các kiểu kiến trúc chính ở mức bản đồ.
- Phân tích nghiệp vụ thương mại điện tử: actor, use case, module.

## Trạng thái

| Phần | Nội dung | Trạng thái |
|---|---|---|
| A | REST & thiết kế API | Đã giảng. **Còn nợ**: bảng BT3 sửa đầy đủ, 5 câu kiểm tra, tóm tắt R1 |
| B | Tổng quan kiến trúc phần mềm | Đã giảng, 5 câu kiểm tra xong. **Còn nợ**: sơ đồ phụ thuộc, tóm tắt R2 |
| C | Phân tích nghiệp vụ e-commerce | C1 xong; C2 AI chữa (người học chưa tự làm); xong C1, C3; C2 AI chữa |

**Thứ tự đề xuất:** Bài tập C2 → C3 → trả nợ Phần B, Phần A → đóng Bài 2.

---

# PHẦN A — REST & thiết kế API (ôn tập)

## A1. REST là gì

- REST là **phong cách kiến trúc** (Roy Fielding, 2000), không phải giao thức hay chuẩn. Một API "RESTful" là API tuân theo các ràng buộc: client–server, stateless, cacheable, uniform interface, layered system.
- **Richardson Maturity Model** (thang đo mức "REST" của API):

| Level | Đặc điểm | Ví dụ |
|---|---|---|
| 0 | Một URL, mọi thứ đi qua POST | `POST /api` với body ghi "hành động gì" |
| 1 | Có khái niệm resource, mỗi resource một URL | `/products`, `/orders` nhưng vẫn chỉ dùng POST |
| 2 | Dùng đúng HTTP method và status code | `GET /products/5` → 200, `POST /orders` → 201 |
| 3 | HATEOAS: response kèm link chỉ bước tiếp theo | Đơn hàng trả kèm link "huỷ", "thanh toán" |

→ Mục tiêu của khoá: **Level 2**. Level 3 ít API thực tế làm đầy đủ.

- **Resource ≠ bảng database.** Một resource có thể ghép từ nhiều bảng (đơn hàng + dòng đơn hàng), hoặc được tính ra mà không có bảng nào (báo cáo doanh thu, giỏ hàng tính giá).
- **Representation** (cách biểu diễn, thường là JSON) khác resource: cùng một sản phẩm có thể có bản tóm tắt cho danh sách và bản đầy đủ cho trang chi tiết.

## A2. Quy tắc URI

- **Danh từ, số nhiều, nhất quán**: `/products`, `/orders`. URL là "cái gì", method là "làm gì". Không trộn `/order` với `/products`.
- **kebab-case**: `/product-categories`.
- **Lồng không quá sâu** (tối đa khoảng 2 cấp): `/customers/{id}/orders` được, `/customers/{id}/orders/{id}/items/{id}/reviews` thì quá sâu.
- **Singleton resource**: `/me/cart` (giỏ hàng của người đang đăng nhập, mỗi người chỉ có một).
- **Path** dùng để định danh resource; **query string** dùng để lọc, sắp xếp, phân trang (`/products?category=phone&sort=price`). Bỏ query string thì vẫn là cùng resource (danh sách sản phẩm). Lưu ý: với cache, URI đầy đủ (gồm query) là một khoá cache riêng.
- **BOLA/IDOR**: đừng tin id trên URL. `GET /orders/123` phải kiểm tra đơn 123 có thuộc người đang gọi không. Đây là lỗi bảo mật API phổ biến nhất (OWASP API Top 10, mục 1).

## A3. Method — safe và idempotent

| Method | Safe (không đổi trạng thái) | Idempotent | Ghi chú |
|---|---|---|---|
| GET, HEAD | Có | Có | Chỉ đọc |
| PUT | Không | Có | Thay **toàn bộ** resource |
| DELETE | Không | Có | Xoá lần 2: trạng thái không đổi thêm (response có thể là 404, vẫn idempotent) |
| POST | Không | Không | Tạo mới hoặc hành động |
| PATCH | Không | **Không đảm bảo** | Tuỳ nội dung: đặt giá trị tuyệt đối thì idempotent, thay đổi tương đối thì không |

**Idempotent, nói chính xác:**
- Gửi 1 lần hay n lần thì **trạng thái server** (dữ liệu server lưu mà request sau quan sát được) cũng như nhau. Viết dạng toán: f(f(x)) = f(x).
- Idempotent **không** có nghĩa là "không thay đổi gì". Lần đầu vẫn thay đổi, chỉ là **không thay đổi THÊM** sau lần đầu.
- Response có thể khác nhau giữa các lần (204 rồi 404), không ảnh hưởng.
- Ví dụ đời thường: nút gọi thang máy (bấm 5 lần vẫn chỉ gọi 1 lần), công tắc "bật" (bật khi đang bật vẫn là bật). Ngược lại: nút "tăng âm lượng".

**Idempotent là lời hứa (hợp đồng) của đặc tả, không phải thứ framework tự đảm bảo.**
- PUT với body "tăng giá 10%" là **phá hợp đồng** (lỗi thiết kế). Nó nguy hiểm vì client, proxy và thư viện HTTP được phép **tự gửi lại** request idempotent khi mạng lỗi → giá tăng 2 lần.
- Quy tắc: **thay đổi tuyệt đối** ("giá = 110.000") → idempotent; **thay đổi tương đối** ("giá + 10%", "số lượng + 1") → không idempotent, nên dùng POST.

**PUT và PATCH:**
- PUT thay toàn bộ → nguy cơ **mass assignment** (client gửi kèm trường không được phép sửa như trạng thái, tổng tiền). Giống `$fillable` của Laravel: phải giới hạn trường client được gửi bằng DTO (Data Transfer Object, đối tượng chỉ chứa dữ liệu trao đổi qua API).
- PATCH có hai định dạng chuẩn: **JSON Merge Patch** (RFC 7396, gửi các trường cần đổi) và **JSON Patch** (RFC 6902, gửi danh sách thao tác).

**Trường do server tự quản lý** (client không được gửi): id, thời điểm tạo/sửa, người tạo, **số lượng tồn** (phải đi qua luồng nhập kho/xuất kho), lượt bán, điểm đánh giá, version/ConcurrencyStamp. Mã SKU tuỳ nghiệp vụ.

## A4. Hai bài toán thường bị nhầm ⚠️ (điểm yếu đang củng cố)

| | **Gửi lại request** (duplicate) | **Sửa đồng thời** (lost update) |
|---|---|---|
| Chuyện gì xảy ra | Cùng một ý định bị gửi 2 lần: mạng lỗi rồi client gửi lại, người dùng bấm 2 lần | Hai người cùng đọc bản cũ, cùng sửa, người ghi sau đè mất thay đổi của người trước |
| Không có retry thì còn xảy ra không? | Không | **Vẫn xảy ra** |
| Bản chất | Một ý định bị thực hiện nhiều lần | Race kiểu read-modify-write (giống `x++` ở Bài 1) |
| Thường gặp ở | **Tạo mới**: đặt hàng, thanh toán, hoàn tiền, nhập kho | **Sửa cái đã có**: đổi giá, sửa thông tin sản phẩm |
| Giải pháp | Thiết kế idempotent; **Idempotency-Key**; id do client cấp + unique constraint | **Optimistic concurrency**: version/ConcurrencyStamp; **ETag + If-Match** → 412 |

**Phép thử:** *"Hành động này TẠO MỚI một thứ, hay SỬA một thứ đã có dựa trên bản mình đã đọc trước đó?"*

Lưu ý: ConcurrencyStamp **không** giải quyết được việc POST tạo đơn bị gửi 2 lần (hai đơn mới, không có bản cũ nào để so stamp).

**Idempotency key (tổng quan, học sâu ở GĐ 7):**
- Client sinh một key cho **một ý định** của người dùng. Gửi lại vì lỗi mạng thì giữ key cũ; người dùng có ý định mới thì sinh key mới.
- Server lưu: key + "dấu vân tay" của request (hash body) + response. Gặp lại key thì **phát lại response cũ**, không làm lại.
- Cùng key nhưng body khác → báo lỗi. Key đang được xử lý dở → báo xung đột.
- Phạm vi key theo user; key có thời hạn (TTL).
- Lưu key và thực hiện hành động phải **nguyên tử** (atomic), nếu không vẫn có khe hở.
- Header `Idempotency-Key`: bản nháp IETF, phổ biến nhờ Stripe.

## A5. Status code

**Nhóm:** 1xx thông tin · 2xx thành công · 3xx chuyển hướng · 4xx lỗi phía client (client sửa request thì có thể thành công) · 5xx lỗi phía server (client không sửa được).

**Thành công:**

| Code | Khi nào |
|---|---|
| 200 OK | Thành công, có body trả về |
| 201 Created | **Tạo ra resource mới có URI riêng**. Kèm header `Location` trỏ tới **resource MỚI** đó (không phải resource cha) |
| 202 Accepted | Đã nhận, **xử lý sau** (bất đồng bộ). Kèm `Location` tới resource theo dõi trạng thái |
| 204 No Content | Thành công, không có body |

**Cây quyết định 4xx:**

```
Request sai định dạng, thiếu trường, JSON hỏng?              → 400 Bad Request
Chưa xác thực (server không biết bạn là ai)?                → 401 Unauthorized
Biết bạn là ai nhưng bạn không có quyền?                    → 403 Forbidden
Resource không tồn tại (hoặc không muốn lộ là có tồn tại)?  → 404 Not Found
Xung đột với trạng thái hiện tại (đơn đã giao mà đòi huỷ)?  → 409 Conflict
Đúng định dạng nhưng vi phạm quy tắc nghiệp vụ?             → 422 Unprocessable Content
If-Match không khớp (bạn đang sửa trên bản cũ)?             → 412 Precondition Failed
Bắt buộc gửi If-Match mà không gửi?                         → 428 Precondition Required
Gửi quá nhiều request?                                      → 429 Too Many Requests
```

Ranh giới 409/422 trong thực tế khá mờ. Điều quan trọng là **nhất quán trong toàn API** và ghi rõ trong tài liệu.

**5xx:** 500 lỗi chưa xử lý · 502/504 lỗi ở server phía sau (gateway) · 503 tạm thời không phục vụ (kèm `Retry-After`).

## A6. Hành động không phải CRUD — 4 cách (ví dụ: huỷ đơn)

| Cách | Ví dụ | Ưu | Nhược |
|---|---|---|---|
| 1. Đổi trường trạng thái | `PATCH /orders/{id}` với status = cancelled | Đơn giản | Client "điều khiển" máy trạng thái; khó gắn lý do huỷ; dễ cho phép chuyển trạng thái tuỳ tiện |
| 2. Danh từ hoá hành động | `POST /orders/{id}/cancellation` | Đúng tinh thần REST; có chỗ chứa lý do, người huỷ, thời điểm; tra cứu lại được | Tên đôi khi gượng |
| 3. Custom action | `POST /orders/{id}/cancel` hoặc `/orders/{id}:cancel` (Google AIP) | Thực dụng, dễ hiểu | Lệch khỏi REST thuần |
| 4. RPC | `POST /cancelOrder` | Hợp với API nội bộ, hướng hành động | Mất lợi ích của uniform interface |

**RPC và REST:** REST hướng tài nguyên, RPC hướng hành động. **gRPC** (HTTP/2 + Protobuf) hợp cho giao tiếp nội bộ giữa các service vì nhanh và có hợp đồng chặt. **GraphQL** hợp khi nhiều loại client cần chọn trường dữ liệu khác nhau. Không có lựa chọn nào "đúng tuyệt đối".

## A7. ETag + If-Match (chống lost update)

```
Admin A                          Server                       Admin B
  │ GET /products/5 ───────────►  │                              │
  │ ◄─── 200, ETag: "v7" ──────── │                              │
  │                               │ ◄─────────── GET /products/5 │
  │                               │ ── 200, ETag: "v7" ────────► │
  │ PUT, If-Match: "v7" ────────► │ khớp → lưu, version thành v8 │
  │ ◄─── 200, ETag: "v8" ──────── │                              │
  │                               │ ◄── PUT, If-Match: "v7" ──── │
  │                               │ không khớp (đang là v8)      │
  │                               │ ── 412 Precondition Failed ► │  B phải tải lại rồi sửa
```

ETag ở HTTP chính là ConcurrencyStamp/version ở database, chỉ là đưa ra ngoài theo chuẩn HTTP.

## A8. Tổng quan: versioning, phân trang, lỗi, quy ước dữ liệu

- **Versioning**: đặt trong URL (`/api/v1/...`, dễ thấy nhất), header, hoặc query. Chỉ tăng version khi có **breaking change** (đổi tên/xoá trường, đổi ý nghĩa). Thêm trường mới không phải breaking change. Mục đích: cho client cũ thời gian chuyển đổi dần.
- **Phân trang**:
  - *Offset* (trang 1, 2, 3…): nhảy trang được; nhưng trang càng sâu càng chậm, và khi dữ liệu thêm/xoá liên tục thì bị trùng hoặc sót bản ghi.
  - *Cursor* ("lấy tiếp sau bản ghi X"): ổn định và nhanh; nhưng không nhảy thẳng tới trang 50 được.
- **ProblemDetails** (RFC 9457): định dạng chuẩn cho body lỗi, gồm `type`, `title`, `status`, `detail`, `instance`, cộng thêm trường mở rộng (mã lỗi nghiệp vụ, danh sách lỗi validation). Cần **cả hai**: status code cho hạ tầng (monitoring, proxy, retry, thư viện client) và mã lỗi nghiệp vụ trong body cho client xử lý chi tiết.
- **Vì sao không "luôn trả 200, mã lỗi để trong body"**: mất cache (CDN, trình duyệt có thể cache nhầm response lỗi), mất khả năng retry an toàn, mất hành vi trình duyệt/crawler, khó giám sát và rate limit, mọi thư viện client phải tự đọc body mới biết lỗi.
- **Quy ước dữ liệu**: tên trường camelCase; thời gian theo ISO 8601, lưu và trả về UTC; tiền tệ không dùng số thực dấu phẩy động (float), dùng số thập phân chính xác hoặc đơn vị nhỏ nhất, kèm mã tiền tệ.

---

## Phần A — Việc còn nợ

### BT1 — Sửa lại bảng BT3

Bảng gốc của bạn có 11 hành động: thêm sản phẩm, sửa sản phẩm, xoá sản phẩm, nhập kho, đổi giá, đặt hàng (mua), thêm vào giỏ, cập nhật địa chỉ, cập nhật thông tin đơn hàng, huỷ đơn, hoàn tiền.

Nhận xét trước đó cần sửa: động từ hoặc danh động từ trong URL (`stock-in`, `purchasing`, `cancel`, `refund`); trả 200 cho hành động tạo bản ghi; PATCH "thêm số lượng" vào giỏ là thay đổi tương đối; PUT cả đơn hàng (client có thể sửa trạng thái, tổng tiền); lạm dụng 400/401; gửi id trong body dù đã có trên path; số ít/số nhiều không nhất quán.

Nhận xét về bản nháp sửa (2026-11-16): ✅ hoàn tiền dùng 202, hoặc 201 với Location tới resource hoàn tiền. ❌ 201 kèm Location tới chi tiết **đơn hàng** (Location phải trỏ tới resource MỚI tạo). ⚠️ Xếp nhập kho và hoàn tiền vào bài toán lost update (thực ra là tạo mới → bài toán gửi lại); bỏ sót đặt hàng và hoàn tiền ở bài toán gửi lại.

**Tiêu chí hoàn thành** — mỗi dòng trong bảng có đủ các cột:
1. **Method + URL**: URL chỉ có danh từ, số nhiều nhất quán. Nếu dùng custom action thì ghi lý do chọn.
2. **Body**: chỉ các trường client được phép gửi. Không gửi id đã có trên path, không gửi giá, tổng tiền, trạng thái, tồn kho.
3. **Status thành công**: 200/201/202/204, kèm `Location` khi trả 201/202 (trỏ đúng resource mới).
4. **2–3 status lỗi chính**, phân biệt được 400/401/403/404/409/412/422.
5. **Idempotent?** Có/không. Nếu không, xử lý việc gửi lại thế nào.
6. **Bài toán nào?** Gửi lại / sửa đồng thời / cả hai / không. Dùng phép thử "tạo mới hay sửa cái đã có dựa trên bản đã đọc".

### BT2 — 5 câu kiểm tra Phần A 2/2 (bản soạn lại)

1. **Phân biệt từng cặp, mỗi cặp một ví dụ trong e-commerce:** 401 và 403; 400 và 422; 409 và 412.
2. **Hoàn tiền:** khách bấm "Hoàn tiền", việc gọi cổng thanh toán mất vài phút. Server trả status nào, kèm header gì? Client biết kết quả cuối cùng bằng cách nào? Nếu response bị mất và app tự gửi lại thì điều gì ngăn việc hoàn tiền 2 lần?
3. **Huỷ đơn:** bạn chọn cách nào trong 4 cách ở A6 cho project của mình? Vì sao? Trong tình huống nào cách 1 (PATCH trạng thái) gây nguy hiểm?
4. **Đổi giá:** Admin A và B cùng mở trang sửa giá sản phẩm 5. Mô tả luồng ETag + If-Match. B gửi sau nhận gì và phải làm gì tiếp? Nếu client của B không gửi If-Match thì server nên trả gì?
5. **Hết hàng khi đặt hàng:** trả status nào? Body lỗi theo ProblemDetails gồm những trường gì? Vì sao cần cả status code lẫn mã lỗi nghiệp vụ trong body?

### R1 — Bài đọc bắt buộc: Web API design best practices

- **Link:** https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design
- **Phạm vi:** từ đầu trang đến **hết mục *Implement asynchronous methods***. Bỏ qua từ *Implement data pagination and filtering* trở đi.
- **Thời lượng:** khoảng 2.500 từ, 60–75 phút.
- **Câu hỏi định hướng:**
  1. Bài khuyên đặt tên URI theo danh từ hay động từ, số ít hay số nhiều? Vì sao?
  2. Bài phân biệt POST, PUT và PATCH thế nào? Method nào idempotent?
  3. Khi nào trả 200, 201, 202 hoặc 204? Header `Location` dùng lúc nào?
  4. Bài nói gì về việc tránh để API lộ cấu trúc bảng trong database?

| Thuật ngữ | Nghĩa |
|---|---|
| resource | tài nguyên, đối tượng mà API cho truy cập |
| idempotent | gửi lại nhiều lần thì trạng thái server không đổi thêm sau lần đầu |
| stateless | server không nhớ request trước |
| HATEOAS | response kèm link chỉ dẫn các bước tiếp theo |
| payload | phần dữ liệu trong body |
| asynchronous operation | thao tác xử lý nền, trả kết quả sau |

---

# PHẦN B — Tổng quan kiến trúc phần mềm (ôn tập)

## B1. Kiến trúc là gì, và cái giá

- Kiến trúc là **các quyết định khó thay đổi về sau**: chia hệ thống thành những phần nào, phần nào được phép phụ thuộc vào phần nào.
- **Lợi:** dễ thay đổi, dễ test, nhiều người/nhiều team làm song song ít giẫm chân nhau.
- **Cái giá:** thêm project, thêm tầng, thêm interface, luồng code đi gián tiếp nên khó đọc hơn. Kiến trúc tốt cho hệ thống lớn có thể là gánh nặng cho ứng dụng nhỏ.

## B2. Coupling và cohesion

- **Coupling** (độ kết dính giữa các phần): phần A phải biết bao nhiêu về phần B. Coupling cao: sửa B kéo theo sửa A.
- **Cohesion** (độ gắn kết bên trong một phần): những thứ trong cùng một phần có cùng phục vụ một mục đích không.
- Mục tiêu: **high cohesion, low coupling**. Ví dụ: mọi quy tắc về đơn hàng nằm cùng một chỗ (cohesion cao); module Ordering không cần biết Catalog lưu dữ liệu bằng bảng nào (coupling thấp).

## B3. Hai trục độc lập ⭐

| Trục | Câu hỏi | Các lựa chọn |
|---|---|---|
| **Tổ chức code** | Bên trong ứng dụng, code chia theo cách nào? | All-in-one · Layered · Clean/Onion/Hexagonal · Vertical Slice |
| **Triển khai** (deployment) | Chạy thành mấy process, deploy mấy lần? | Monolith · Modular Monolith · Microservices |

Hai trục **độc lập**: có thể làm monolith với Clean Architecture, hoặc microservices mà mỗi service là all-in-one. Microservices **không** phải "bản nâng cấp" của Clean Architecture.

- **Clean / Onion / Hexagonal**: ba tên gọi, cùng một ý tưởng cốt lõi: **nghiệp vụ ở trung tâm, hạ tầng ở vòng ngoài, phụ thuộc chỉ hướng vào trong**. Hexagonal gọi interface là "port", lớp cài đặt là "adapter".
- **Vertical Slice**: chia theo **tính năng** (đặt hàng, huỷ đơn…), mỗi lát cắt chứa đủ từ endpoint tới truy cập dữ liệu, thay vì chia theo tầng kỹ thuật.

## B4. Layered và Clean — Dependency Inversion là bản lề

```
Layered truyền thống               Clean Architecture
(mũi tên = "phụ thuộc vào")         (mũi tên luôn hướng VÀO TRONG)

  Presentation                       ┌───────────────────────────────┐
       │                             │ Vòng ngoài: Web/API,          │
       ▼                             │ Database, Email, File...      │
  Business Logic                     │  ┌─────────────────────────┐  │
       │                             │  │ Application (use case)  │  │
       ▼                             │  │  ┌───────────────────┐  │  │
  Data Access                        │  │  │ Domain (nghiệp vụ │  │  │
       │                             │  │  │ cốt lõi)          │  │  │
       ▼                             │  │  └───────────────────┘  │  │
  Database                           │  └─────────────────────────┘  │
                                     └───────────────────────────────┘
```

- Ở Layered, **Business phụ thuộc Data Access** → logic nghiệp vụ dính chặt vào cách lưu dữ liệu: khó test (muốn test logic huỷ đơn phải có database), khó thay hạ tầng.
- **Dependency Inversion** (chữ D trong SOLID): tầng nghiệp vụ **tự định nghĩa interface** mình cần ("tôi cần một chỗ lưu đơn hàng"), vòng ngoài **cài đặt** interface đó. Mũi tên phụ thuộc ở mã nguồn bị **đảo ngược**: hạ tầng phụ thuộc vào nghiệp vụ, chứ không phải ngược lại. Luồng chạy lúc runtime vẫn đi từ nghiệp vụ xuống database, chỉ có chiều phụ thuộc trong code là đổi.
- So sánh với Angular: service khai báo "tôi cần cái gì" qua constructor, DI container đưa vào cài đặt cụ thể. Khác biệt: ở đây quan trọng là **interface đặt ở project nào**.

## B5. Cây thư mục solution theo Clean Architecture (dự kiến cho project)

```
ECommerce/
├── ECommerce.sln
├── src/
│   ├── ECommerce.Domain/          Entity, value object, quy tắc nghiệp vụ thuần.
│   │                              Không phụ thuộc project nào, không dùng EF Core.
│   ├── ECommerce.Application/     Use case (điều phối một nghiệp vụ),
│   │                              interface cho những thứ cần từ bên ngoài.
│   ├── ECommerce.Infrastructure/  EF Core, PostgreSQL, gửi email, gọi cổng thanh toán.
│   └── ECommerce.Api/             Endpoint HTTP, middleware, cấu hình khởi động.
└── tests/
    ├── ECommerce.Domain.Tests/
    └── ECommerce.Application.Tests/
```

## B6. Khi nào KHÔNG nên dùng Clean Architecture

- Ứng dụng CRUD đơn giản, ít quy tắc nghiệp vụ: các tầng chỉ chuyền dữ liệu qua tay nhau, thêm chi phí mà không có lợi.
- Prototype/MVP cần ra nhanh để thử thị trường.
- Team nhỏ, chưa hiểu Dependency Inversion: dễ làm thành "Layered đội lốt Clean".
- Dấu hiệu over-engineering: interface chỉ có đúng một lớp cài đặt và không bao giờ cần thay/test; mỗi tính năng nhỏ phải sửa 6–7 file.

## B7. Conway's Law và "monolith first"

- **Conway's Law**: cấu trúc hệ thống sẽ phản chiếu cấu trúc giao tiếp của tổ chức làm ra nó. Microservices hợp với nhiều team độc lập; một team nhỏ làm microservices thì gánh toàn bộ chi phí phân tán (mạng, triển khai, dữ liệu phân tán, giám sát) mà không được lợi về tổ chức.
- **Monolith first** (Martin Fowler): bắt đầu bằng monolith có ranh giới module rõ ràng (modular monolith); chỉ tách service khi có lý do cụ thể (quy mô team, nhu cầu scale riêng, tần suất deploy khác nhau). Ranh giới sai trong monolith thì sửa dễ, ranh giới sai giữa microservices thì rất đắt.

## B8. Lộ trình kiến trúc trong khoá

| Giai đoạn | Kiến trúc của project |
|---|---|
| GĐ 3 | All-in-one (một project Web API, dữ liệu in-memory) |
| GĐ 4 | Thêm data access (PostgreSQL), bắt đầu thấy đau khi mọi thứ dính nhau |
| GĐ 5 | Refactor theo SOLID, viết test |
| GĐ 6 | Tái cấu trúc thành Clean Architecture; thử Vertical Slice; Ordering theo DDD |
| GĐ 8 | Modular Monolith; đánh giá khi nào tách microservices |

Cố ý đi theo thứ tự này để bạn **cảm nhận được vấn đề trước khi học giải pháp**.

---

## Phần B — Việc cần làm

### BT3 (Phần B) — Xếp chỗ 12 thành phần vào 4 project

Với 4 project ở B5 (Domain, Application, Infrastructure, Api), xếp mỗi thành phần sau vào đúng một project:

1. Lớp đơn hàng (Order), cùng quy tắc "chỉ được huỷ khi đơn chưa giao".
2. Kiểu tiền tệ (Money: số tiền + loại tiền), không cho cộng hai loại tiền khác nhau.
3. Use case "Đặt hàng": lấy giỏ hàng, kiểm tra tồn kho, tạo đơn, lưu đơn, gửi email xác nhận.
4. Interface kho lưu đơn hàng (IOrderRepository): "lấy đơn theo id", "lưu đơn".
5. Lớp cài đặt kho lưu đơn hàng bằng EF Core + PostgreSQL.
6. DbContext và cấu hình ánh xạ bảng (tên bảng, cột, khoá).
7. Interface gửi email (IEmailSender).
8. Lớp gửi email qua SMTP.
9. Endpoint nhận `POST /orders`.
10. DTO request của API đặt hàng (danh sách sản phẩm + số lượng + địa chỉ giao).
11. Middleware bắt exception và trả về ProblemDetails.
12. Nơi đăng ký DI cho toàn ứng dụng (ghép mỗi interface với lớp cài đặt của nó).

**Tiêu chí hoàn thành:**
- Mỗi thành phần: tên project + **một câu lý do** dựa trên quy tắc phụ thuộc (không chỉ "vì nó là hạ tầng").
- **Sơ đồ phụ thuộc** giữa 4 project (ASCII hoặc Mermaid), mũi tên nghĩa là "tham chiếu tới". Không được có vòng tròn.
- Trả lời thêm: (a) Domain tham chiếu tới project nào? (b) Infrastructure tham chiếu Application để làm gì? (c) Api có tham chiếu Infrastructure không? Nếu có thì có vi phạm Clean Architecture không?
- Chỉ ra **2 thành phần bạn phân vân nhất** và phương án còn lại bạn đã cân nhắc.

**Chấm lần 1 (2026-11-18):** chưa đạt, cần nộp lại câu 4, 6, 7, 11, 12, sơ đồ phụ thuộc và câu (a)(b)(c). Kiến thức bổ sung khi chấm:

- **Hai loại "vòng ngoài"** (theo Hexagonal):
  - *Driving adapter* (cửa vào): thứ **gọi vào** ứng dụng, như HTTP endpoint, middleware, CLI, consumer nhận message. Thuộc **Api**.
  - *Driven adapter* (cửa ra): thứ ứng dụng **gọi ra** ngoài, như database, email, cổng thanh toán. Thuộc **Infrastructure**.
- **Phép thử 3 câu hỏi để xếp chỗ một thành phần:**
  1. Nó có phụ thuộc vào một công nghệ hoặc package cụ thể (EF Core, SMTP, ASP.NET Core) không? Có thì nó thuộc vòng ngoài, chuyển sang câu 2. Không thì chuyển sang câu 3.
  2. Nó là cửa vào hay cửa ra? Cửa vào thì đặt ở Api, cửa ra thì đặt ở Infrastructure.
  3. Nó là quy tắc luôn đúng của một đối tượng nghiệp vụ (đúng kể cả khi không có phần mềm) thì đặt ở Domain. Nó là trình tự các bước của một tình huống sử dụng thì đặt ở Application.
- **Interface đặt ở phía dùng nó**, không đặt ở phía cài đặt nó.

**Chấm lần 2 (2026-12-03):** đúng câu 4, 6; sai câu 7, 11, 12 → nộp lần 3. Kiến thức bổ sung khi chấm:

- **Chạy phép thử trên chính thành phần, không chạy trên khái niệm nó đại diện.** Gửi email là việc đi ra ngoài, nhưng *interface* gửi email chỉ mô tả nhu cầu và không phụ thuộc công nghệ nào.
- **Phép thử ngược "đặt thử rồi xem mũi tên":** giả sử đặt thành phần X vào project P, rồi hỏi: (1) P phải tham chiếu thêm project/package nào thì X mới biên dịch được? (2) Những ai dùng X, và họ có tham chiếu được tới P không? Nếu xuất hiện mũi tên hướng ra ngoài hoặc vòng tròn thì chỗ đó sai.
- **Composition root** (gốc lắp ráp): nơi duy nhất trong ứng dụng được phép biết mọi project, để ghép interface với lớp cài đặt.

### Bảng tổng hợp: mục đích và cách nhận diện 4 project (2026-12-07)

| Project | Mục đích | Câu hỏi nó trả lời | Dấu hiệu nhận diện | Ví dụ |
|---|---|---|---|---|
| **Domain** | Giữ quy tắc nghiệp vụ cốt lõi | "Điều gì **luôn đúng**?" | Không biết HTTP, database, email; đúng cả khi không có phần mềm | `Order`, `Money`, "chỉ huỷ khi chưa giao" |
| **Application** | Điều phối từng tình huống sử dụng | "Muốn làm việc X thì **các bước** là gì, cần bên ngoài cung cấp gì?" | Trình tự các bước; interface mô tả nhu cầu, không nhắc công nghệ | Use case "Đặt hàng", `IOrderRepository`, `IEmailSender` |
| **Infrastructure** | Cài đặt việc **gọi ra** ngoài (cửa ra) | "Làm việc đó **bằng công nghệ gì**?" | Dùng EF Core, SMTP, SDK bên ngoài; cài đặt interface của vòng trong | Repository EF Core, DbContext, lớp gửi SMTP |
| **Api** | Nhận yêu cầu **gọi vào** (cửa vào) và lắp ráp ứng dụng | "Thế giới bên ngoài **gọi vào** thế nào?" | Biết HTTP, ASP.NET Core: route, status code, JSON | Endpoint, DTO request, middleware, đăng ký DI |

**Cách nhận diện, hỏi theo thứ tự:**

1. Nó có phụ thuộc công nghệ/package cụ thể không?
   - Có: nó là cửa vào (**Api**) hay cửa ra (**Infrastructure**)?
   - Không: sang câu 2.
2. Nó là quy tắc luôn đúng của đối tượng nghiệp vụ (**Domain**) hay trình tự/nhu cầu của một use case (**Application**)?
3. Kiểm tra lại bằng mũi tên: đặt thử vào project P thì P phải tham chiếu gì, ai dùng nó? Có mũi tên hướng ra ngoài hoặc vòng tròn thì sai.

Ngoại lệ: nơi đăng ký DI (composition root) đặt ở Api dù không phải "cửa vào".

**Bẫy hay gặp:**
- Xét chính **thành phần**, không xét khái niệm: lớp SMTP là Infrastructure, còn `IEmailSender` là Application.
- Interface đặt ở phía **dùng** nó. (`IOrderRepository` đặt ở Domain cũng là cách làm được chấp nhận.)
- "Vòng ngoài" gồm **hai** project, không đồng nghĩa với Infrastructure.

### Thảo luận: Repository để làm gì, khi nào là máy móc (2026-12-07)

- Lý do "để sau này đổi database" hiếm khi xảy ra. Lý do thực tế hơn: (1) test được use case mà không cần database thật; (2) gom truy vấn về một chỗ, đặt tên theo nghiệp vụ; (3) giữ Application không phụ thuộc EF Core.
- Repository chỉ lo **lấy và lưu**. Quy tắc nghiệp vụ ở Domain, trình tự bước ở Application.
- Luồng huỷ đơn: Controller → use case → repository lấy đơn → `Order` tự kiểm tra và đổi trạng thái → repository lưu.
- Khi nào KHÔNG cần: CRUD đơn giản. EF Core `DbContext`/`DbSet` đã đóng vai Unit of Work và Repository; bọc thêm một lớp chỉ chuyển tiếp lời gọi là thừa. Quay lại ở GĐ 4 và GĐ 6.

### 5 câu kiểm tra Phần B (bản soạn lại)

1. **Coupling và cohesion:** giải thích bằng lời của bạn, mỗi khái niệm kèm một ví dụ trong e-commerce. "High cohesion, low coupling" nghĩa là gì?
2. **Hai trục:** có người nói "Microservices là bước tiếp theo sau Clean Architecture". Đúng hay sai, vì sao? Một modular monolith mà bên trong mỗi module tổ chức theo Vertical Slice có hợp lệ không?
3. **Dependency Inversion:** trong Layered, Business phụ thuộc Data Access. Khi muốn viết unit test cho quy tắc "chỉ huỷ được đơn chưa giao", bạn gặp khó khăn gì? Clean Architecture đảo mũi tên thế nào: interface đặt ở đâu, ai cài đặt nó?
4. **Khi nào không dùng:** nêu 2 tình huống không nên dùng Clean Architecture, và cái giá phải trả nếu vẫn cố dùng.
5. **Phản biện:** một startup 3 developer muốn làm e-commerce theo microservices ngay từ đầu. Dùng Conway's Law và "monolith first" để phản biện. Bạn đề xuất họ làm gì, và làm sao giữ khả năng tách service về sau?

### R2 — Bài đọc bắt buộc: Common web application architectures

- **Link:** https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures
- **Phạm vi:** từ đầu đến **hết mục *Clean architecture***, dừng trước *Organizing code in Clean Architecture*. Bỏ qua phần Docker (ngoài phạm vi khoá).
- **Thời lượng:** khoảng 1.800 từ, 45–60 phút. Bài viết năm 2021 nên ví dụ là MVC/Azure, nhưng khái niệm vẫn đúng.
- **Câu hỏi định hướng:**
  1. Monolithic application là gì? Bài nêu ưu và nhược điểm nào?
  2. Trong Layered architecture, các lớp phụ thuộc nhau theo chiều nào? Clean architecture đảo chiều đó ra sao?
  3. Vì sao bài nói Infrastructure và UI là "chi tiết", còn Application Core mới là trung tâm?
  4. Khi nào một ứng dụng đơn giản không cần Clean architecture?

| Thuật ngữ | Nghĩa |
|---|---|
| monolithic | gói mọi thứ trong một đơn vị triển khai |
| separation of concerns | tách để mỗi phần lo một việc |
| dependency inversion | tầng cao không phụ thuộc tầng thấp, cả hai cùng phụ thuộc vào abstraction |
| persistence ignorance | logic nghiệp vụ không biết dữ liệu được lưu ở đâu, bằng gì |
| business logic / domain | nghiệp vụ cốt lõi |
| infrastructure | hạ tầng: database, email, file, dịch vụ bên ngoài |

---

## Mẫu nộp tóm tắt bài đọc (CLAUDE.md mục 5.3)

1. Ý chính: 3–7 gạch đầu dòng, viết bằng lời của mình.
2. Thuật ngữ mới gặp, kèm giải thích theo cách hiểu của mình.
3. Trả lời các câu hỏi định hướng.
4. Những chỗ chưa hiểu hoặc câu hỏi phát sinh.
5. Liên hệ với project thương mại điện tử.

---

# PHẦN C — Phân tích nghiệp vụ thương mại điện tử (bắt đầu 2026-12-08)

Thứ tự: C1 actor và use case → C2 chia module → C3 luồng đặt hàng, thanh toán, tồn kho.

## C1. Actor và use case

Phân tích trước khi code để biết hệ thống phải làm gì, cho ai. Làm sai ở bước này thì code đẹp vẫn sai.

- **Actor**: ai hoặc cái gì tương tác với hệ thống từ bên ngoài. Là **vai trò**, không phải người cụ thể. Gồm cả hệ thống ngoài (cổng thanh toán).
- **Use case**: một việc actor muốn làm để đạt mục tiêu, đặt tên "động từ + danh từ" (Đặt hàng, Huỷ đơn). Không phải thao tác giao diện (bấm nút, nhập ô).

**Bài tập C1:** lập bảng actor → use case cho project. Tiêu chí: ít nhất 3 actor (có 1 không phải con người); mỗi actor 3–6 use case; đánh dấu 5 use case bắt buộc cho phiên bản đầu tiên.

**Bài làm (2026-12-08), đạt** (⭐ = bắt buộc ở bản đầu):

| Actor | Use case |
|---|---|
| Chủ cửa hàng | Cập nhật thông tin cửa hàng ⭐, Thêm sản phẩm ⭐, Xác nhận đơn ⭐, Xác nhận vận chuyển |
| Khách hàng | Thêm vào giỏ, Mua hàng ⭐, Cập nhật thông tin vận chuyển ⭐ |
| Hệ thống notification | Gửi thông báo khi đơn được xác nhận |

Bổ sung khi chữa:
- Thiếu **Xem/tìm sản phẩm** (không có thì khách không mua được). "Cập nhật thông tin cửa hàng" có thể để sau.
- Thanh toán online sinh thêm actor **cổng thanh toán**; bản đầu có thể chỉ làm COD.
- Tồn kho: chủ shop nhập hàng, hệ thống tự trừ khi có đơn.
- Khách được huỷ khi đơn **chưa giao** cho vận chuyển.

## C2. Chia module

**Module**: nhóm use case và dữ liệu cùng lo một mảng nghiệp vụ (high cohesion, low coupling ở mức lớn hơn class). Mỗi module giữ dữ liệu của mình; module khác cần thì hỏi, không đọc thẳng.

Ba câu hỏi để chia:
1. Những việc nào thay đổi cùng nhau? Gom lại.
2. Dữ liệu này ai là chủ (được quyền sửa)? Mỗi dữ liệu chỉ một chủ.
3. Cùng một từ có nghĩa khác nhau không? Thường là dấu hiệu ranh giới ("sản phẩm" với trưng bày: tên, ảnh, mô tả; với kho: số lượng, vị trí).

**Bài tập C2 (chưa nộp):** chia các use case sau thành module: Xem/tìm sản phẩm, thêm sản phẩm, nhập kho, thêm vào giỏ, đặt hàng, xác nhận đơn, huỷ đơn, xác nhận vận chuyển, thanh toán, cập nhật địa chỉ, gửi thông báo. Mỗi module ghi: **tên**, **use case** bên trong, **dữ liệu nó làm chủ**.

**Câu hỏi thêm:** giá sản phẩm thuộc module Catalog. Đơn hàng đặt hôm qua với giá 100k, hôm nay shop đổi thành 120k. Đơn cũ hiển thị giá nào, và vậy module Ordering phải lưu gì?


**Chốt C2 (2026-12-11, AI đưa đáp án, người học chưa tự làm):**

| Module | Use case | Dữ liệu làm chủ |
|---|---|---|
| Catalog | Xem/tìm sản phẩm, thêm sản phẩm | Sản phẩm (tên, mô tả, giá), danh mục |
| Inventory | Nhập kho | Số lượng tồn |
| Cart | Thêm vào giỏ | Giỏ hàng |
| Ordering | Đặt hàng, xác nhận đơn, huỷ đơn, xác nhận vận chuyển | Đơn hàng, dòng đơn, trạng thái |
| Payment | Thanh toán | Giao dịch thanh toán |
| Customer | Cập nhật địa chỉ | Hồ sơ, địa chỉ |
| Notification | Gửi thông báo | Lịch sử gửi |

Đơn cũ vẫn hiển thị 100k: Ordering **chép lại** giá (và tên sản phẩm, địa chỉ giao) tại thời điểm đặt.

## C3. Luồng chính: đặt hàng (bản đầu: COD)

```
Khách bấm "Đặt hàng"
 1. Ordering lấy giỏ hàng              (Cart)
 2. Lấy giá hiện tại, không tin giá client gửi   (Catalog)
 3. Giữ hàng; hết hàng thì từ chối     (Inventory)
 4. Tạo đơn "Chờ xác nhận"             (Ordering)
 5. Xoá giỏ, gửi thông báo             (Cart, Notification)
```

**Trừ kho lúc nào?**

| Thời điểm | Được | Mất |
|---|---|---|
| Lúc thêm vào giỏ | Khách chắc chắn có hàng | Hàng bị giữ bởi người không mua |
| Lúc đặt hàng | Không nhận quá số hàng | Đơn ảo (COD) giữ hàng |
| Lúc shop xác nhận | Đơn ảo không giữ hàng | Có thể nhận nhiều đơn hơn số hàng |

Chọn cho project: **trừ lúc đặt**, huỷ đơn thì trả lại kho.

**Bài tập C3:**
1. Liệt kê các **trạng thái** của đơn hàng và các mũi tên chuyển trạng thái (từ đâu sang đâu, ai kích hoạt). Chỉ ra trạng thái nào còn được huỷ.
2. Đơn đã lưu nhưng gửi thông báo bị lỗi: có huỷ đơn không? Vì sao?
3. Mạng chậm, khách bấm "Đặt hàng" 2 lần: chuyện gì xảy ra, chặn thế nào?

**Bài làm và chữa C3 (2026-12-11):**

1. Trạng thái: Chờ xác nhận (khách tạo đơn) → Đã xác nhận (shop) → Đang chuẩn bị (shop) → Đang giao (shipper) → Đã giao (shipper) → Đã nhận (khách). Khách được huỷ trước "Đã giao". Hoàn hàng (15 ngày, tuỳ mặt hàng): **để ngoài bản đầu**.
   - Còn thiếu: trạng thái kết thúc "Đã huỷ"; nhánh "Giao thất bại" (khách từ chối nhận, không liên lạc được); khách không bấm "Đã nhận" thì hệ thống tự chuyển sau N ngày; shop cũng cần quyền huỷ.
   - Cần quyết định: huỷ khi "Đang giao" thì hàng đang ở ngoài đường, chỉ trả kho khi hàng **về tới kho**. Đề xuất cho bản đầu: chỉ huỷ trước "Đang giao".
2. Không huỷ đơn ✅. Đơn là việc chính, thông báo là việc phụ: lỗi gửi thì gửi lại sau, vẫn báo khách đặt thành công (báo thất bại thì khách đặt lại → đơn trùng). Cách đảm bảo gửi lại: GĐ 7, GĐ 8 (outbox).
3. Idempotency key ✅. Client sinh một key cho một **ý định** đặt hàng; **server phải lưu** key và kết quả, request thứ hai nhận lại đúng kết quả cũ.

**Chốt quy tắc huỷ (2026-12-11):** bản đầu **chỉ cho huỷ trước "Đang giao"**. Đang giao mà khách không muốn nữa thì từ chối nhận → "Giao thất bại"; cộng lại kho khi hàng **về tới kho**. Lý do: tránh phải điều shipper quay về và tránh cộng kho cho hàng còn ngoài đường.

**API cho vòng đời đơn hàng** (AI đưa đáp án):

| Hành động | Ai | API | Thành công |
|---|---|---|---|
| Đặt hàng | Khách | `POST /orders` + header `Idempotency-Key` | 201 + `Location` |
| Xác nhận đơn | Shop | `POST /orders/{id}/confirm` | 200 |
| Chuẩn bị hàng | Shop | `POST /orders/{id}/prepare` | 200 |
| Bắt đầu giao | Shipper | `POST /orders/{id}/ship` | 200 |
| Đã giao | Shipper | `POST /orders/{id}/deliver` | 200 |
| Giao thất bại | Shipper | `POST /orders/{id}/fail-delivery` | 200 |
| Đã nhận | Khách | `POST /orders/{id}/confirm-receipt` | 200 |
| Huỷ | Khách, Shop | `POST /orders/{id}/cancel` | 200 |

- Chọn custom action (cách 3 ở A6), không dùng `PATCH` trạng thái: mỗi bước có quy tắc, quyền và dữ liệu riêng; client không được tự đặt trạng thái. Đây là ngoại lệ có chủ đích với quy tắc "URL chỉ có danh từ".
- Lỗi: 401 chưa đăng nhập; 403 sai vai trò; 404 không có đơn (kể cả đơn của người khác); 409 trạng thái hiện tại không cho phép.
- Gọi lại một bước đã thực hiện (đơn đã ở đúng trạng thái đích): trả 200 kèm đơn hiện tại, để gửi lại an toàn.
