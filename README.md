# UniWork Overview

Repo `phanducquanguet/uniwork-overview`: nguồn của bộ slide **UniWork Overview**.


Hồ sơ giải pháp UniWork: bộ slide 31 trang, song ngữ **EN / VI** (mặc định EN), hai giao diện **tối / sáng** (mặc định tối). Chương 1–2 là nền tảng: kiến trúc 5 tầng, nguyên tắc, Work Graph (giữ tri thức doanh nghiệp, agent vào việc là có ngữ cảnh). Một trang chọn mô hình dẫn vào bốn chương giải pháp, xếp từ nhỏ đến lớn: 3 · doanh nghiệp nhỏ không cần cây đơn vị (một tổ chức, vài workspace; một ngày làm việc; bốn bước bắt đầu), 4 · doanh nghiệp nhiều cấp (khối, phòng ban; liên đới; vòng đời nhân sự; sáu bước), 5 · xã, phường (UBND, các phòng, trường học, trạm y tế, từng thôn; tình huống ứng phó bão; sáu bước), 6 · trường công nhiều phân hiệu (cây đơn vị, liên đới, chu kỳ tổ chuyên môn, sáu bước).

Toàn bộ nằm trong một file `index.html` (HTML, CSS, JS), không cần build.

## Xem và trình chiếu

- Mở `index.html` bằng trình duyệt, hoặc chạy `npm run serve` rồi vào http://localhost:8080. Cần mạng để tải font Google (Be Vietnam Pro, JetBrains Mono).
- Bản đăng trên Claude (riêng tư, chia sẻ từ menu Share): https://claude.ai/artifact/KkEP1nZ5NXjUrtaEGBDwCh

| Phím / thao tác | Kết quả |
|---|---|
| → · Space · nút **Next** · nhấp vào trang | Bước tiếp theo; hết bước thì sang trang (khi đang trình chiếu, Space và nhấp vào trang là tạm dừng) |
| ← · nút **Back** | Lùi một bước; ở bước đầu thì về trang trước (hiện ở bước cuối) |
| ↓ / ↑ hoặc nút ‹ › trên thanh dẫn giải | Tiến / lùi một bước, không đổi trang |
| Bấm vạch bước | Nhảy tới bước đó |
| **▶ Autoplay** | Tự chạy các bước còn lại của trang |
| **P** hoặc nút **▶ Play** trên thanh dưới | Trình chiếu cả bộ như video: tự qua từng bước, từng trang tới trang kết rồi dừng, theo đường trình bày đang chọn (cả bộ khoảng 10 phút ở tốc độ 1×). Ở 1×, mỗi bước đứng 3,8–7 giây theo độ dài lời dẫn, trang không có bước 5–12 giây theo lượng chữ; vạch dưới nút chạy hết thời gian của bước. Bấm lại, **P**, Space hay nhấp vào trang thì tạm dừng tại chỗ; phím mũi tên, chấm trang, mục lục thì dừng và trả quyền điều khiển cho người trình bày. Bấm ở trang kết thì chạy lại từ bìa. Kết hợp **F** để chiếu toàn màn hình |
| **<** / **>** (hoặc **,** / **.**) · nút **1×** cạnh nút Play | Tốc độ phát 0,5× · 0,75× · 1× · 1,25× · 1,5× · 2× cho trình chiếu cả bộ và nút tự chạy bước (trình duyệt nhớ lựa chọn). Đổi giữa chừng thì bước đang chạy giữ phần đã chạy. Ở 2× cả bộ khoảng 5 phút |
| **L** hoặc nút **EN \| VI** | Đổi ngôn ngữ (trình duyệt nhớ lựa chọn) |
| **T** hoặc nút ☾ / ☀ cạnh nút ngôn ngữ | Đổi giao diện tối / sáng (trình duyệt nhớ lựa chọn) |
| **F** | Toàn màn hình (thanh điều khiển ẩn, hiện lại khi rê chuột) |
| Home / End | Trang đầu / trang cuối |
| **M** hoặc nút **☰ Mục lục** | Mở mục lục: đi tới một chương, hoặc chọn **Trình bày cho** một khách hàng |
| **0–6** | Tới bìa (0) hoặc chương 1–6 |

**Trình bày cho một khách hàng.** Trong mục lục, chọn Doanh nghiệp nhỏ, Doanh nghiệp nhiều cấp, Xã, phường hay Trường học: Tiếp, Lùi, chấm trang và số trang chỉ đi qua bìa, Chương 1–2, chương của khách hàng đó và trang kết; chương đó được đánh số 03 cho liền mạch. Nút mục lục hiện tên khách hàng đang chọn. Link mở sẵn chế độ này: thêm `#small`, `#company`, `#commune` hoặc `#school` vào cuối đường dẫn (`#school/s12` mở ở trang 12).

## Cấu trúc

```
index.html                    bộ slide
drafts/workgraph-review.html  bản duyệt chương Work Graph (đã ghép vào index.html, giữ để tham khảo)
tools/audit.cjs               kiểm tra tự động
tools/light-theme.cjs         sinh giao diện sáng từ CSS của giao diện tối
.github/workflows/audit.yml   CI chạy kiểm tra cho mỗi push và pull request
```

## Sửa nội dung

- **Tiếng Việt là văn bản gốc**, viết thẳng trong HTML của `index.html`.
- **Tiếng Anh** nằm trong bảng `var EN = { ... }` trong `index.html`, mỗi dòng một cặp `"câu tiếng Việt": "English"`. Sửa hay thêm một câu tiếng Việt thì sửa hay thêm đúng dòng đó; câu thiếu bản dịch sẽ hiện tiếng Việt trên trang EN và bị `npm run audit` báo lỗi.
- Khi cùng một chữ tiếng Việt cần hai cách dịch (ví dụ "CUỘC HỌP" là tên mô-đun ở chỗ này nhưng là loại nút ở chỗ khác), đặt `data-en="..."` lên phần tử đó.
- **Đồ thị trang 7–9**: dữ liệu ở `GRAPHS` (mỗi nút: id, loại, nhãn, x, y, trạng thái theo bước; mỗi cạnh: từ, tới, nhãn, trạng thái). Câu dẫn giải từng bước ở `PAGES[].beats`.
- **Bước**: `data-st="2:in 4:hl"` nghĩa là từ bước 2 phần tử có class `in`, từ bước 4 có thêm `hl`. Trang đang hiện bước nào thì mang `data-beat="n"`, cho kiểu chỉ thuộc về đúng một bước (trang 12 tô màu và đổi chiều dòng chảy theo công tắc đang nói tới).
- **Cây đơn vị ở các chương 4–6**: dựng từ `CAMPUS3`, `TEAMS3`, `AGENCY4`, `VILLAGE4` bằng `unit3` (thẻ đơn vị) và `pill3` (đơn vị trên trang liên đới); trang liên đới mang class `fp`; tên trường, phân hiệu, tổ là tên chung ("Trường THPT X", "Phân hiệu A"), số liệu công việc là minh họa và có nhãn MINH HỌA.
- **Số trang và liên kết**: số trang (`.pageno`) do script đặt theo vị trí của trang, nên chèn hay bỏ một trang không phải đánh số lại. Ô trên trang bìa, thẻ trên trang chọn mô hình và mục lục trỏ tới trang bằng id (`data-go="#s-school"`), không bằng số. Mỗi trang của một chương giải pháp mang `data-part` (`small`, `company`, `commune`, `school`), là thứ chế độ Trình bày cho dựa vào.
- Trang được vẽ trên khung cố định 1600×900 rồi co giãn theo màn hình; mọi toạ độ trong file là toạ độ của khung này.
- **Giao diện sáng** là `html[data-theme="light"]`. CSS viết cho giao diện tối là bản gốc; `npm run theme` sinh bản sáng vào khối có đánh dấu ở cuối thẻ `<style>`: mọi khai báo màu được chép lại theo đúng thứ tự, màu viết cứng được đổi trong OKLab (màu nhấn giữ sắc và độ đậm, hạ độ sáng để đọc được trên nền trắng; màu trung tính lật độ sáng; bóng đen thành bóng xám nhạt). Không sửa tay khối sinh ra; sửa màu của giao diện tối thì chạy lại `npm run theme`. Token màu của giao diện sáng (`--teal`, `--fg`, …) và những chỗ cần chỉnh tay nằm ở khối ngay sau đó, đều bọc trong `:where(...)` để không nặng hơn luật gốc. Hình do script vẽ (bìa, đồ thị) dùng token `var(--teal)` hoặc mang class (`tlb`, `shd`, `plate`, …) để giao diện sáng với tới.

## Kiểm tra trước khi commit

```bash
npm install
npx playwright install chromium
npm run theme
npm run audit
```

`npm run audit` mở bộ slide ở cả hai ngôn ngữ và cả hai giao diện, đi qua **mọi bước của mọi trang**, và báo lỗi khi:

- một phần tử nằm ngoài trang, hoặc chữ tràn khỏi khung chứa nó;
- chữ đè lên chữ; nút đồ thị, nhãn cạnh, huy hiệu va vào nhau;
- câu dẫn giải của một bước xuống dòng (phải nằm gọn một dòng trên thanh dẫn giải);
- chữ nhỏ hơn 12.5px trong thiết kế 1600px (trang bị thu nhỏ trên laptop, chữ nhỏ hơn sẽ khó đọc);
- khối giao diện sáng sinh ra đã cũ so với CSS (quên chạy `npm run theme`);
- trang tiếng Anh còn chữ tiếng Việt (trừ tên người trong ví dụ và mã văn bản pháp luật như `TT-BGDĐT`).

Độ tương phản thấp chỉ là cảnh báo (`VERBOSE=1 npm run audit` để xem), vì vài trang cố ý làm mờ: người đã rời đi, nút đồ thị chưa tới lượt. Chỉ chạy một phần: `npm run audit -- vi light`.

## Nội dung phải đúng với sản phẩm

Bộ slide chỉ nói điều sản phẩm đang làm được, và gắn nhãn **LỘ TRÌNH / ROADMAP** cho phần chưa có. Khi sản phẩm thay đổi, đối chiếu lại các điểm sau với repo `UNIAI-TEAM/uniwork` trước khi trình bày:

| Nội dung trên slide | Trạng thái (2026-12-02) | Nguồn trong `UNIAI-TEAM/uniwork` |
|---|---|---|
| Tên trợ lý: Mind / UniWork Mind / Thư ký Mind (EN: Mind Scribe) | đang dùng | `docs/conventions.md` (bảng từ vựng) |
| AI không ghi thẳng bảng nghiệp vụ: đề xuất → người duyệt | đang chạy | ADR 0010, ADR 0044 |
| Mọi lời gọi mô hình qua AI Gateway; không lưu khóa AI cá nhân | đang chạy | ADR 0051 |
| Dữ liệu tách theo tổ chức | đang chạy | ADR 0008 |
| Nhật ký kiểm toán chỉ thêm | đang chạy | ADR 0012 |
| Work Graph tự dựng từ việc, họp, dự án, người & agent, phòng ban, tài liệu, kênh | đang chạy (cờ `graph`, `graph_ui` mặc định tắt; deck trình bày ở trạng thái bật) | ADR 0019, `docs/superpowers/specs/2026-10-07-work-graph-foundation-design.md` |
| Quan hệ "được bàn trong" do người gắn | chưa làm (lát 3) | cùng spec, §1.2 và §13 |
| Context Engine: Mind và agent đọc đồ thị lấy ngữ cảnh | **lộ trình** | cùng spec, §2 (ngoài phạm vi) |
| Email Hub | đang chạy | `apps/web/app/[orgSlug]/[workspaceSlug]/email` |
| Quy trình (Workflows) | **sắp có** | chưa có route |
| uniOffice Desktop | bản beta | ghi chú phát hành trong `packages/core/i18n/locales/vi.json` |
| Cây đơn vị nhiều cấp, một trưởng và các phó, workspace của đơn vị, thành viên theo đơn vị trong hồ sơ | đang chạy (v1.26.0) | ADR 0068 |
| Năm công tắc liên đới; mặc định Phụ trách cấp dưới và Tổng hợp công việc **tắt**, ba công tắc còn lại bật; chỉ chủ / quản trị tổ chức gạt, có xem trước | đang chạy | ADR 0068 §5–6, ADR 0061–0065 |
| Trang chủ "Vị trí của tôi": Từ cấp trên, Nhánh của tôi | đang chạy | ADR 0066 |
| Dựng cây đơn vị qua trợ lý AI bên ngoài (MCP) | đang chạy (cờ `mcp_connector` mặc định tắt; deck trình bày ở trạng thái bật) | ADR 0067 |
| Thư ký Mind (biên bản, việc cần làm) | đang chạy (cờ `meeting_scribe`, `meeting_minutes` mặc định tắt; deck trình bày ở trạng thái bật) | ADR 0045 |
| Hỏi Mind: một lượt hỏi chỉ đọc, trả lời có trích dẫn tới dữ liệu người hỏi được xem | đang chạy | `POST /workspaces/{id}/ai/ask` |
| Tạo việc từ tin nhắn có gợi ý bằng AI; Bắt kịp nhanh (AI tóm tắt tin chưa đọc) | đang chạy | `Chat task draft`, `Chat CatchUp` |
| Khách vào cuộc họp bằng link, không cần tài khoản | đang chạy | UNI-901, ADR 0063 (bối cảnh) |
| Workspace không gắn đơn vị là workspace độc lập; gắn được một workspace có sẵn vào đơn vị | đang chạy | ADR 0068 §1–2 |
| Đổi đơn vị cha, đổi người phụ trách có bản xem trước quyền; ngừng hoạt động giữ dữ liệu | đang chạy | ADR 0068 §6, F-03 |
| Tổ chuyên môn sinh hoạt ít nhất 2 tuần một lần; tổ trưởng, tổ phó | quy định của trường | Thông tư 32/2020/TT-BGDĐT, Điều 14 |
| Một hiệu trưởng; một phó hiệu trưởng ở trường chính và ở mỗi phân hiệu | quy định của trường công | Nghị quyết 37/2026/NQ-CP |
| Kênh thông báo đơn vị: người phụ trách và người được chỉ định đăng, mọi người trong nhánh đọc và thả cảm xúc, bài đăng có thông báo đẩy | đang chạy | ADR 0064 (§7, §8, §10) |
| Cơ quan chuyên môn của UBND xã: Văn phòng HĐND và UBND, Phòng Kinh tế (phường: Phòng Kinh tế, Hạ tầng và Đô thị), Phòng Văn hóa - Xã hội; từ 01/01/2026 tỉnh quyết định số phòng và tên gọi | quy định chính quyền địa phương | Nghị định 150/2025/NĐ-CP, sửa bởi Nghị định 370/2025/NĐ-CP |
| Trung tâm Phục vụ hành chính công cấp xã, giám đốc là một Phó Chủ tịch UBND xã | quy định chính quyền địa phương | Nghị định 118/2025/NĐ-CP |
| Trường mầm non, tiểu học, THCS do UBND cấp xã quản lý từ 01/7/2025 | quy định chính quyền địa phương | Nghị định 142/2025/NĐ-CP |
| Trạm y tế cấp xã là đơn vị sự nghiệp công lập thuộc UBND xã, có các điểm trạm | quy định ngành y tế | Thông tư 43/2025/TT-BYT (hiệu lực 01/01/2026) |
| Mỗi đơn vị đặt công tắc riêng, gần nhất thắng; Phụ trách cấp dưới xét tại đơn vị giữ workspace, nên một nhánh tắt thì cấp trên không vào workspace của nhánh đó | đang chạy | ADR 0068 §5, ADR 0061 §1 |
| Một người phụ trách nhiều đơn vị (Phó Chủ tịch kiêm giám đốc trung tâm) | được: mỗi đơn vị một trưởng, không giới hạn theo người | `idx_department_managers_one_head` |

Deck trình bày như khi **mọi cờ tính năng đã bật** (theo yêu cầu, 2026-12-02): không còn nhãn CẦN BẬT; nhãn LỘ TRÌNH chỉ dành cho phần chưa xây (Context Engine). Bảng trên ghi cờ nào mặc định tắt.

Chương 5 lấy ví dụ **Công ty X** (ba khối, chín phòng ban), chương 6 lấy **Công ty Y** (15 người, ba workspace); tên và số liệu là minh hoạ.

Chương 3 là ví dụ minh hoạ cho **trường công**; tạm thời mỗi phân hiệu có tổ chuyên môn riêng. Chương 4 lấy ví dụ một **xã** (có ghi chú cho phường); tình huống ứng phó bão là kịch bản minh hoạ, số liệu có nhãn MINH HỌA. Các giới hạn của bản hiện tại (một đơn vị chính mỗi người, không mời họp sang nhánh anh em, …) không đưa lên slide.

Sơ đồ trang bìa là hình minh hoạ chung, nhưng mỗi đường nối phải đúng: AI Core chỉ nối tới mô-đun nghiệp vụ (đề xuất → người duyệt) và tới cloud qua AI Gateway; chỉ mô-đun nghiệp vụ đọc và ghi dữ liệu.

## Lịch sử

Các commit trước khi tách repo được giữ nguyên từ thư mục `docs/pitch` của `UNIAI-TEAM/uniwork` (nhánh `claude/serene-keller-0z1yfn`), nơi bộ slide được làm ra.
