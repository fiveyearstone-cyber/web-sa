# Bài 4 — Giai đoạn 1: Nền tảng .NET (tổng quan giai đoạn)

> Bắt đầu 2026-12-16. Bài 1 đã chạm tổng quan (hệ sinh thái, biên dịch, runtime); giai đoạn này học sâu và thực hành.

## Bức tranh toàn giai đoạn

| Phần | Chủ đề | Câu hỏi trả lời |
|---|---|---|
| A. Bộ công cụ | SDK, Runtime, BCL; .NET Framework và .NET; LTS/STS; TFM; `dotnet` CLI | Cài gì, chạy gì, chọn phiên bản nào |
| B. Biên dịch và chạy | C# → IL → JIT → mã máy; AOT; CLR; Garbage Collector; assembly, namespace | Code chạy ra sao, bộ nhớ được quản lý thế nào |
| C. Tổ chức code | Solution, project, `.csproj`, project reference; MSBuild; NuGet; debug trong VS Code | Một solution nhiều project hoạt động thế nào |

Thực hành: dựng solution rỗng cho project e-commerce (4 project theo Clean Architecture, người học tự gõ lệnh), quan sát cấu trúc.

## Bước đầu tiên (đầu giai đoạn lớn, theo CLAUDE.md mục 6)

Kiểm tra SDK và runtime trên máy:
- `dotnet --list-sdks`: liệt kê các SDK (bộ công cụ build) đã cài.
- `dotnet --list-runtimes`: liệt kê các runtime (môi trường chạy) đã cài.

---

# PHẦN A — Bộ công cụ (giảng 2026-12-16)

Máy người học: SDK 3.1.426, 7.0.410, 8.0.204, 8.0.300, 8.0.303, 9.0.101, 10.0.103, 11.0.100. Runtime có ba họ (NETCore.App, AspNetCore.App, WindowsDesktop.App) với các bản 3.1, 7, 8 (4, 5, 7), 9, 10, 11; riêng NETCore.App có thêm 6.0.16.

## A1. SDK và Runtime

| | SDK | Runtime |
|---|---|---|
| Là gì | Bộ công cụ **làm ra** ứng dụng | Môi trường **chạy** ứng dụng |
| Gồm | Compiler (Roslyn), MSBuild, lệnh `dotnet`, mẫu dự án, NuGet | CLR (máy chạy), thư viện chuẩn (BCL) |
| Cần ở đâu | Máy lập trình viên, máy build | Máy chạy ứng dụng (server) |

Ví như xưởng may (SDK) và người mặc (runtime). Server production chỉ cần runtime. Giống Node: máy dev cài thêm npm, tsc; server chỉ cần Node.

## A2. Vì sao có ba họ runtime (trả nợ BT1 Bài 1)

Runtime chia thành các **shared framework** để mỗi ứng dụng chỉ cần phần nó dùng:

| Họ | Chứa | Dùng cho |
|---|---|---|
| **Microsoft.NETCore.App** | CLR, thư viện nền (collections, file, mạng, async...) | Mọi ứng dụng .NET |
| **Microsoft.AspNetCore.App** | Kestrel, middleware, routing, MVC... xây **trên** NETCore.App | Ứng dụng web |
| **Microsoft.WindowsDesktop.App** | WinForms, WPF | Ứng dụng desktop, **chỉ Windows** |

Server web không cần WinForms; Linux không có WinForms. Project web dùng kiểu SDK `Microsoft.NET.Sdk.Web` nên cần thêm AspNetCore.App; project console chỉ cần NETCore.App.

## A3. Đọc số phiên bản

- SDK `11.0.100`: .NET **11**, "feature band" **1xx**. `8.0.204`, `8.0.300`, `8.0.303` đều là .NET 8 nhưng khác band (2xx, 3xx) và bản vá.
- Runtime `8.0.4`, `8.0.5`, `8.0.7`: .NET 8, các bản vá.
- Các phiên bản cài **song song** (side-by-side), mỗi bản một thư mục (`sdk\<ver>`, `shared\<họ>\<ver>`), không đè nhau.

## A4. Hai khái niệm hay nhầm

1. **Phiên bản SDK khác phiên bản đích (TFM, target framework moniker).** TFM là tên phiên bản .NET mà ứng dụng nhắm tới, ví dụ `net11.0`, `net8.0`. SDK 11 vẫn build được ứng dụng nhắm `net8.0`. Ứng dụng chạy bằng runtime khớp TFM của nó (lấy bản vá mới nhất đã cài).
2. **Chạy `dotnet` ở đâu thì dùng SDK nào?** Mặc định SDK **mới nhất** đã cài (ở đây 11.0.100), trừ khi thư mục có file `global.json` ghim phiên bản. `dotnet --version` cho biết SDK đang dùng.

Với .NET Framework (4.x cũ): là thành phần của Windows, không xuất hiện trong danh sách này.

## A5. Vòng đời hỗ trợ

- LTS hỗ trợ 3 năm; STS 2 năm (từ 2025).
- Theo lịch, 3.1, 6, 7 đã hết hạn từ lâu; 8 và 9 hết hạn khoảng tháng 11/2026. .NET 10 (LTS) và 11 (STS) còn hỗ trợ. Nên kiểm tra trang chính sách hỗ trợ của Microsoft để chắc chắn ngày.
- Bản hết hỗ trợ không còn vá lỗi bảo mật. Máy học tập thì không sao, **production thì không được dùng**.
- Không cần gỡ các bản cũ.

## Câu kiểm tra Phần A
1. Server chạy Web API ở production cần cài SDK hay runtime, và họ runtime nào?
2. Vì sao máy có SDK 11 vẫn build được ứng dụng nhắm `net8.0`?
3. `8.0.204` và `8.0.300` khác nhau ở đâu? Còn `8.0.5` và `8.0.7`?

**Đáp án 3 câu kiểm tra Phần A** (người học bỏ qua, AI đưa đáp án 2026-12-17):
1. Production chỉ cần **runtime**, họ **Microsoft.AspNetCore.App** (kéo theo NETCore.App). Không cần SDK.
2. Phiên bản SDK (công cụ build) khác TFM (phiên bản đích). SDK mới build được cho đích cũ; app chạy bằng runtime 8.
3. `8.0.204` và `8.0.300` là **feature band** khác nhau của SDK .NET 8 (2xx và 3xx); `8.0.5` và `8.0.7` là **bản vá** của runtime .NET 8.

---

# MINI PROJECT 1 — Dựng solution e-commerce (bắt đầu 2026-12-17)

Người học yêu cầu vào thực hành ngay; Phần B (biên dịch, CLR, GC) và Phần C (project, MSBuild, NuGet) sẽ giảng **trong lúc làm** (just-in-time).

Cấu trúc đích:

```
asp-dot-net-study/
├── docs/
├── src/
│   ├── Shop.Domain/
│   ├── Shop.Application/
│   ├── Shop.Infrastructure/
│   └── Shop.Api/
└── Shop.slnx
```

**Tiêu chí hoàn thành:**
1. Solution `Shop` chứa đủ 4 project trong `src/`.
2. `dotnet build` thành công, 0 lỗi.
3. Các tham chiếu giữa project đúng sơ đồ phụ thuộc Bài 2.
4. Thử thêm một tham chiếu **sai** (Domain → Application), quan sát lỗi của compiler, rồi gỡ ra.
5. Giải thích được từng dòng của một file `.csproj`.

**Bước 1 (người học tự chạy):** `dotnet new sln -n Shop`; `dotnet new classlib` cho Domain, Application, Infrastructure; `dotnet new web` cho Api (mẫu rỗng nhất); `dotnet sln add` từng project; `dotnet build`.

## Giải thích lại: TFM và SDK (người học hỏi 2026-12-17)

- **TFM** = Target Framework Moniker: "tên gọi chuẩn của nền tảng đích". *Target* là đích, *framework* là nền tảng .NET, *moniker* là tên gọi ngắn. Ví dụ: `net11.0`, `net8.0`, `netstandard2.0` (thư viện dùng chung), `net48` (.NET Framework 4.8), `net8.0-windows`.
- Ba con số cần tách bạch:

| Khái niệm | Là gì | Ví dụ trên máy người học |
|---|---|---|
| **SDK** | Công cụ để build | 11.0.100 |
| **TFM** | Ứng dụng khai báo nó chạy trên nền .NET nào | `net8.0` |
| **Runtime** | Thứ thực sự chạy ứng dụng | 8.0.7 (bản vá mới nhất của .NET 8 đã cài) |

- SDK mới build được ứng dụng nhắm tới TFM cũ hơn: đúng. **Chiều ngược lại không**: SDK 8 không build được `net11.0`. Với TFM đã hết hỗ trợ, SDK vẫn build nhưng có cảnh báo.
- Tương tự TypeScript: bản `tsc` mới nhất vẫn biên dịch ra JavaScript đích ES2015 theo `target` trong tsconfig.
- Hệ quả: với đích `net8.0`, chỉ dùng được API có trong .NET 8; phiên bản C# mặc định cũng theo TFM (net8.0 → C# 12, net11.0 → C# 15).
- Ứng dụng `net8.0` cần runtime **8.x**. Máy chỉ có runtime 11 thì mặc định **không chạy** (không tự nhảy sang bản chính mới hơn).

## Hỏi thêm: ghim SDK cho project, so với nvm (2026-12-17)

- Máy dev cần SDK mới nhất để build, **và** runtime của TFM muốn chạy thử (SDK 11 chỉ kèm runtime 11; chạy ứng dụng `net8.0` cần runtime 8).
- Chữ "SDK" có hai nghĩa: (1) **.NET SDK**, bộ công cụ cài trên máy; (2) **SDK của project** (`Microsoft.NET.Sdk`, `Microsoft.NET.Sdk.Web`) ghi trong `.csproj`, quyết định project dùng bộ quy tắc build và shared framework nào. `.csproj` **không** chọn được phiên bản .NET SDK.
- Ghim phiên bản .NET SDK: file **`global.json`** đặt ở thư mục gốc solution, chứa số phiên bản SDK và quy tắc `rollForward` (cho phép lên bản mới hơn tới mức nào). CLI `dotnet` tự tìm file này từ thư mục hiện tại đi ngược lên. Không có thì dùng SDK mới nhất. Ghim mà bản đó chưa cài thì báo lỗi. Có lệnh `dotnet new globaljson` để tạo.
- So với Node: .NET cài nhiều SDK và runtime song song sẵn, chọn tự động theo `global.json` (SDK) và TFM (runtime), nên **không cần công cụ như nvm**. `global.json` giống `.nvmrc` nhưng tích hợp sẵn trong CLI.

---

# PHẦN B — Biên dịch và chạy (giảng 2026-12-17)

## B1. Từ C# tới mã máy

CPU chỉ hiểu mã máy, mà mã máy khác nhau theo CPU và hệ điều hành. Có hai cách dịch cực đoan: dịch thẳng ra mã máy lúc build (C/C++: nhanh nhưng mỗi môi trường một bản build), hoặc để thông dịch viên đọc chữ lúc chạy (PHP, JS thời đầu: chạy mọi nơi nhưng chậm, lỗi chỉ lộ khi chạy tới dòng đó). .NET dịch **hai bước**, như nhà xuất bản dịch sách một lần sang "tiếng chung", rồi phiên dịch viên tại chỗ dịch sang tiếng địa phương, chỉ đoạn nào được mở đến.

- Bước 1, lúc build: compiler Roslyn dịch C# sang **IL** (ngôn ngữ trung gian, không phụ thuộc CPU hay hệ điều hành), đóng gói trong `.dll`.
- Bước 2, lúc chạy: **JIT** dịch IL sang mã máy của máy đó, **lần đầu một method được gọi**, rồi giữ lại.
- Được: một bản build chạy được mọi nơi có runtime; lỗi kiểu dữ liệu bắt ngay lúc build; mỗi đoạn chỉ dịch một lần.
- Giá phải trả: lần đầu chậm.

**JIT chạy khi nào, ở đâu (hỏi thêm 2026-12-17):** JIT là một thành phần **nằm trong runtime** (CLR). Nó dịch **từng method**, vào đúng lúc method đó được gọi lần đầu (không dịch cả assembly một lần, và không gắn với request HTTP). Kết quả (mã máy) giữ trong bộ nhớ cho tới khi process tắt; khởi động lại thì dịch lại. Thư viện của chính .NET được dịch sẵn (ReadyToRun) nên chủ yếu code của bạn mới qua JIT.

**GC và JIT là hai việc khác nhau (hỏi thêm 2026-12-17):** GC dọn **đối tượng** (dữ liệu) trên heap; JIT dịch **method** (mã). Đối tượng bị dọn không làm mất mã máy của method; tạo một `Order` mới thì dùng lại mã đã dịch. Ví như công thức nấu ăn (method) và món đã nấu (đối tượng).

**Đáp án câu hỏi "request đầu tiên chậm":** lần đầu method được gọi, JIT còn phải dịch IL sang mã máy; các request sau dùng mã đã dịch. JIT còn dịch kiểu **tiered**: lần đầu dịch nhanh, chưa tối ưu; method nào nóng thì dịch lại tối ưu hơn, nên ứng dụng "nóng dần". Ngoài JIT, lần đầu còn nạp assembly và khởi tạo các thành phần (DI, kết nối database). Cách giảm: gửi một request khởi động (warm-up), ReadyToRun (dịch sẵn một phần), hoặc Native AOT (dịch hẳn ra mã máy lúc publish: khởi động tức thì, ít RAM, nhưng hạn chế reflection và nhiều thư viện như EF Core chưa hợp; project này không dùng). Package NuGet cũng là IL, JIT chạy trên server (sửa chỗ hiểu sai ở Bài 1).

## B2–B3. Bộ nhớ và Garbage Collector

*(Phần stack/heap gộp vào đây vì không giải thích GC được nếu thiếu nó.)*

**Vấn đề.** Mỗi request tạo ra vô số đối tượng (đơn hàng, dòng đơn, chuỗi JSON) cần chỗ trong RAM. Dùng xong thì ai dọn?

**Hai nơi chứa.** **Stack** như bàn làm việc: mỗi lần gọi hàm có một "khung" cho biến cục bộ, hàm xong khung biến mất; nhanh, nhỏ. **Heap** như kho: chứa đối tượng cỡ tuỳ ý và sống lâu hơn hàm tạo ra nó (ví dụ `Order` được trả về cho nơi khác dùng). Biến kiểu tham chiếu nằm trên stack nhưng **trỏ tới** đối tượng trên heap. (Mô hình đơn giản hoá; GĐ 2 học đầy đủ value type.)

**Cách thủ công (C/C++).** Tự trả từng món sau khi dùng. Quên thì rò rỉ; trả sớm mà vẫn dùng thì lỗi rất nguy hiểm.

**GC: thủ kho tự động.** Nguyên tắc: *đồ nào không còn ai với tới được thì bỏ*. Từ các "gốc" (biến cục bộ đang dùng, biến static), GC lần theo tham chiếu; cái nào lần tới được là còn dùng, phần còn lại là rác. Ví dụ: hàm xử lý đơn kết thúc, biến trỏ tới `Order` mất, `Order` và các dòng đơn không còn ai trỏ tới, thành rác.

**Giá phải trả: dừng.** GC phải tạm dừng chương trình khi dọn. Để giảm, GC chia kho theo **thế hệ**, dựa trên nhận xét đa số đồ chết trẻ:

- Gen 0 (mới tạo): dọn thường xuyên, rẻ.
- Gen 1: đệm, cho đồ sống sót một lần dọn.
- Gen 2 (sống lâu): dọn hiếm, đắt.

**Đồ cồng kềnh.** Đối tượng từ khoảng 85.000 byte trở lên vào khu riêng **LOH**, thu cùng gen 2 nên đắt. Vì vậy không nạp cả triệu sản phẩm vào một danh sách; dùng phân trang (Bài 2).

**Hai điều GC không làm:**
1. Không dọn tài nguyên ngoài (kết nối database, file): dùng `IDisposable`/`using` (GĐ 2).
2. Không dọn thứ vẫn còn **với tới được**. Rò rỉ trong .NET là như vậy: biến static giữ một danh sách ngày càng dài, cache không giới hạn, Singleton giữ dữ liệu mãi.

**Ví dụ giải sẵn.** API lưu mọi đơn đã xem vào một danh sách `static` để "cache". Sau một tuần RAM tăng từ 300 MB lên 3 GB. Phân tích: gốc `static` → danh sách → mọi `Order` đều với tới được → không bao giờ thành rác → dồn lên gen 2 → GC gen 2 chạy lâu hơn → thỉnh thoảng cả hệ thống giật. Cách sửa: giới hạn kích thước hoặc thời hạn cache, hoặc bỏ cache.

**Câu kiểm tra:** endpoint xuất báo cáo nạp 2 triệu dòng đơn vào một danh sách rồi mới trả về. Hiện tượng gì có thể xảy ra, liên quan LOH và thế hệ thế nào, và sửa theo hướng nào?

**Đáp án:** danh sách chứa 2 triệu tham chiếu là một mảng hàng chục MB, nằm ở **LOH**; danh sách lớn dần bằng cách cấp mảng mới gấp đôi rồi chép sang, nên LOH liên tục có mảng lớn bị bỏ lại. Các `Order` vẫn được danh sách giữ nên sống sót qua mỗi lần GC, bị đẩy lên **gen 2**, RAM có thể lên hàng trăm MB. GC gen 2 chạy lâu nên cả hệ thống giật; vài request như vậy cùng lúc có thể hết bộ nhớ. Sửa: xử lý và ghi ra từng lô (streaming) thay vì nạp hết; hoặc cho việc xuất báo cáo chạy nền, ghi ra file (GĐ 7).

Đọc thêm (không bắt buộc): [Fundamentals of garbage collection](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals) (Microsoft Learn): cách GC hoạt động, các thế hệ, LOH.

## B4. Assembly và namespace

Hai vấn đề khác nhau, hai công cụ khác nhau.

**Vấn đề 1: đóng gói.** Code nằm ở nhiều project, làm sao project này dùng được code của project kia? Mỗi project khi build thành một **assembly**: một file `.dll` như một **thùng hàng**, chứa IL kèm một "nhãn dán" (tên, phiên bản, danh sách thùng khác mà nó cần). Project reference và package NuGet chính là "thùng này cần thùng kia". Runtime nạp thùng khi cần. Gần với một package npm.

**Vấn đề 2: đặt tên.** Hai người cùng đặt tên class `Order` thì sao? **Namespace** là họ tên đầy đủ: như hai người cùng tên "An" nhưng khác phòng ban. `Shop.Domain.Orders.Order` khác `ThuVienKhac.Order`. Namespace chỉ là cách đặt tên, không phải file vật lý; quy ước là đặt theo cấu trúc project và thư mục.

**Hai thứ không phụ thuộc nhau:** một assembly chứa nhiều namespace. Muốn dùng được một kiểu từ project khác cần ba điều: (1) có project reference, (2) kiểu đó `public` (`internal` nghĩa là chỉ trong cùng assembly, như `OrderLine` ở mẫu DDD), (3) gọi bằng tên đầy đủ hoặc khai báo `using`.

**Câu kiểm tra:** để `Shop.Api` dùng được class `Order` trong `Shop.Domain` cần đáp ứng những điều kiện nào?

**Hỏi thêm (2026-12-17):** (1) Namespace không cần duy nhất; thứ phải duy nhất là **tên kiểu trong cùng một namespace**. Hai assembly cùng khai báo một namespace thì namespace đó là hợp của cả hai (ví dụ `System.*` trải trên nhiều assembly). Chỉ lỗi khi **cùng tên đầy đủ** (cùng namespace và cùng tên class) có ở cả hai assembly. (2) `using` không bắt buộc, chỉ là cách viết tắt để khỏi gõ tên đầy đủ; luôn có thể gõ tên đầy đủ. Hai namespace đã `using` mà cùng có kiểu `Order` thì gọi `Order` bị mơ hồ: gõ tên đầy đủ hoặc đặt bí danh (`using alias`). `ImplicitUsings` trong `.csproj` tự thêm sẵn một số `using` phổ biến.

## B5. Khi nào cần nghĩ tới những thứ này

| Hiện tượng | Nghĩ tới |
|---|---|
| Request đầu tiên sau khi khởi động chậm | JIT, tiered compilation |
| RAM tăng mãi không giảm | Rò rỉ do còn tham chiếu |
| Thỉnh thoảng giật cả hệ thống | GC pause gen 2, đối tượng lớn |
| Cần khởi động tức thì, tiết kiệm RAM | Native AOT |

## Câu kiểm tra Phần B
1. IL là gì, và vì sao cùng một bản build chạy được trên cả Windows và Linux?
2. Request đầu tiên sau khi khởi động chậm hơn các request sau. Giải thích bằng JIT.
3. .NET có GC nhưng vẫn rò rỉ bộ nhớ được. Cho một ví dụ trong e-commerce.
4. Phân biệt assembly và namespace.

---

# PHẦN C — Tổ chức code (giảng 2026-12-17, từng ý)

Lộ trình 4 ý: (1) solution, project, `.csproj`, project reference; (2) MSBuild và quy trình build; (3) NuGet; (4) lệnh `dotnet` và debug.

## C1. Solution, project, `.csproj`

**Vấn đề.** Hệ thống có 4 phần. Muốn biên dịch thủ công phải gọi compiler với danh sách mọi file `.cs`, mọi `.dll` cần tham chiếu, và nhớ thứ tự build. Với hàng trăm file và nhiều project thì không ai làm nổi. Cần một **bản khai báo**: "project này là gì, nhắm tới đâu, cần gì" để công cụ tự lo phần còn lại.

**`.csproj`** là bản khai báo đó, định dạng XML. Nó gộp việc của `package.json` (tên, thư viện cần) và `tsconfig` (phiên bản đích) làm một. Nó khai báo: loại project (SDK), TFM, các tuỳ chọn, các tham chiếu. **Không liệt kê từng file `.cs`**: project kiểu SDK tự lấy mọi file `.cs` trong thư mục của nó.

**Project reference** là một dòng trong `.csproj` nói "project này cần project kia". Đây chính là các mũi tên phụ thuộc ở Bài 2. MSBuild nhìn các tham chiếu để tự suy ra thứ tự build (Domain trước Application).

**Solution** (`.slnx`) chỉ là **danh sách project** để mở, build cùng nhau. Nó không chứa code và **không** tạo quan hệ phụ thuộc. Thêm project vào solution khác với thêm project reference.

Ví như: solution là tủ hồ sơ của dự án, mỗi `.csproj` là bản vẽ một hạng mục, project reference là câu "hạng mục này cần hạng mục kia làm xong trước".

**Câu kiểm tra:** `Shop.Api` có trong solution nhưng không có project reference tới `Shop.Application`. Code trong Api có gọi được Application không? Vì sao?

**Thực hành:** sau Bước 1, mở `src/Shop.Domain/Shop.Domain.csproj`, đoán mỗi dòng nghĩa là gì rồi gửi mình đối chiếu.
