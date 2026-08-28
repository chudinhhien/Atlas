# Atlas — PRD

Hệ thống hub tập hợp và tổ chức kiến thức đã học.

| | |
|---|---|
| Trạng thái | Đã chốt cho P0. Mở lại khi có câu trả lời Q-1 đến Q-6 |
| Phiên bản | 1.0 |
| Ngày | 2026-08-28 |
| Tác giả | (bạn) |
| Loại tài liệu | Product Requirements Document |
| Ngôn ngữ | Tiếng Việt, thuật ngữ kỹ thuật giữ nguyên tiếng Anh |

---

## 1. Bối cảnh và vấn đề

### 1.1 Tình trạng hiện tại

Người dùng đang học song song nhiều mảng nội dung rất khác nhau về bản chất:

- Ngoại ngữ: từ vựng, ngữ pháp, luyện thi BJT
- Chứng chỉ IT: AWS, FE (基本情報技術者), IT Passport
- Thuật toán: LeetCode
- Kiến thức thiết kế: system design, OOP

Công cụ đang dùng: **Anki**, **Quizlet**, **Obsidian/Notion**. Ba công cụ này đều tốt ở việc *lưu trữ và ôn tập*, nhưng không giải quyết được khâu đầu vào.

### 1.2 Vấn đề cốt lõi: phân mảnh

Vấn đề chính **không phải** ma sát khi nhập liệu. Đó là hệ quả. Vấn đề gốc là kiến thức đã học bị **phân mảnh qua nhiều công cụ**, mỗi công cụ giữ một phần, không nơi nào giữ toàn cảnh.

Hai hệ quả cụ thể:

1. **Không truy xuất lại được.** Đã học một thứ nhưng không biết nó nằm ở đâu, nên khi cần thì học lại từ đầu.
2. **Không đo lường được.** Không có chỗ nào trả lời được "tháng này tôi học được gì", "mảng nào đang yếu", "cái gì học rồi mà lâu không ôn". Lịch sử ôn tập nằm ở Anki, ghi chú nằm ở Obsidian, còn tiến độ LeetCode thì không được ghi lại ở đâu cả.

Ma sát khi capture chỉ làm vấn đề này nặng thêm, vì nó khiến phần lớn thứ gặp được không bao giờ được ghi lại lần nào.

### 1.3 Insight định hướng thiết kế: hub, không phải router

Có hai kiến trúc khả dĩ, và chỉ một cái giải được bài toán ở 1.2.

**Router** (đã loại bỏ): capture nội dung rồi định tuyến ra Anki / Obsidian / Quizlet. Rẻ để xây, nhưng kiến thức vẫn nằm rải rác ở ba nơi. Thực tế hướng này làm phân mảnh **nặng thêm**, vì nó tăng tốc độ rót dữ liệu vào nhiều nơi khác nhau.

**Hub** (đã chọn): hệ thống này giữ **bản gốc duy nhất** của mọi thứ đã học. Các công cụ hiện tại hạ cấp thành bản chiếu (projection) sinh ra từ hub và có thể sinh lại bất cứ lúc nào:

- Anki không còn là nơi lưu thẻ, chỉ là engine ôn tập đọc từ hub. Xóa sạch deck vẫn sinh lại được.
- Obsidian là view để đọc và liên kết note.
- Quizlet là kênh xuất khi cần chia sẻ hoặc học trên máy khác.

Luồng dữ liệu ra ngoài là **một chiều**. Không bao giờ sửa ở đầu ra rồi sync ngược về hub, vì như vậy sẽ mất tính duy nhất của bản gốc và tái tạo lại đúng vấn đề phân mảnh.

### 1.4 Vì sao tham vọng AI buộc phải chọn hub

Yêu cầu tương lai của người dùng là dùng AI để phân tích dữ liệu học, đưa ra lời khuyên, và sinh đề kiểm tra. Yêu cầu này chỉ khả thi khi tồn tại **một corpus thống nhất và truy vấn được**.

Nếu dữ liệu nằm ở ba app thì không có gì để phân tích. Đây không phải lựa chọn về sở thích kiến trúc: tầng dữ liệu thống nhất là **tiền đề bắt buộc** của tầng AI. Vì vậy dù tầng AI thuộc phase sau, mô hình dữ liệu ở P0 phải được thiết kế để đỡ được nó, cụ thể là phải ghi lại lịch sử ôn tập và kết quả luyện tập ngay từ đầu chứ không chỉ ghi nội dung.

---

## 2. Mục tiêu và phạm vi

### 2.1 Mục tiêu

Mục tiêu chia làm hai nhóm. Nhóm sản phẩm là giá trị người dùng cảm nhận được. Nhóm kỹ thuật không tạo giá trị cảm nhận được ngay, nhưng là các one-way door tại 4.6 mà nếu bỏ qua thì sau này không sửa được.

**Goals sản phẩm**

| # | Mục tiêu | Vì sao |
|---|---|---|
| G-1 | Ghi lại một mẩu kiến thức trong dưới 5 giây, từ cả laptop và điện thoại, không phải chọn deck hay gõ nghĩa lúc đó | Vượt ngưỡng này thì người dùng không làm, và hệ thống phía sau vô nghĩa vì không có dữ liệu vào |
| G-2 | Không mẩu nào capture rồi mà biến mất. Mọi item đều tới được một trong hai trạng thái: đã vào hub, hoặc đang chờ duyệt | Mất dữ liệu một lần là mất tin tưởng vĩnh viễn vào hub. Đây là điều kiện sống của AD-1 |
| G-3 | Trả lời được "tôi đã học những gì" tại một chỗ duy nhất, xuyên mọi lĩnh vực và mọi công cụ | Chính là bài toán phân mảnh tại 1.2 |
| G-4 | Sinh lại được toàn bộ deck Anki, file Quizlet, file Excel từ hub bằng một hành động, bất cứ lúc nào | Là bằng chứng kiểm chứng được rằng AD-2 hoạt động. Nếu không sinh lại được thì hệ thống đã âm thầm biến thành router |
| G-5 | Phân loại tự động đủ tốt để phần lớn item không cần người duyệt, phần còn lại vào queue rõ ràng | Duyệt tất cả thì bỏ sau hai tuần. Không duyệt gì thì rác lọt vào. Xem AD-11 |

**Goals kỹ thuật (one-way door)**

| # | Mục tiêu | Tham chiếu |
|---|---|---|
| G-6 | Schema mang `user_id` và ranh giới auth tập trung, dù P0 chỉ có một người dùng | AD-16, AD-17 |
| G-7 | Anki, Obsidian, Quizlet nằm sau interface, không nằm trong lõi | AD-15 |
| G-8 | Review history và practice log được ghi từ ngày đầu | AD-12 |
| G-9 | Token và chi phí AI được đo và lưu cho từng lần gọi | AD-18 |
| G-10 | Toàn bộ là server-side code, deploy local ở P0, deploy được lên VPS mà không viết lại | AD-7 |

### 2.2 Không nằm trong phạm vi (Non-goals)

Mục này là công cụ chính chống rủi ro scope ở R-2. Scope dự án đã nở một lần (từ pipeline từ vựng thành hệ quản lý học tập). Bất kỳ đề xuất tính năng nào trùng với danh sách dưới đây đều bị từ chối mà không cần bàn lại.

**Không làm vì đã có công cụ tốt hơn**

1. Không tự viết SRS scheduler. Anki lo phần lịch ôn tập.
2. Không tự viết note editor giàu tính năng. Obsidian lo phần đọc và liên kết note.
3. Không làm social, chia sẻ, cộng đồng, hay marketplace nội dung.
4. Không làm auth, đăng nhập, phân quyền ở P0. Schema chuẩn bị sẵn theo AD-16 và AD-17, nhưng runtime chỉ phục vụ một người.

**Hoãn có chủ đích, không phải không bao giờ**

5. Không làm importer cho dữ liệu cũ ở P0 (theo wedge strategy tại 4.4).
6. Không làm OCR ảnh **chụp sách giấy bằng điện thoại** (nghiêng, bóng, cong trang) ở P0. Trang scan phẳng và trang export từ GoodNotes thì có, xem 4.7.
7. Không xây pipeline computer vision tự dò vùng màu, cắt ảnh, OCR rồi ghép. Vision model làm cả hai việc trong một lần gọi.
7. Không tự động hóa trình duyệt để hút nội dung trang web, ở bất kỳ phase nào. Ràng buộc EDR tại 7.2.
8. Không làm tầng AI phân tích và tư vấn ở P0. P0 chỉ đảm bảo dữ liệu được ghi để sau này làm được (AD-12).
9. Không làm chức năng sinh đề kiểm tra ở P0.
10. Không hỗ trợ nhánh LeetCode và system design ở P0.
11. Điện thoại không làm chức năng review, sửa, hay quản lý ở P0 và P1. Chỉ capture (AD-14).

**Giới hạn về bản chất, cần nói rõ để tránh kỳ vọng sai**

12. Atlas không phải nơi người dùng ngồi học. Nó là nơi kiến thức được tổ chức. Việc học vẫn diễn ra ở Anki, ở sách, ở IDE.
13. Không nhận nội dung nghiệp vụ của công ty. Đây là công cụ học tập cá nhân (xem thêm 7.2).
14. Không sync hai chiều với bất kỳ công cụ nào. Chỉ một chiều đi ra, theo AD-2.
15. Không đảm bảo AI trích xuất đúng 100%. Bước review tồn tại chính vì thế.
16. Không phải công cụ backup cho Anki hay Obsidian.

### 2.3 Định nghĩa thành công

**Outcome (lời của người dùng)**

Quản lý được việc học một cách hiệu quả. Kiến thức đã học không còn rải rác khắp nơi, nên không bị quên vì không biết nó ở đâu.

Cần phân biệt rõ hai vấn đề nằm trong câu trên, vì chúng đo khác nhau và do hai thứ khác nhau giải quyết:

| Vấn đề | Nguyên nhân | Ai giải quyết |
|---|---|---|
| Quên | Không ôn lại | Anki, qua projection từ Atlas |
| Không tìm lại được | Rải rác | Atlas |

Atlas làm giảm việc quên theo hai đường gián tiếp: đảm bảo mọi thứ học được đều vào được lịch ôn thay vì rơi mất, và làm việc tra lại rẻ đến mức người dùng chịu tra. Atlas không tự làm người dùng nhớ. Đặt kỳ vọng sai ở điểm này sẽ dẫn tới kết luận sai khi đánh giá.

**Lagging indicator — đo kết quả, kiểm tra sau 60-90 ngày**

| # | Phép thử | Ngưỡng đạt |
|---|---|---|
| S-1 | Coverage: chọn ngẫu nhiên những thứ đã học trong tháng qua, bao nhiêu phần có mặt trong Atlas | Phần lớn. Nếu nhiều thứ học rồi mà không có trong Atlas thì capture chưa đủ rẻ, G-1 chưa đạt |
| S-2 | Retrieval: chọn 10 mục đã học từ 2 tháng trước, tìm lại được trong Atlas trong bao lâu | Dưới 30 giây mỗi mục. Đây là phép thử trực tiếp cho câu "không còn rải rác" |
| S-3 | Regeneration: xóa toàn bộ deck Anki, sinh lại từ Atlas | Sinh lại đầy đủ, không mất mục nào. Guardrail cho AD-1 và AD-2 |

**Leading indicator — cảnh báo sớm, xem hằng tuần**

| # | Chỉ số | Dấu hiệu xấu |
|---|---|---|
| S-4 | Số ngày trong tuần có capture | Giảm dần qua các tuần nghĩa là ma sát vẫn còn quá cao |
| S-5 | Số item tồn trong review queue | Phình lên liên tục nghĩa là phân loại tự động chưa đủ tốt, AD-11 đang hỏng |
| S-6 | Khoảng thời gian từ lúc capture tới lúc vào hub | Kéo dài nghĩa là bước process đang bị bỏ, và inbox đang biến thành bãi rác |

**Counter-metric — chỉ số KHÔNG được dùng để đánh giá**

Tổng số item trong Atlas. Đây là vanity metric. Nhiều item không đồng nghĩa học tốt hơn, và tối ưu theo nó sẽ khuyến khích capture bừa, làm hỏng cả S-2 lẫn S-5. Nếu có ngày người dùng thấy vui vì con số này tăng, đó là dấu hiệu đang đo sai thứ.

### 2.4 Vision dài hạn

Vision là hướng đi, không phải cam kết. Nó tồn tại trong tài liệu này để giải thích vì sao P0 phải chịu thêm năm goal kỹ thuật G-6 đến G-10, và **không** để cấp phép cho việc mở rộng scope. Nếu một đề xuất tính năng chỉ được biện minh bằng vision mà không phục vụ được người dùng thật duy nhất đang có, đề xuất đó bị từ chối.

**Chân trời 1 — Atlas là hub cá nhân (P0 đến P2)**

Mọi thứ người dùng học được đều đi qua Atlas. Kiến thức không còn rải rác. Câu hỏi "tôi đã học gì" có một chỗ để trả lời. Đây là phạm vi của toàn bộ phần còn lại của tài liệu này.

**Chân trời 2 — Atlas trở thành cố vấn học tập**

Khi corpus đã tích tụ đủ, tầng AI đọc dữ liệu hành vi học và làm những việc không công cụ đơn lẻ nào làm được: chỉ ra mảng đang yếu, phát hiện thứ học rồi mà lâu không ôn, sinh đề kiểm tra nhắm vào đúng điểm yếu, đề xuất thứ tự học. Điều kiện tiên quyết là G-8, và đó là lý do G-8 nằm ở P0 dù tính năng thì ở phase sau.

Điểm cần nhấn: giá trị của chân trời 2 không đến từ model AI mạnh hơn, mà đến từ việc sở hữu corpus mà người khác không có. Xem 4.4.

**Chân trời 3 — Atlas trở thành sản phẩm thương mại**

Có thể xảy ra, không phải mục tiêu đang theo đuổi. Điều kiện để bắt đầu bàn nghiêm túc là bằng chứng retention từ chính tác giả: dùng thật, hằng ngày, trong ít nhất sáu tháng. Nếu chính tác giả bỏ dùng thì mọi câu hỏi về thị trường đều vô nghĩa.

Nếu tới được chân trời này thì bốn thay đổi sau là bắt buộc, và cả bốn đã được P0 chuẩn bị đường: auth và multi-tenant thật (G-6), gỡ phụ thuộc cứng vào Anki và Obsidian (G-7), mô hình chi phí và định giá dựa trên dữ liệu đo được (G-9), và hạ tầng chạy trên internet (G-10).

Rủi ro của chân trời này được ghi tại R-4.

---

## 3. Người dùng và tình huống sử dụng

### 3.1 Người dùng

Một người duy nhất (tác giả). Không có yêu cầu multi-user, không cần phân quyền, không cần đăng nhập.

### 3.2 Các tình huống sử dụng chính

**UC-1 — Luyện đề đọc hiểu trên iPad**

Đang làm đề 練習 trong sách N1 (bản scan, mở bằng GoodNotes). Gặp các từ chưa biết, highlight vàng ngay trong lúc làm bài, không dừng lại tra cứu. Làm xong bài thì export trang, share sang Telegram bot. Buổi tối mở Atlas trên laptop, duyệt danh sách đã được trích xuất, sửa mấy chỗ vision đọc sai, xác nhận. Thẻ tự vào deck Anki.

Điểm cần đúng: highlight không được làm gián đoạn việc làm bài. Toàn bộ việc tra nghĩa và tạo thẻ xảy ra sau, ở laptop.

**UC-2 — Học từ vựng từ PDF có cấu trúc**

Học một lượt từ vựng Riki trên laptop, highlight những từ đã học trong file PDF. Mở Atlas, chọn file đó, Atlas đọc annotation layer và lấy đủ nghĩa, furigana, câu ví dụ có sẵn trên trang. Confidence cao nên phần lớn tự vào hub không cần duyệt.

Điểm cần đúng: không để AI viết lại nghĩa vốn đã chuẩn trên trang.

**UC-3 — Đọc bài trên điện thoại**

Đọc một bài tiếng Nhật trên web hoặc app. Gặp cụm không biết, copy cả câu chứa nó, gửi vào Telegram bot. Xong. Không mở app nào khác, không phân loại gì.

**UC-4 — Nhìn lại việc học**

Cuối tuần muốn biết tuần này học được gì, mảng nào lâu không ôn. Mở Atlas, xem ở một chỗ duy nhất, không phải mở Anki rồi Obsidian rồi Notion.

Đây là tình huống trực tiếp phục vụ G-3 và là phép thử S-2.

**UC-5 — Đổi máy hoặc mất dữ liệu Anki**

Cài lại Anki trên máy mới, deck trống. Mở Atlas, bấm một lần, toàn bộ deck được sinh lại từ hub.

Đây là tình huống kiểm chứng AD-1 và AD-2, và là phép thử S-3. Nếu tình huống này không chạy được thì hệ thống đã âm thầm biến thành router.

---

## 4. Quyết định kiến trúc chốt sớm

Các quyết định dưới đây được chốt trước phần yêu cầu chi tiết vì chúng định hình toàn bộ scope.

| # | Quyết định | Lý do |
|---|---|---|
| AD-1 | Hub, không phải router. Atlas giữ bản gốc duy nhất | Router không giải được bài toán phân mảnh và làm nó nặng thêm. Xem 1.3 |
| AD-2 | Mọi đầu ra là projection, sinh lại được, luồng một chiều | Hai bản gốc là tái tạo lại đúng vấn đề phân mảnh. Xóa deck Anki phải là việc vô hại |
| AD-3 | Định dạng mở: SQLite + markdown, không format độc quyền | Người dùng phải luôn rời được hệ thống này. Chống rủi ro R-1 |
| AD-4 | SQLite là store. Excel và TSV chỉ là export | Xem 4.1 |
| AD-5 | Mọi truy cập dữ liệu đi qua một repository layer | Giữ ngỏ khả năng đổi storage engine mà không phải viết lại app |
| AD-6 | Anki là review engine, không phải nơi lưu trữ | Không tự viết scheduler SRS. Anki tốt hơn bất cứ thứ tự viết được |
| AD-7 | Server-side web app, deploy local ở P0. Không phải desktop app | Cùng codebase deploy lên VPS sau này là thành sản phẩm. Desktop app chặn hoàn toàn đường này |
| AD-8 | Inbox model: capture là fire-and-forget, xử lý để sau | Capture phải xong trong 3-5 giây vì diễn ra khi đang làm việc khác. Xem 4.2 |
| AD-9 | Xử lý kích hoạt khi mở app, không dùng scheduled job | Job hẹn giờ không chạy khi máy sleep. Trên PC công ty còn thêm một scheduled task cho EDR để ý |
| AD-10 | Context switch (chế độ học hiện tại) là tín hiệu phân loại chính | Rẻ gần như bằng không, xóa phần lớn mơ hồ trong phân loại. Xem 4.3 |
| AD-11 | Định tuyến theo confidence: cao thì auto-commit, thấp thì vào review queue | Duyệt tất cả thì người dùng bỏ sau hai tuần. Auto tất cả thì rác lọt vào và mất tin tưởng |
| AD-12 | Ghi review history và practice log ngay từ P0 | Tầng AI phase sau không thể phân tích dữ liệu chưa từng được ghi. Xem 1.4 |
| AD-13 | Wedge strategy: P0 là capture cho ngoại ngữ, nhưng ghi vào schema hub từ dòng code đầu | Xem 4.4 |
| AD-14 | Điện thoại là capture-only client, không phải app đầy đủ | Capture ngắn và rời rạc thì điện thoại làm tốt nhất. Review hàng loạt thì cần bàn phím. Xem 4.5 |
| AD-15 | Anki và Obsidian nằm sau interface, là plugin, không phải lõi | Sản phẩm thương mại không thể buộc người dùng cài Anki. One-way door nếu để vào lõi |
| AD-16 | Mọi bảng có `user_id` từ ngày đầu, dù chỉ có một người dùng | One-way door. Thêm cột này sau là phải migrate toàn bộ dữ liệu |
| AD-17 | Ranh giới auth tập trung một chỗ, không rải "user ngầm định" trong code | One-way door. P0 chưa cần đăng nhập nhưng cần một chỗ duy nhất trả lời "ai đang gọi" |
| AD-18 | Đo token và chi phí AI cho từng lần gọi, ghi vào DB | One-way door về dữ liệu. Không đo từ đầu thì sau này không định giá được sản phẩm |
| AD-19 | P0 dùng Telegram bot làm kênh capture từ điện thoại | Two-way door. Cho mobile capture thật trong ~1 ngày làm việc, không phải viết app. Dùng được share sheet của iOS/Android, hoạt động cả khi laptop tắt. Thay bằng PWA ở phase sau khi đã có server trên VPS |
| AD-20 | Highlight là kênh capture chính, không phải copy text | Đây là workflow thật của người dùng. Xem 4.7 |
| AD-21 | Hai extractor sau một interface chung, hội tụ ngay sau bước đầu | Đường PDF annotation và đường vision khác nhau chỉ ở cách lấy chuỗi ra. Toàn bộ pipeline phía sau dùng chung. Xem 4.7 |
| AD-22 | Item từ đường vision luôn vào review queue, không bao giờ auto-commit | Vision có thể đọc sai hoặc bỏ sót. Đường PDF annotation thì auto-commit được vì text là chắc chắn. Áp dụng AD-11 |
| AD-23 | Quy ước màu highlight: vàng là nội dung cần đưa vào Atlas, mọi màu khác bị bỏ qua | Người dùng dùng nhiều màu với ý nghĩa khác nhau. Cam kết quy ước rẻ hơn nhiều so với dạy AI phân biệt ý định |
| AD-24 | Các AD về ranh giới tầng phải được enforce bằng máy trong CI, không chỉ ghi trong tài liệu | Code do AI agent viết. Agent không hiểu tinh thần của quyết định kiến trúc, nó sẽ đi đường ngắn nhất để test pass. Xem 7.4 |
| AD-25 | Agent mở PR, CI phải xanh, người merge. Merge xong mới auto-deploy | Không có người dùng nào khác phát hiện khi hệ thống hỏng. Mất dữ liệu ở đây là mất luôn, và G-2 đặt "không mất item" thành mục tiêu sống |

### 4.1 Vì sao SQLite là store, Excel chỉ là export

Excel là một projection, cùng loại với Anki và Quizlet, không phải nơi giữ bản gốc. Bốn lý do:

| Vấn đề của xlsx | Hệ quả |
|---|---|
| Không truy vấn được theo quan hệ | Không trả lời được "từ nào tôi fail 3 lần trở lên trong tháng qua" |
| Review history là dữ liệu tăng vô hạn | Mỗi lần ôn một item là một dòng mới. Sau một năm file phình và chậm |
| Nhiều ngôn ngữ, nhiều loại item, mỗi loại một schema | Một sheet thì cột trống la liệt. Nhiều sheet thì mất liên kết |
| Hai máy cùng sync một file xlsx | OneDrive tạo bản "Copy conflict" và mất dữ liệu. Đây là rủi ro nặng nhất vì hệ thống chạy trên hai máy |

Người dùng vẫn có Excel khi cần nhìn dạng bảng: bấm một nút thì sinh file xlsx từ SQLite. File xlsx hỏng thì sinh lại, không mất gì.

### 4.2 Inbox model

Capture và xử lý tách nhau về thời gian, giống hộp thư đến. Người dùng không phân loại email lúc nó tới, mà để dồn rồi dọn một lượt.

1. **Capture** — ném nguyên liệu thô vào inbox. Nhanh, cẩu thả cũng được. Diễn ra khi đang đọc dở.
2. **Process** — AI đọc mẩu thô, nhận diện loại nội dung, soạn thành item có cấu trúc kèm confidence.
3. **Review** — người dùng duyệt các item confidence thấp. Sửa, bỏ cái sai.
4. **Commit và project** — vào hub, rồi sinh projection ra Anki, Quizlet, Excel.

Ràng buộc thiết kế khác nhau giữa hai nhóm: bước 1 phải xong trong 3-5 giây, các bước sau được phép chậm và tỉ mỉ vì người dùng chủ động ngồi xuống làm.

### 4.3 Hai nguồn tín hiệu phân loại

Không dồn hết việc phân loại cho AI.

**Không cần AI:** hệ chữ (có kana hoặc kanji thì gần như chắc chắn tiếng Nhật, latin thì tiếng Anh), nguồn gốc (URL nào, file nào), thời điểm. Mạnh nhất là **context switch**: người dùng bật "đang luyện JLPT N1" một lần lúc bắt đầu buổi học, mọi item capture trong buổi đó nhận nhãn mặc định đó.

**Cần AI:** đây là từ vựng hay mẫu ngữ pháp, loại item nào, nghĩa là gì, ví dụ ra sao.

AI phải trả về confidence, không chỉ trả về nhãn. Đây là điều kiện để AD-11 hoạt động.

### 4.4 Wedge strategy

Không launch hub. Launch wedge.

Hub rỗng không có giá trị, và nếu dựng hub trước rồi tìm cách dùng thì kết quả là một database rỗng cộng một dự án bỏ dở. Ngược lại, P0 là capture từ vựng, hữu ích ngay từ ngày đầu khi dùng một mình, nhưng ghi vào schema chuẩn của hub từ dòng code đầu tiên. Sau vài tháng corpus tự tích tụ, và lúc đó tầng AI phân tích mới bật lên được.

Tài sản cộng dồn ở đây không phải nội dung mà là **hành vi học**. Nghĩa của một từ tiếng Nhật thì tra ở đâu cũng có. Thứ không ai có ngoài người dùng là: học cái này ngày nào, ôn mấy lần, quên bao nhiêu lần, bài nào fail ba lần rồi. Đó mới là dữ liệu để AI đưa ra lời khuyên, và là lý do của AD-12.

### 4.7 Highlight là kênh capture chính. Hai extractor, một pipeline

Workflow thật của người dùng không phải copy text mà là **highlight trong tài liệu rồi bấm một nút**.

Ranh giới kỹ thuật quyết định không phải "dùng app nào" mà là **PDF có text layer hay không**. Đọc annotation layer chỉ lấy được chữ khi bên dưới vùng highlight có text thật. Một trang sách scan, dù được highlight bằng Adobe hay bằng GoodNotes, đều chỉ cho ra một hình chữ nhật màu không kèm chữ, và bắt buộc phải dùng vision model.

| | PDF có text layer | Tài liệu dạng scan |
|---|---|---|
| Ví dụ | PDF từ vựng Riki, tài liệu digital | Sách N1 in giấy đã scan, trang GoodNotes |
| Cách lấy ra | PyMuPDF đọc annotation layer | Vision model đọc ảnh trang |
| Độ chính xác | Tuyệt đối, là text thật | Có thể sai hoặc bỏ sót |
| Chi phí | Không | Vài cent một trang |
| Auto-commit | Được | Không, luôn vào review queue (AD-22) |
| Phase | P0 | P0 |

Cả hai đường đều nằm ở P0 vì mỗi đường phủ một nguồn tài liệu mà đường kia không thay thế được. Sách đọc hiểu N1 là bản scan, không có text layer, nên nếu thiếu đường vision thì nguồn đó mất hoàn toàn.

Hai đường **hội tụ ngay sau bước đầu**: cả hai trả về danh sách chuỗi kèm câu chứa nó. Từ đó xuống dưới, lemmatization, tra nghĩa, tính confidence, review, sinh projection đều dùng chung một code path. Đây là lý do thêm đường vision ở P1 là việc nhỏ, không phải làm lại.

Cần nói rõ điều **không** làm ở cả hai phase: không xây pipeline computer vision tự dò vùng màu, cắt ảnh, chạy OCR rồi ghép lại. Vision model làm cả việc đọc chữ và nhận vùng highlight trong một lần gọi.

**Ba loại nguồn tài liệu, ba cách xử lý khác nhau**

| Nguồn | Việc thật là gì | Ghi chú |
|---|---|---|
| Bài đọc hiểu (văn xuôi) | Extraction. Cần AI để chia dạng gốc, tra nghĩa | Câu ví dụ lấy từ chính bài đọc, không để AI sinh |
| PDF từ vựng có cấu trúc (ví dụ Riki) | **Parsing**, không phải extraction | Trang đã có sẵn từ, furigana, nghĩa, collocation, câu ví dụ. Đưa cho AI trích xuất là vừa tốn tiền vừa có nguy cơ viết lại thứ vốn đã đúng |
| Ảnh chụp sách giấy bằng điện thoại | OCR trong điều kiện xấu (nghiêng, bóng, cong trang) | Khó hơn hẳn trang export phẳng. Vẫn nằm ngoài P0 |

Ranh giới cần phân biệt: ảnh **export từ GoodNotes** là trang phẳng, sạch, độ phân giải đều, nên vision model xử lý tốt và được đưa vào P0. Ảnh **chụp sách giấy bằng điện thoại** thì không, và vẫn nằm ở phase sau.

**Yêu cầu về schema phát sinh từ dữ liệu thật**

| Yêu cầu | Vì sao |
|---|---|
| Tách `surface_form` và `lemma` | Bài đọc chứa dạng chia như 突き動かされて, 感じとって. Tạo thẻ theo dạng chia thì thẻ vô dụng. Dùng SudachiPy hoặc fugashi, không cần AI |
| Lưu `source_sentence` | Câu chứa từ trong bài đọc là ví dụ tốt hơn bất cứ câu AI tự sinh, vì đó là ngữ cảnh người dùng đã thật sự gặp. Capture phải giữ cả câu, không chỉ giữ từ |
| Loại item nhiều hơn vocab và grammar | Dữ liệu thật có động từ, phó từ, danh từ ghép, thành ngữ, cụm cố định. 馬車馬のように phải lưu nguyên cụm, tách ra là mất nghĩa |
| Field `reading` (furigana) riêng | Cần cho cả thẻ Anki và cho việc tra cứu |

### 4.5 Điện thoại: capture-only client

Người dùng đọc nhiều trên điện thoại, và đúng lúc đó thì laptop không mở. Nếu điện thoại không capture được thì phần lớn nội dung gặp trên điện thoại sẽ mất, đúng vấn đề ở 1.2.

Phân chia vai trò theo thế mạnh của từng thiết bị:

| Thiết bị | Làm gì | Vì sao |
|---|---|---|
| Điện thoại | Chỉ capture. Ném vào inbox, không phân loại, không duyệt | Capture ngắn, rời rạc, xảy ra bất kỳ lúc nào. Không cần bàn phím |
| Laptop | Process, review, quản lý, sinh projection | Duyệt hàng loạt cần bàn phím và màn hình rộng |

Hệ quả: không phải viết app đầy đủ hai lần. Client điện thoại chỉ cần một chức năng duy nhất, và phải hoạt động được khi không có mạng (queue local, đẩy lên khi kết nối lại).

### 4.6 One-way door và two-way door

Dự án bắt đầu là tool cá nhân nhưng có mục tiêu dài hạn trở thành sản phẩm thương mại. Hai hướng này kéo về hai phía đối nghịch trên nhiều quyết định. Nguyên tắc xử lý: phân loại quyết định thành hai loại, one-way door thì suy nghĩ kỹ ngay bây giờ, two-way door thì quyết nhanh và sửa sau.

**One-way door, phải làm đúng ở P0:** schema dữ liệu (AD-16), ranh giới auth (AD-17), coupling với công cụ ngoài (AD-15), đo chi phí AI (AD-18), server-side thay vì desktop (AD-7).

**Two-way door, không bàn ở PRD:** SQLite hay Postgres (AD-5 đã xử lý), UI framework, cách bố cục, chọn model AI nào.

Năm dòng one-way door tốn thêm rất ít công ở P0 nhưng mở toàn bộ đường lên sản phẩm. Đây là chỗ duy nhất được phép "làm dư" so với nhu cầu cá nhân hiện tại.

Rủi ro đi kèm được ghi tại R-4.

---

## 5. Mô hình dữ liệu

### 5.1 Bốn loại item

| Loại | Nội dung tiêu biểu | Đích đến |
|---|---|---|
| RecallItem | Từ vựng, ngữ pháp, thuật ngữ AWS/FE | Anki + TSV cho Quizlet |
| QuizItem | Câu trắc nghiệm FE / IT Passport có giải thích | Anki + TSV cho Quizlet |
| NoteItem | Khái niệm system design, OOP | File markdown trong vault Obsidian |
| PracticeItem | Bài LeetCode, bài tập code | SQLite log + thẻ con trỏ trong Anki |

### 5.2 Schema chi tiết và quy ước đặt tên

Thuộc SRS, không thuộc PRD. PRD trả lời "làm cái gì và vì sao", SRS trả lời "làm thế nào". Cần bao gồm trong SRS: schema riêng cho từng loại item, schema khác nhau theo ngôn ngữ đối với RecallItem, quy ước đặt tên deck / tag / folder, và thiết kế repository layer theo AD-5.

---

## 6. Yêu cầu chức năng theo phase

Nguyên tắc chia phase: mỗi phase là một **vertical slice** chạy được từ đầu đến cuối, không phải một tầng kiến trúc. Không có phase nào là "làm xong database" hay "làm xong UI", vì những phase như vậy không dùng được và không cho phản hồi.

Mỗi phase có điều kiện ra rõ ràng. Chưa đạt điều kiện ra thì không sang phase sau, kể cả khi phase sau hấp dẫn hơn.

### P0 — Capture chạy được, một lĩnh vực duy nhất

Phạm vi hẹp nhất mà vẫn dùng thật được hằng ngày: **chỉ tiếng Nhật, chỉ RecallItem, chỉ một projection**.

**Chức năng**

| # | Chức năng | Ghi chú |
|---|---|---|
| F-01 | Đọc highlight từ PDF **có text layer** qua annotation layer | AD-21. Chính xác tuyệt đối, được auto-commit. Phục vụ cả PDF Riki và tài liệu digital khác |
| F-02 | Đọc highlight từ **tài liệu dạng scan** bằng vision model | AD-21, AD-22. Phục vụ sách đọc hiểu N1 và trang export từ GoodNotes. Luôn vào review queue |
| F-03 | Chỉ nhận highlight màu vàng, bỏ qua các màu khác | AD-23 |
| F-04 | Capture qua Telegram bot: nhận cả text và ảnh | AD-19. Ảnh export từ GoodNotes đi qua share sheet của iPad |
| F-05 | Capture từ laptop qua web UI: chọn file PDF, chọn ảnh, hoặc dán text | Nguồn ưu tiên 1 và 2 của người dùng |
| F-06 | Inbox lưu item thô kèm nguồn, trang, câu chứa nó, thời gian, context | AD-8. `source_sentence` là bắt buộc, xem 4.7 |
| F-07 | Context switch: đặt chế độ học hiện tại, gán nhãn mặc định cho item mới | AD-10 |
| F-08 | Lemmatization: tách `surface_form` và `lemma` bằng SudachiPy | Không dùng AI. Xem 4.7 |
| F-09 | Process: gọi AI để tra nghĩa, phân loại item, sinh confidence | AD-11. Kích hoạt khi mở app (AD-9) |
| F-10 | Auto-commit item confidence cao từ đường F-01. Đường F-02 luôn vào review queue | AD-11, AD-22 |
| F-11 | Review UI: xem, sửa, xác nhận, xóa item trong queue | Yêu cầu người dùng nêu ở khảo sát vòng 2 |
| F-12 | Sinh projection sang Anki qua AnkiConnect | Projection duy nhất có API ghi thật, đóng được vòng lặp học |
| F-13 | Sinh lại toàn bộ projection từ hub bằng một hành động | G-4. Guardrail cho AD-2 |

**Đánh đổi đã chấp nhận để giữ P0 ở hai extractor**

Chức năng parse entry từ vựng theo khoảng số thứ tự (ví dụ "lấy từ 643 đến 680 trong file Riki") bị đẩy sang P1. Lý do: PDF Riki có text layer nên vẫn dùng được đường F-01, người dùng chỉ phải highlight từng từ thay vì chọn khoảng. Bất tiện hơn nhưng không mất nguồn nào. Ngược lại, sách đọc hiểu dạng scan không có đường thay thế: thiếu vision là mất hoàn toàn nguồn đó.

**Nền tảng bắt buộc trong P0** (không phải tính năng, nhưng không được hoãn)

Schema đầy đủ theo AD-16 (`user_id` mọi bảng), bảng review history và bảng cost log theo AD-12 và AD-18, repository layer theo AD-5, interface cho review engine và note store theo AD-15, và toàn bộ là server-side code theo AD-7.

**Điều kiện ra khỏi P0**

Dùng thật 14 ngày liên tục, không mất item nào, và xóa deck Anki rồi sinh lại được đầy đủ (S-3).

### P1 — Mở rộng lĩnh vực và projection

Chỉ bắt đầu sau khi P0 đã sống được 14 ngày. Không mở rộng lĩnh vực khi capture còn chưa mượt.

| # | Chức năng |
|---|---|
| F-14 | Parse entry từ vựng có cấu trúc theo khoảng số thứ tự (ví dụ "643 đến 680" trong file Riki), lấy đủ mọi field sẵn có trên trang |
| F-15 | Hỗ trợ tiếng Anh và tiếng Trung, schema RecallItem riêng theo ngôn ngữ |
| F-16 | Hỗ trợ thuật ngữ chứng chỉ IT (AWS, FE, IT Passport) |
| F-17 | QuizItem: câu trắc nghiệm có đáp án và giải thích, cho FE và IT Passport |
| F-18 | Projection sang Quizlet: xuất file TSV, copy clipboard |
| F-19 | Projection sang Excel: xuất xlsx từ hub theo AD-4 |
| F-20 | Capture từ file PDF và Word, trích text thuần (không qua highlight) |

**Điều kiện ra khỏi P1:** cả ba ngôn ngữ và nhánh chứng chỉ IT đều đang được dùng thật, không chỉ chạy được.

### P2 — Hợp nhất dữ liệu cũ

Đây là phase làm hub thật sự trở thành hub. Trước phase này, Atlas chỉ chứa những gì học từ ngày cài đặt.

| # | Chức năng |
|---|---|
| F-21 | Importer từ Anki (đọc collection hoặc file apkg) |
| F-22 | Importer từ Quizlet (qua file export) |
| F-23 | Importer từ Obsidian và Notion |
| F-24 | Phát hiện và gộp trùng lặp sau khi import |
| F-25 | NoteItem và projection ghi markdown vào vault Obsidian |
| F-26 | Hỗ trợ nhánh system design và OOP (dạng NoteItem) |

**Điều kiện ra khỏi P2:** vượt qua phép thử S-1 và S-2 tại mục 2.3.

### P3 — Luyện tập và số liệu

| # | Chức năng |
|---|---|
| F-27 | PracticeItem: log các lần thử LeetCode, pattern, thời gian, số lần fail |
| F-28 | Thẻ con trỏ trong Anki cho PracticeItem và NoteItem: mặt sau chỉ chứa link, không chứa đáp án |
| F-29 | Đọc review history từ Anki về hub |
| F-30 | Dashboard: học gì trong tuần, mảng nào lâu không ôn, chi phí AI đã dùng |

Lý do F-28 không chứa đáp án: nhớ lời giải một bài LeetCode là phản tác dụng. Thẻ chỉ để nhắc "đến lúc làm lại bài này".

**Điều kiện ra khỏi P3:** dashboard trả lời được câu "tuần này tôi học gì" mà không cần mở công cụ nào khác.

### P4 — Tầng AI cố vấn

Chỉ khả thi khi corpus đã tích tụ, tức là không sớm hơn khoảng 3-6 tháng sau P0. Đây là chân trời 2 tại mục 2.4.

| # | Chức năng |
|---|---|
| F-31 | Phân tích điểm yếu dựa trên review history và practice log |
| F-32 | Sinh đề kiểm tra nhắm vào điểm yếu đã phát hiện |
| F-33 | Đề xuất thứ tự ôn và thứ tự học |
| F-34 | Capture từ ảnh **chụp sách giấy bằng điện thoại** (nghiêng, bóng, cong trang) |

### P5 — Sản phẩm hóa (có điều kiện)

Không phải phase đang lên kế hoạch. Chỉ mở khi thỏa điều kiện tại mục 2.4, chân trời 3: tác giả đã dùng thật hằng ngày ít nhất sáu tháng.

| # | Chức năng |
|---|---|
| F-35 | Auth và multi-tenant thật (nền đã có từ G-6) |
| F-36 | Deploy lên VPS (nền đã có từ G-10) |
| F-37 | PWA thay thế Telegram bot làm kênh capture điện thoại |
| F-38 | Review engine nội bộ, gỡ phụ thuộc cứng vào Anki (nền đã có từ G-7) |
| F-39 | Mô hình chi phí và định giá dựa trên số liệu từ G-9 |

### Ghi chú về khối lượng

Phần đắt nhất của P0 không phải AI mà là **review UI (F-11)**. Đây là chỗ dễ phình nhất, nên P0 nên làm bản thô nhất có thể dùng được: một bảng, sửa được inline, xác nhận hoặc xóa. Không phân trang, không filter, không bulk action, không kéo thả.

Phần rẻ hơn dự kiến là F-12, vì AnkiConnect là API HTTP local đơn giản.

---

## 7. Yêu cầu phi chức năng và ràng buộc môi trường

### 7.1 Môi trường vận hành

**Phạm vi P0: chỉ máy cá nhân.** PC công ty nằm ngoài P0, theo biện pháp giảm thiểu tại R-3. Giả định này được ghi rõ để sau này đọc lại không tưởng là bỏ sót.

Kể cả trong phạm vi máy cá nhân, hệ thống phải chịu được ba tình huống thiếu điều kiện. Nguyên tắc chung: **thiếu điều kiện thì dừng ở trạng thái an toàn và giữ nguyên item, không bao giờ mất item** (G-2).

| Tình huống | Hành vi yêu cầu |
|---|---|
| Anki không chạy hoặc AnkiConnect không phản hồi | Item vẫn commit vào hub bình thường. Projection được xếp vào hàng chờ và tự chạy lần sau. Không báo lỗi chặn người dùng |
| Không có mạng, hoặc gọi AI thất bại | Item nằm lại inbox ở trạng thái thô. Bước process thử lại lần mở app sau |
| Client điện thoại không kết nối được | Telegram giữ message hộ. Server lấy về khi mở lại. Cần xử lý offset của `getUpdates` đúng để không mất hoặc nhân đôi (chi tiết thuộc SRS) |

Mở rộng sang PC công ty, nếu IT xác nhận khả thi, chỉ là thêm một deployment nhờ AD-7. Nếu egress bị chặn thì môi trường đó chạy ở **chế độ capture-only**: nhận và lưu item thô, phần process và projection thực hiện trên máy cá nhân.

### 7.3 Hiệu năng và chi phí

Yêu cầu hiệu năng duy nhất đáng đặt ràng buộc là **thời gian capture dưới 5 giây** (G-1). Các bước còn lại chạy nền hoặc theo yêu cầu, không có người đứng chờ, nên không cần ngưỡng.

Về chi phí, PRD này **không đưa ra con số ước lượng**, có lý do. Q-1 (lưu lượng) chưa có câu trả lời, và mọi ước lượng lúc này sẽ là số bịa. Quan trọng hơn: AD-18 và G-9 yêu cầu đo token và chi phí cho từng lần gọi ngay từ P0, nên trong vòng vài ngày sau khi P0 chạy thật sẽ có số liệu thật. Ước lượng bây giờ vừa không cần thiết vừa kém chính xác hơn.

Điều đáng ghi nhận là **cấu trúc** của chi phí, vì nó ảnh hưởng tới thiết kế:

| Nguồn chi phí | Đặc điểm |
|---|---|
| Vision đọc trang scan (F-02) | Tính theo **trang**, không theo số từ. Một trang nhiều highlight rẻ hơn nhiều trang ít highlight |
| Tra nghĩa và phân loại (F-09) | Tính theo **item**. Nên gộp nhiều item vào một lần gọi thay vì gọi từng item |
| Đọc annotation PDF (F-01), lemmatization (F-08) | Không tốn gì, chạy local |

Hệ quả thiết kế: F-01 và F-08 nên gánh càng nhiều việc càng tốt, vì chúng miễn phí và chính xác hơn AI.

### 7.4 Quy trình phát triển: code do AI agent viết

Phần lớn code sẽ do AI agent viết, với CI/CD tự động. Điều này **làm tăng** yêu cầu về kỷ luật kiến trúc, không giảm.

Lý do: con người đọc AD-15 rồi hiểu tinh thần "đừng để Anki lọt vào lõi". Agent thì không. Một agent đang sửa bug sẽ import thẳng module Anki vào `core` nếu đó là đường ngắn nhất để test pass. Sau vài chục lần như vậy, các AD chỉ còn tồn tại trên giấy.

Hệ quả: mọi AD quan trọng phải trở thành **luật máy kiểm được**, chạy trong CI (AD-24).

| AD | Cách enforce |
|---|---|
| AD-5, AD-15 (ranh giới tầng) | `import-linter`: `core` không được import từ `extractors`, `projections`, `repo`, `web`. Vi phạm thì CI đỏ |
| AD-16 (`user_id` mọi bảng) | Test quét metadata ORM, bảng nào thiếu `user_id` thì fail |
| AD-18 (đo token) | Test kiểm mọi đường gọi AI đều ghi cost log |
| AD-2, G-4 (projection sinh lại được) | Integration test: tạo item, sinh projection, xóa, sinh lại, so sánh kết quả |
| AD-22 (đường vision không auto-commit) | Test kiểm item từ extractor vision luôn ở trạng thái chờ duyệt |

**Ràng buộc bổ sung**

- Test suite chạy dưới 2 phút. Agent làm việc theo vòng lặp sửa-chạy, test chậm thì agent chờ lâu hoặc bắt đầu bỏ qua test.
- Cửa chặn người merge là bắt buộc (AD-25). "Tự CI/CD" nghĩa là tự động từ merge tới deploy, không phải từ agent tới production.
- PRD và SRS là context đầu vào cho agent, không phải tài liệu lưu trữ. Phải cập nhật khi quyết định đổi, nếu không agent sẽ làm theo phiên bản cũ.

### 7.5 Hạ tầng triển khai (AWS, từ P5)

Nguyên tắc: **chọn service nhỏ nhất mà vẫn là AWS thật.** Một hệ thống phục vụ một người, xử lý vài chục item mỗi ngày, không cần EKS, microservices, hay RDS Multi-AZ.

| Nhu cầu | Chọn | Ghi chú |
|---|---|---|
| Chạy app | App Runner hoặc Lightsail container | Không dùng EKS. Không dùng Lambda vì cần tiến trình sống và cold start làm bước process khó chịu |
| DB | SQLite trên EBS volume | Chuyển sang RDS Postgres chỉ khi có multi-tenant thật (F-35) |
| Secrets | SSM Parameter Store | Miễn phí ở tier standard |
| Container registry | ECR | |

**Hai điểm phức tạp được xóa khi lên AWS**

- Telegram chuyển từ `getUpdates` polling sang **webhook**, vì server có URL công khai. Toàn bộ vấn đề offset tại 7.1 biến mất.
- Server chạy liên tục, nên hạn chế "laptop tắt thì điện thoại không truy cập được" biến mất. AD-14 có thể nới ra cho điện thoại duyệt được, nếu muốn.

### 7.2 Ràng buộc bảo mật và tuân thủ

- API key và bot token không được hardcode, không được nhập qua form của app. Chỉ đọc từ biến môi trường hoặc keychain của OS. File `.env` phải nằm trong `.gitignore`.
- Nội dung capture từ điện thoại đi qua hạ tầng Telegram (AD-19). Đây là lý do bổ sung cho non-goal "không nhận nội dung nghiệp vụ công ty".
- Không dùng bất kỳ kỹ thuật tự động chụp màn hình (PowerShell + .NET GDI, `System.Windows.Forms`). Đây là T1113 trong MITRE ATT&CK và sẽ bị Defender for Endpoint trên PC công ty ghi nhận, tạo việc cho SOC dù mục đích hoàn toàn lành tính.
- Không điều khiển `msedge.exe` / `chrome.exe` không tương tác từ dòng lệnh để hút nội dung trang.
- Nội dung nghiệp vụ của công ty không được đưa vào tool này (đây là tool học tập cá nhân, không phải kênh xử lý dữ liệu công ty).



---

## 8. Rủi ro và giả định

### R-1 — Hub trở thành nơi lộn xộn thứ tư (rủi ro nghiêm trọng nhất)

Mô hình hub chỉ hết phân mảnh khi dữ liệu cũ đang rải rác được kéo về. Một hub rỗng không có giá trị nào: nó chỉ thêm một app nữa vào danh sách các app đang giữ một phần kiến thức.

Biện pháp giảm thiểu:

- Phải có importer cho từng nguồn hiện có (Anki, Quizlet, Obsidian/Notion) trước khi hub được coi là dùng được.
- Định dạng lưu trữ mở để người dùng không bị giam, và để việc rời khỏi hệ thống này luôn khả thi.
- Mọi đầu ra sinh lại được, một chiều, để không tồn tại hai bản gốc.

### R-4 — Tham vọng thương mại làm hỏng P0

Thị trường này đã đông: Anki miễn phí với cộng đồng lớn, Quizlet có sẵn phân phối, RemNote và Obsidian chiếm phần PKM, và từ 2023 tới nay có hàng chục startup AI flashcard. Rủi ro không phải là "không cạnh tranh được", mà là **thiết kế P0 cho khách hàng tưởng tượng thay vì cho người dùng thật duy nhất đang có**.

Biện pháp giảm thiểu:

- Mục tiêu thương mại nằm ở Vision dài hạn, không nằm trong Goals của P0.
- P0 chỉ nhận thêm phần việc thương mại ở đúng năm one-way door tại 4.6, không hơn.
- Chiến lược là dogfooding: dùng thật trong sáu tháng. Nếu chính tác giả vẫn dùng sau sáu tháng thì đó là bằng chứng retention đầu tiên và mới đáng bàn chuyện sản phẩm.

### R-2 — Rủi ro scope

Đây là rủi ro có xác suất xảy ra cao nhất, vì nó **đã xảy ra hai lần** trong quá trình khảo sát: từ "pipeline trích xuất từ vựng cho Quizlet" thành "hệ quản lý học tập đa lĩnh vực", rồi thành "sản phẩm thương mại tiềm năng".

Nếu cố xây đủ ba primitive (RecallItem, NoteItem, PracticeItem) cùng lúc thì khối lượng tương đương viết lại Anki cộng Obsidian cộng một LeetCode tracker, và dự án sẽ bị bỏ dở.

Biện pháp giảm thiểu:

- Mục 2.2 Non-goals là danh sách từ chối, không phải danh sách ưu tiên thấp. Đề xuất trùng với danh sách đó bị từ chối mà không bàn lại.
- Mỗi phase có điều kiện ra. Không sang phase sau khi chưa đạt, kể cả khi phase sau hấp dẫn hơn.
- P0 chỉ phục vụ một primitive duy nhất (RecallItem) và một ngôn ngữ duy nhất.
- Vision dài hạn ở 2.4 không được dùng làm lý lẽ biện minh cho việc mở rộng scope ở P0.

### R-3 — Ràng buộc môi trường PC công ty

Ba dữ kiện chưa có (Q-2, Q-3, Q-5) đều liên quan tới PC công ty: quyền cài đặt, egress ra `api.anthropic.com`, và việc Anki có được cài không. Rủi ro là thiết kế cho hai môi trường rồi phát hiện một môi trường không chạy được, và phần công đó thành vô ích.

Biện pháp giảm thiểu: **giả định P0 chỉ chạy trên máy cá nhân.** PC công ty không nằm trong phạm vi P0. Quyết định này cho phép đi tiếp ngay mà không mất gì, vì nếu sau này IT xác nhận môi trường công ty khả thi thì việc mở rộng sang đó chỉ là thêm một deployment, không phải thay kiến trúc (AD-7 đã bảo đảm điều này).

Ràng buộc EDR tại 7.2 vẫn giữ nguyên hiệu lực vô điều kiện, không phụ thuộc câu trả lời của IT, vì nó là ràng buộc về loại kỹ thuật được dùng chứ không phải về môi trường.

---

## 9. Câu hỏi mở cần chốt

| # | Câu hỏi | Ảnh hưởng đến | Trạng thái |
|---|---|---|---|
| Q-1 | Lưu lượng thực tế: bao nhiêu lần capture mỗi tuần? | Ước tính chi phí API | Không cần trả lời trước P0. AD-18 sẽ đo số thật, xem 7.3 |
| Q-2 | Trên PC công ty, có quyền cài Python và thư viện không? | Phạm vi mở rộng sau P0 | Chưa trả lời. **Không còn chặn**: P0 chỉ chạy máy cá nhân, xem R-3 |
| Q-3 | Egress từ PC công ty ra `api.anthropic.com` có bị proxy hoặc chặn không? | Nếu bị chặn, PC công ty chỉ chạy chế độ capture-only, xem 7.1 | Chưa trả lời. **Không còn chặn** P0 |
| Q-4 | Vault Obsidian hiện đang đồng bộ bằng gì (Obsidian Sync / OneDrive / Git)? | Ảnh hưởng P2 (F-25) | Chưa trả lời. Không chặn P0 |
| Q-5 | Có dùng Anki trên PC công ty không, hay chỉ máy cá nhân? | Chế độ degrade ở 7.1 | Chưa trả lời. **Không còn chặn** P0 |
| Q-6 | Dữ liệu cũ đang rải rác ở đâu và khoảng bao nhiêu (số deck Anki, số set Quizlet, số note Obsidian/Notion)? | Ảnh hưởng P2 (F-21 đến F-24) | Chưa trả lời. Không chặn P0 |
| Q-7 | Ưu tiên P0: kéo dữ liệu cũ về hub, hay capture cái mới từ giờ? | Định hình toàn bộ phase plan ở mục 6 | **Đã chốt: capture cái mới trước, theo wedge strategy ở 4.4. Importer đẩy về phase sau** |

---

## Phụ lục A — Kết quả khảo sát yêu cầu

Ba vòng khảo sát, kết quả nguyên văn:

**Vòng 1**

- Ngôn ngữ đang học: nhiều thứ tiếng cùng lúc
- Đích đến của thẻ: cả Quizlet và Anki
- Nguồn bài đọc: tất cả bốn (text copy được, PDF/Word, ảnh chụp sách giấy, trang web/app online)

**Vòng 2**

- Ưu tiên nguồn đầu vào: (1) text bôi đen, (2) PDF/Word, (3) trang web, (4) ảnh chụp sách giấy
- Mức độ tự động hóa mong muốn: cần giao diện để xem lại và sửa thẻ
- Môi trường: cả máy công ty và máy cá nhân

**Vòng 3**

- Ưu tiên nhánh nội dung: (1) ngoại ngữ, (2) chứng chỉ IT, (3) LeetCode/thuật toán, (4) system design/OOP
- Năng lực mong muốn cho nội dung không phải flashcard: cả bốn (nhắc ôn lại, theo dõi tiến độ, sinh câu hỏi tự kiểm tra, lưu note có tổ chức)
- Công cụ đang dùng: Anki, Quizlet, Obsidian/Notion

**Vòng 4 — sau khi xem tài liệu thật**

- Cách highlight: cả app đọc PDF và GoodNotes trên iPad, tần suất xấp xỉ nhau
- Phát hiện quan trọng: sách đọc hiểu N1 là **bản scan, không có text layer**, nên bắt buộc dùng vision. PDF Riki thì có text layer
- Workflow thật là highlight rồi bấm một nút, không phải copy text
- Bổ sung yêu cầu: dùng được trên điện thoại, và có thể thành sản phẩm thương mại nếu phát triển tốt

**Mẫu tài liệu thật đã dùng để rút ra schema**

1. Trang 練習19 sách luyện đọc hiểu N1 (指示語を問う), bản scan, highlight vàng bằng stylus
2. Trang PDF từ vựng Riki N1 文字語彙, số 643-646, born-digital, đã có sẵn từ / furigana / nghĩa Việt / 意味 Nhật / collocation / năm ra đề / câu ví dụ kèm dịch

## Phụ lục B — Ghi chú về scope

Yêu cầu ban đầu là một pipeline trích xuất từ vựng cho Quizlet. Yêu cầu sau khi khảo sát là một hệ sinh thái quản lý học tập đa lĩnh vực. Đây là hai sản phẩm khác nhau về bản chất, không phải một phiên bản lớn hơn của cái kia.

Rủi ro chính của dự án không phải rủi ro kỹ thuật mà là **rủi ro scope**: nếu cố xây đủ ba primitive (thẻ SRS, note, log luyện tập) cùng lúc thì khối lượng tương đương viết lại Anki cộng Obsidian cộng một LeetCode tracker, và dự án sẽ bị bỏ dở. Toàn bộ phần 6 phải được viết với ràng buộc rằng P0 chỉ phục vụ một primitive duy nhất.
