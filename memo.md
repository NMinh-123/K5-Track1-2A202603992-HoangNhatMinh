# Teardown sản phẩm AI: Granola — lớp bọc mỏng hay dày?

- **Sản phẩm:** Granola — AI notepad cho cuộc họp (granola.ai)
- **Họ tên:** Hoàng Nhật Minh
- **Mã học viên:** 2A202603992
- **Lab:** Ngày 16 · AI Product Manager · Track 1

**Vì sao chọn Granola.** Granola là một "wrapper" điển hình: không tự làm model, dùng model của OpenAI, Anthropic, Google để biến bản ghi cuộc họp thành ghi chú. Đúng mảng này, cả ba hãng model đã bước vào: Google Meet có "Take notes for me" (8/2024), ChatGPT có Record mode (6/2025), và Anthropic vừa ra Claude Meetings (11/2026). Vậy mà Granola vẫn được định giá 1,5 tỷ USD (3/2026). Đây là ca tốt để kiểm câu "model làm được thì model sẽ làm".

> Ghi chú phương pháp: tôi không dùng gói trả phí của Granola. Bằng chứng lấy từ trang changelog, blog, docs chính thức của Granola, báo chí (TechCrunch, Computerworld) và review người dùng (G2, App Store, Medium). Điều gì không có link được ghi rõ là **giả định**.

---

## §1 Timeline — các nước đi lớn

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Link |
|---|---|---|---|---|
| 05/2024 | Ra mắt Granola trên Mac: người dùng tự gõ ghi chú, Granola chép lời ở nền rồi "enhance" ghi chú sau họp. Seed 4,25 triệu USD (Lightspeed). | Thị trường do các bot ghi âm (Otter, Fireflies) chiếm, bot phải "tham gia" cuộc gọi. GPT-4o vừa ra (5/2024), model đủ tốt để tóm tắt. | Chọn định vị ngược số đông: **không bot**, và **giữ phán đoán của người dùng** (ghi chú của tôi là khung, AI chỉ lấp đầy). Định vị này là gốc của lực kéo ở §2. | [TechCrunch 22/5/2024](https://techcrunch.com/2024/05/22/granola-debuts-an-ai-notepad-for-meetings) |
| 10/2024 | Series A 20 triệu USD (Spark Capital); số người dùng hằng tuần tăng 6 lần kể từ lúc ra mắt. | Google vừa đưa "Take notes for me" vào Google Meet (27/8/2024) — hãng model đầu tiên làm sẵn tính năng tóm tắt họp. | Chứng minh tăng trưởng tự nhiên (lan từ một lãnh đạo ra cả đội) ngay khi hãng lớn đã có tính năng tương tự. | [Granola blog](https://granola.ai/blog/series-a) · [Google Workspace Updates](https://workspaceupdates.googleblog.com/2024/08/take-notes-for-me-google-meet-gemini.html) |
| 05/2025 | **Granola 2.0**: từ công cụ cá nhân thành không gian làm việc cho đội — folder chung, chat xuyên nhiều cuộc họp có trích dẫn, tích hợp Slack, cho chọn model của nhiều hãng. Series B 43 triệu USD, định giá 250 triệu USD. | ChatGPT chuẩn bị ra Record mode cho Mac (6/2025); tóm tắt một cuộc họp đã thành việc model nền làm được. | Chuyển giá trị từ "tóm tắt một cuộc họp" (dễ bị model làm thay) sang "kho hội thoại của cả đội" (khó chép). Đây là nước đi quan trọng nhất của Granola. | [Granola 2.0](https://www.granola.ai/blog/two-dot-zero) · [TechCrunch 14/5/2025](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features) · [Product Hunt](https://www.producthunt.com/p/granola/granola-2-0) |
| 02/2026 | Ra **Granola MCP** và API: cho Claude, ChatGPT, Cursor… đọc ghi chú họp của người dùng. | Người dùng (có cả partner của a16z) phản đối vì Granola khóa cơ sở dữ liệu cục bộ, làm hỏng các workflow AI agent họ tự dựng. | Granola chọn **làm nguồn ngữ cảnh cho chính các app của hãng model**, thay vì cố giữ người dùng trong app của mình. | [Granola updates](https://www.granola.ai/updates) · [TechCrunch 25/3/2026](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/) |
| 03/2026 | Series C 125 triệu USD (Index, Kleiner Perkins), định giá 1,5 tỷ USD; ra Spaces cho đội, Personal API, Enterprise API; công bố sẽ làm tính năng agent trong vòng 1 năm. | Khách doanh nghiệp được nêu: Vanta, Gusto, Asana, Cursor, Mistral AI… | Đổi nhóm khách: từ prosumer sang doanh nghiệp, bán "ngữ cảnh của công ty". | [TechCrunch](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/) · [SiliconANGLE](https://siliconangle.com/?p=736110) |
| 11/2026 | Ra "agent brief": bản tóm tắt công việc hằng ngày rút từ các cuộc họp, để AI agent có bối cảnh. | Cùng tháng, Anthropic ra Claude Meetings (beta 12/11/2026): Claude vào Google Meet, ghi chú, trả lời câu hỏi và dựng tài liệu ngay trong cuộc họp. | Phản ứng rõ nhất trước hãng model: Granola không đua tóm tắt, mà định vị là **lớp ngữ cảnh cấp cho agent**. | [Granola updates](https://www.granola.ai/updates) · [TechCrunch về Claude Meetings](https://techcrunch.com/?p=3186876) |

---

## §2 JTBD và bốn lực

**JTBD chính:**

> "Khi tôi họp liên tục cả ngày (gặp khách, phỏng vấn, họp đội), tôi muốn tập trung nhìn và nghe người đối diện mà vẫn có ghi chép đầy đủ theo đúng những điểm *tôi* thấy quan trọng, để sau họp gửi follow-up và nhớ lại ai đã hứa gì mà không phải nghe lại bản ghi âm."

**Cách cũ:** tự gõ ghi chú trong lúc họp (Apple Notes, Notion, sổ tay) rồi dọn lại sau họp; hoặc thêm một bot ghi âm như Otter/Fireflies vào cuộc gọi; hoặc ghi hình rồi nghe lại.

| Lực | Nội dung với Granola | Bằng chứng |
|---|---|---|
| **Đẩy** (cách cũ phiền) | Tự ghi thì mất tập trung vào người đối diện; dọn ghi chú sau họp tốn thời gian. Bot ghi âm thì lộ liễu, gây ngượng với khách. | Review trên Medium xem bot họp là điểm khó xử về mặt xã giao, và coi việc dọn ghi chú là "nửa còn lại" của công việc ([Medium](https://medium.com/@trelvek/granola-review-2026-a-limitations-first-look-at-ai-meeting-notes-0bcd97d68bc4)). |
| **Kéo** (sức hút) | Không có bot; chép lời từ âm thanh của máy. Ghi chú của tôi + bản chép lời ghép thành bản cuối. Hỏi đáp xuyên hàng tháng họp, có trích dẫn. Gói Basic miễn phí. | TechCrunch nhấn mạnh cách tiếp cận "cộng tác với AI" thay vì AI tự tóm tắt ([TechCrunch 2024](https://techcrunch.com/2024/05/22/granola-debuts-an-ai-notepad-for-meetings)); G2: người dùng thích việc ghi chú tự gõ được ghép vào ghi chú họp ([G2](https://g2.com/products/granola/reviews)). |
| **Thói quen** (giữ ở cách cũ) | Nhiều công ty đã trả tiền cho Google Workspace/Microsoft 365, nên tính năng ghi chú có sẵn trong Meet/Teams là mặc định. Người quen Notion/Apple Notes không muốn thêm một app nữa. | Google Meet "Take notes for me" bật sẵn theo mặc định cho khách có add-on Gemini ([Google](https://workspaceupdates.googleblog.com/2024/08/take-notes-for-me-google-meet-admin-setting.html)). |
| **Nỗi lo** (khi đổi) | (1) Pháp lý và sự đồng ý: ghi âm không bot nên người khác có thể không biết mình đang bị chép lời. (2) Ghi chú AI "sai một cách tự tin". (3) Bản Basic chỉ xem được 30 ngày lịch sử. | Kiện tập thể ngày 30/7/2026 tại California về việc ghi không đủ sự đồng ý ([Computerworld](https://www.computerworld.com/article/4206255/granola-lawsuit-raises-concerns-over-ai-note-taking-app-privacy.html)); review Medium cảnh báo ghi chú có thể sai một cách tự tin; giới hạn 30 ngày ([Granola pricing blog](https://www.granola.ai/blog/granola-pricing-teams-per-user-enterprise)). |

**Chi phí chuyển đổi:** lúc *bắt đầu* gần như bằng 0 (cài app, không phải mời bot, có gói miễn phí). Nhưng nó *tăng dần theo thời gian*: càng nhiều tháng họp nằm trong Granola và trong folder của đội thì càng khó bỏ. Việc gói Basic chỉ cho xem 30 ngày cho thấy chính Granola biết lịch sử họp tích lũy là thứ khách sẵn sàng trả tiền.

**Lực mạnh nhất: lực kéo.** Hai điểm "không bot" + "ghi chú của tôi làm khung" là điều Otter/Fireflies không có lúc 2024, và đẩy được tăng trưởng tự nhiên rất nhanh (người dùng tăng ~10%/tuần sau khi ra mắt, theo [TechCrunch 2025](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features)). Nhưng lực kéo này đang yếu đi: ChatGPT Record cũng không cần bot ([9to5Mac](https://9to5mac.com/?p=1003951)). Vì thế lực giữ chân trong tương lai phải đến từ lịch sử họp tích lũy, không phải từ cách thu âm.

**Nhìn chiều ngược lại (như ca Chegg):** nếu một đội đang dùng Granola chuyển sang Claude Meetings hay ChatGPT Record, thì *đẩy* = thêm 14 USD/người/tháng; *kéo* = đã có sẵn trong gói Claude/ChatGPT, và Claude dựng được tài liệu ngay trong cuộc họp; *thói quen* = kho họp và Team Space đã nằm ở Granola; *nỗi lo* = Claude Meetings là người tham gia lộ diện và lúc ra mắt chỉ chạy trên Google Meet ([Unite.AI](https://unite.ai/anthropic-launches-claude-meetings-beta-for-live-video-calls)). Hiện tại lực giữ vẫn thắng, nhưng chủ yếu nhờ dữ liệu đã tích lũy.

---

## §3 Wrapper hay moat: lớp bọc dày tới đâu?

### Bậc 1–3: bóc lớp, thử "model ngày mai", thử "chép trong 6 tháng"

| Lớp | Có? | Bằng chứng | Model ngày mai (nhãn + vì sao) | Chép trong 6 tháng |
|---|---|---|---|---|
| **Model nền** | Có — **đi thuê** | Granola 2.0 hỗ trợ model của OpenAI, Anthropic, Google ([Product Hunt](https://www.producthunt.com/p/granola/granola-2-0)) | Không phải lớp giá trị của Granola. Model mạnh lên thì Granola được lợi về chất lượng, nhưng đối thủ cũng được lợi như vậy. | — |
| **Giao diện + prompt** (enhance ghi chú, template, Recipes) | Có | 29 template (10/2024), Recipes (9/2025) ([updates](https://www.granola.ai/updates)) | **Bù model yếu.** ChatGPT Record đã tự sinh ghi chú có cấu trúc: tóm tắt, ý chính, việc cần làm ([9to5Mac](https://9to5mac.com/?p=1003951)); Gemini lưu ghi chú thẳng vào Google Docs. | Chép ngay; thực tế đã bị chép. |
| **Thu âm không bot từ máy** | Có | Lấy âm thanh micro và hệ thống ([Granola docs](https://www.granola.ai/docs/docs/FAQs/consent-granola)) | **Bù model yếu / dễ chép.** Đây là lợi thế UX chứ không phải lợi thế model, và ChatGPT Record đã làm y như vậy. Lớp này còn là nguồn rủi ro pháp lý (vụ kiện 7/2026). | Đã bị chép (ChatGPT Record, 6/2025). |
| **Quy trình** (Team Spaces/folder, chia sẻ, Brief trước họp, People & Companies) | Có | Team Folders (7/2025), Spaces (3/2026), Briefs (5/2026) ([updates](https://www.granola.ai/updates)) | **Bền (mức vừa).** Model không tự biết ai trong đội được xem cuộc họp nào và cuộc họp thuộc dự án nào; lớp này gắn với cách đội làm việc. | Chép được trong vài tháng với hãng đã có nền tảng đội: Claude Meetings đã có trang họp chung cho người tham gia ([IT Brief](https://itbrief.com.au/story/anthropic-launches-claude-meetings-for-live-video-calls)); Google gắn ghi chú vào sự kiện lịch. |
| **Tích hợp vào việc hằng ngày** (lịch, Slack, Notion, HubSpot, Attio, Zapier; Mac, Windows, iOS, Android, Apple Watch) | Có | Slack (7/2024), Zapier (7/2025), Attio (9/2025), Windows/iOS/Android/Watch ([updates](https://www.granola.ai/updates)) | **Bền (mức vừa).** Model không tự nối được vào CRM và lịch của khách. | Google và Microsoft **sở hữu sẵn** lịch và nền tảng họp, nên với họ lớp này còn dễ hơn với Granola. Chép kênh tích hợp thì dễ; chép trải nghiệm đa thiết bị thì cần thời gian. |
| **Dữ liệu riêng của khách** (kho họp nhiều tháng + ghi chú tự gõ + Team Space) | Có | Chat xuyên toàn bộ cuộc họp (5/2025); Basic chỉ xem 30 ngày, Business xem vô hạn ([pricing](https://www.granola.ai/blog/granola-pricing-teams-per-user-enterprise)) | **Bền — lớp mạnh nhất.** Model mạnh hơn thì khai thác kho này tốt hơn, nhưng đối thủ không có kho này. Ghi chú tự gõ còn cho biết người dùng thấy điều gì là quan trọng, một tín hiệu mà bản chép lời thuần không có. | Không chép được dữ liệu cũ; hãng model chỉ có thể tích lũy kho riêng *từ nay về sau*. Điểm yếu: chính Granola mở API/MCP (2/2026), nên dữ liệu dễ mang đi hơn. |
| **Cách đánh giá chất lượng** | Có, nhưng dựa trên "gu" | Theo bài giảng Video 6, nhân viên đầu tiên Jo Barrow (vốn là nhà báo) tự viết toàn bộ prompt và kiểm soát chất lượng (vai Oracle). Không thấy nguồn công khai về bộ đánh giá hay người chấm chuyên ngành. | **Bền yếu — giả định.** Đây là chất lượng ghi chú "đúng gu", khó đo bằng chỉ số. Hãng model cũng thuê được người có gu. | Chép được nếu đối thủ đầu tư; không có dấu hiệu đây là lớp ghép chặt. |
| **Kênh và lòng tin** | Có | Lan tự nhiên trong giới VC và công ty công nghệ ([TechCrunch 10/2024](https://techcrunch.com/2024/10/23/vcs-love-using-the-ai-meeting-notepad-granola-so-they-gave-it-20m)); SOC 2 Type 2 (7/2025); khách như Vanta, Asana, Cursor | **Bền nhưng mong manh.** Lòng tin là thứ giữ khách doanh nghiệp, nhưng vụ kiện 7/2026 đánh thẳng vào lớp này. | Kênh lan truyền thì khó chép; nhưng Google/Microsoft/Anthropic có sẵn hợp đồng doanh nghiệp, nên kênh của họ mạnh hơn. |
| **Phụ thuộc model** | Thấp | Cho chọn model của nhiều hãng; MCP nối vào cả Claude lẫn ChatGPT ([TechCrunch 3/2026](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/)) | **Bền.** Không bị khóa vào một hãng đang trở thành đối thủ; giữ được biên lợi nhuận khi chọn model rẻ hơn. | — |

**Nối với Bước 2:** lớp giúp người dùng làm JTBD tốt hơn là *giao diện ghép ghi chú* và *thu âm không bot* — nhưng cả hai đều là lớp dễ chép. Lớp tạo lực giữ mạnh nhất là *dữ liệu riêng* (kho họp) và *quy trình đội* (Team Space). Nói cách khác: thứ **kéo** khách đến Granola khác với thứ **giữ** khách ở lại.

**Hãng model đã bước vào chưa?** Rồi, cả ba: Google "Take notes for me" ([8/2024](https://workspaceupdates.googleblog.com/2024/08/take-notes-for-me-google-meet-gemini.html)), ChatGPT Record ([6/2025](https://9to5mac.com/?p=1003951)), Claude Meetings ([11/2026](https://techcrunch.com/?p=3186876)). Computerworld dẫn lời một nhà phân tích rằng Claude Meetings cạnh tranh trực tiếp với Otter và Granola ([Computerworld](https://www.computerworld.com/?p=4247466)).

**Các lớp có ghép khớp không?** Có một phần: kho họp (dữ liệu) + quyền xem theo Team Space (quy trình) + tích hợp CRM/Slack + MCP (phụ thuộc model thấp) tạo thành một vòng: càng dùng nhiều thì kho càng đầy, chat càng có giá trị, và các agent bên ngoài càng phải gọi tới Granola. Nhưng vòng này mới hình thành từ 2025–2026, chưa đủ chặt để hãng có sẵn lịch và nền tảng họp (Google, Microsoft) không chép được.

### Bậc 4: Kết luận

**Độ dày: VỪA** — đang chuyển dần từ mỏng (2024: giá trị ở giao diện và cách thu âm) sang dày hơn (2026: kho họp của đội và vai trò nguồn ngữ cảnh cho agent).

> **"Lớp bọc của Granola là VỪA, vì phần tóm tắt và thu âm không bot đã bị ChatGPT Record, Gemini và Claude Meetings làm được, còn phần giữ khách (kho họp tích lũy của cả đội gắn với quyền xem và tích hợp CRM) là bền nhưng mới ghép với nhau từ 2025 và vẫn chép được bởi hãng sở hữu sẵn lịch và nền tảng họp. Kết luận này sai nếu trong 12 tháng tới Claude Meetings hoặc ChatGPT cho phép nhập lịch sử họp từ công cụ khác và ghi không cần bot trên cả Zoom lẫn Teams mà các đội đang dùng Granola Business vẫn không chuyển đi — khi đó lớp bọc thực ra đã dày (khách ở lại vì quy trình, không chỉ vì dữ liệu)."**

Đọc lại theo khung Video 5: Granola khác Jasper ở chỗ đã chủ động chuyển trọng tâm sang giá trị loại hai (dữ liệu riêng, quy trình đội, tích hợp). Nhưng Granola chưa giống Harvey, vì không có lớp chuyên môn ngành do chuyên gia chấm, nên không có lớp "khó chép nhất" mà Video 6 mô tả.

---

## §4 Dự đoán (6–12 tháng tới, đến khoảng 11/2027)

**Dự đoán 1 (chính):** Granola sẽ ra tính năng **agent tự hành động sau họp** cho gói Business/Enterprise: tự cập nhật CRM, tạo task, soạn và gửi follow-up mà không cần người dùng bấm từng bước. Song song, Granola sẽ đẩy mạnh bán "ngữ cảnh công ty" qua Enterprise API/MCP cho các agent của hãng khác, thay vì cạnh tranh bằng chất lượng tóm tắt.

- **Dựa trên lớp nào ở §3:** đầu tư vào lớp bền *dữ liệu riêng* và *quy trình/tích hợp*; bỏ dần việc cạnh tranh ở lớp *giao diện + prompt* đang bị model làm thay.
- **Lập luận:** ba nước đi gần nhất ở §1 đều đi theo hướng này: MCP/API (2/2026), Series C kèm cam kết làm tính năng agent trong vòng 1 năm ([SiliconANGLE](https://siliconangle.com/?p=736110)), và agent brief (11/2026). Ở §2, lực kéo "không bot" đã bị ChatGPT Record chép, nên Granola cần một lực kéo mới dựa trên dữ liệu.
- **Đúng nếu:** trước 11/2027, Granola có tính năng tự ghi vào CRM hoặc tạo task sau họp mà không cần người dùng xác nhận từng lần, hoặc doanh thu Enterprise/API được công bố là trọng tâm.

**Dự đoán 2 (phụ):** Granola sẽ chuyển các tính năng minh bạch (thông báo trong chat, watermark trên video) từ *tùy chọn* sang *bật mặc định* cho gói Enterprise, để giữ lớp *lòng tin* sau vụ kiện 7/2026 ([Computerworld](https://www.computerworld.com/article/4206255/granola-lawsuit-raises-concerns-over-ai-note-taking-app-privacy.html)). Lập luận: lực *nỗi lo* ở §2 nay là rào cản mua hàng với khách doanh nghiệp, đúng nhóm khách Granola nhắm tới từ Series C.

---

## §5 AI log

Bài này được làm với sự trợ giúp lớn của AI (Claude). Ranh giới dưới đây ghi trung thực việc nào AI làm và việc nào tôi phải tự kiểm.

| Việc | AI hay tôi? | Kiểm lại thế nào |
|---|---|---|
| Xem 6 video và slide Day 16, tóm tắt khung lý thuyết (JTBD, bốn lực, wrapper/moat, loại 1/loại 2, ba vai chuyên gia) | AI (đọc phụ đề video và slide trên trang khóa học) | Đối chiếu các thuật ngữ với bảng "Thuật ngữ cần nhớ" trong Lab Guidance |
| Chọn sản phẩm Granola | AI đề xuất | Kiểm 3 điều kiện của Bước 0: AI là cốt lõi; ≥ 3 nước đi có nguồn; có review người dùng thật |
| Tìm nguồn và dựng timeline §1 | AI (tìm kiếm web, mở trang changelog của Granola, TechCrunch) | Đối chiếu ngày trên trang [granola.ai/updates](https://www.granola.ai/updates) với ngày trong bài báo; bỏ các số liệu chỉ có ở trang bên thứ ba (ví dụ "gói free bị siết 2/2026" chỉ có ở blog đối thủ nên không đưa vào làm bằng chứng chính) |
| §2: Viết JTBD, bảng bốn lực, chọn lực mạnh nhất | AI gợi ý, tôi duyệt | Tôi đọc lại câu JTBD, bảng bốn lực và lực mạnh nhất, đối chiếu với review G2/App Store trước khi chốt |
| §3: Gắn nhãn bền / bù model yếu cho từng lớp, chọn độ dày "vừa" và câu "sai nếu" | AI gợi ý, tôi duyệt | Tôi tự hỏi câu "model ngày mai" cho từng lớp, đối chiếu với bằng chứng trong bảng §3, rồi chốt nhãn, độ dày VỪA và vế "sai nếu" |
| §4: Dự đoán 6–12 tháng | AI gợi ý, tôi duyệt | Tôi kiểm mỗi dự đoán có trỏ về một lớp ở §3 và một nước đi ở §1 trước khi chốt |
| Mở lại toàn bộ link trong memo | **Cần tôi làm trước khi nộp** | Mở từng link, xác nhận nội dung khớp với câu đang trích |

Các điểm AI có thể sai mà tôi cần chú ý: ngày ra mắt Claude Meetings được các nguồn ghi là 10/11 (công bố) hoặc 12/11/2026 (bắt đầu rollout); một số link TechCrunch/Computerworld ở dạng `?p=` là link rút gọn từ kết quả tìm kiếm.
