# Atlas — SRS cho P0

| | |
|---|---|
| Trạng thái | Draft để review |
| Phiên bản | 0.1 |
| Ngày | 2026-08-28 |
| Phạm vi | F-01 đến F-13 của PRD v1.0 |
| Tài liệu gốc | `PRD.md` v1.0 |

Tài liệu này chỉ đặc tả P0. Mọi tham chiếu dạng `AD-n`, `G-n`, `F-n`, `S-n`, `R-n` trỏ về PRD.

---

## 1. Phạm vi và tiền đề

### 1.1 Trong phạm vi

Chỉ **tiếng Nhật**, chỉ **RecallItem**, chỉ **một projection (Anki)**, chỉ chạy trên **máy cá nhân**.

| F | Chức năng |
|---|---|
| F-01 | Đọc highlight từ PDF có text layer |
| F-02 | Đọc highlight từ tài liệu dạng scan bằng vision model |
| F-03 | Chỉ nhận highlight màu vàng |
| F-04 | Capture qua Telegram bot (text và ảnh) |
| F-05 | Capture qua web UI (file PDF, ảnh, dán text) |
| F-06 | Inbox lưu item thô kèm ngữ cảnh |
| F-07 | Context switch |
| F-08 | Lemmatization bằng SudachiPy |
| F-09 | Enrichment bằng AI, sinh confidence |
| F-10 | Auto-commit theo confidence |
| F-11 | Review UI |
| F-12 | Projection sang Anki |
| F-13 | Sinh lại toàn bộ projection |

### 1.2 Ngoài phạm vi P0

Browser extension (chuyển P1, nguồn web dùng clipboard tạm), parse Riki theo khoảng số (P1), mọi ngôn ngữ khác tiếng Nhật, NoteItem, QuizItem, PracticeItem, projection Quizlet và Excel, importer, dashboard, deploy AWS, auth thật.

### 1.3 Tiền đề đã chốt

| Quyết định | Giá trị |
|---|---|
| Backend | Python 3.12, FastAPI, uvicorn |
| Frontend | HTMX + Jinja2 + Tailwind, server render, không build step |
| ORM | SQLAlchemy 2.0 + Alembic |
| DB | SQLite (AD-4) |
| Lemmatization | SudachiPy + SudachiDict-full |
| PDF | PyMuPDF |
| Vision và enrichment | Anthropic SDK |
| Telegram | python-telegram-bot, chế độ polling |
| Package manager | uv |
| Đóng gói | Docker từ P0, dù P0 chạy local |
| Anki note type | Atlas tự tạo, xem mục 8 |

---

## 2. Kiến trúc và ranh giới tầng

### 2.1 Sơ đồ module

```
atlas/
  core/            # domain model + hợp đồng. Không import từ tầng nào khác
    models.py      # SQLAlchemy models
    schemas.py     # Pydantic: hợp đồng với AI và với web
    enums.py       # ItemStatus, ItemType, ExtractorName
    ports.py       # Protocol: HighlightExtractor, ReviewEngine, NoteStore
  repo/            # AD-5. Chỗ duy nhất biết về SQL
    base.py
    items.py
    occurrences.py
    contexts.py
    ai_calls.py
    projections.py
  extractors/      # AD-21
    pdf_annot.py   # F-01
    vision.py      # F-02
    plain_text.py  # F-05 dán text
  enrich/
    lemmatize.py   # F-08, SudachiPy, không gọi AI
    ai_client.py   # F-09, gọi Claude, ghi cost log (AD-18)
    pipeline.py    # điều phối, quyết định trạng thái (AD-11, AD-22)
  projections/     # AD-15
    anki.py        # F-12, F-13
  capture/
    telegram_bot.py # F-04
    watch_folder.py # F-05 thư mục canh
  web/
    routes/
    templates/
    static/
  migrations/      # Alembic
  config.py
tests/
```

### 2.2 Luật import, enforce bằng máy (AD-24)

| Module | Được import từ |
|---|---|
| `core` | Không gì trong `atlas` ngoài chính `core` |
| `repo` | `core` |
| `extractors` | `core` |
| `enrich` | `core`, `repo` |
| `projections` | `core`, `repo` |
| `capture` | `core`, `repo` |
| `web` | tất cả |

Enforce bằng `import-linter`, cấu hình trong `pyproject.toml`, chạy trong CI. Vi phạm thì CI đỏ.

Lý do `core` không được import gì: đó là cách duy nhất bảo đảm AD-15 không bị mài mòn dần khi agent viết code. Nếu có ngày `core/models.py` cần `from atlas.projections.anki import ...` thì kiến trúc đã sai, không phải cần nới luật.

---

## 3. Mô hình dữ liệu

### 3.1 Quyết định quan trọng nhất: item và occurrence tách nhau

Một từ có thể gặp nhiều lần ở nhiều nguồn. Nếu mỗi lần capture tạo một item mới thì hub đầy bản trùng. Nếu bỏ lần capture thứ hai thì mất thông tin "từ này gặp lại lần thứ ba".

Nên tách hai bảng:

- `items` — bản gốc duy nhất của một từ, khóa theo `(user_id, language, lemma)`
- `occurrences` — mỗi lần capture là một dòng, kèm câu chứa nó và nguồn

Lợi ích phụ đáng kể: số lần occurrence là tín hiệu tần suất thật. Một từ gặp bốn lần trong hai tuần quan trọng hơn từ gặp một lần, và đây là dữ liệu tầng AI ở P4 sẽ dùng.

### 3.2 Bảng

**users** — tồn tại từ P0 dù chỉ một người dùng (AD-16)

| Cột | Kiểu | Ghi chú |
|---|---|---|
| id | TEXT PK | UUID |
| display_name | TEXT | |
| created_at | TIMESTAMP | |

**contexts** — F-07, AD-10

| Cột | Kiểu | Ghi chú |
|---|---|---|
| id | TEXT PK | |
| user_id | TEXT FK | |
| label | TEXT | ví dụ `JLPT N1` |
| language | TEXT | `ja` |
| deck_suffix | TEXT | ví dụ `N1`, dùng để dựng tên deck |
| is_active | BOOLEAN | tối đa một context active mỗi user |
| created_at | TIMESTAMP | |

**capture_batches** — một lần capture là một batch

| Cột | Kiểu | Ghi chú |
|---|---|---|
| id | TEXT PK | |
| user_id | TEXT FK | |
| context_id | TEXT FK NULL | context đang active lúc capture |
| channel | TEXT | `telegram` / `web_upload` / `watch_folder` / `web_paste` |
| extractor | TEXT | `pdf_annot` / `vision` / `plain_text` |
| source_name | TEXT | tên file hoặc nhãn |
| source_hash | TEXT | SHA256 của file, để phát hiện capture lại cùng file |
| page_count | INT NULL | |
| created_at | TIMESTAMP | |

**raw_spans** — kết quả thô của extractor, trước khi enrich

| Cột | Kiểu | Ghi chú |
|---|---|---|
| id | TEXT PK | |
| batch_id | TEXT FK | |
| surface_form | TEXT | chuỗi đúng như trong tài liệu |
| source_sentence | TEXT NULL | câu chứa nó (AD-4.7) |
| page | INT NULL | |
| needs_review | BOOLEAN | extractor đặt. Vision luôn `true` (AD-22) |
| status | TEXT | `pending` / `enriched` / `failed` / `discarded` |
| error | TEXT NULL | |
| created_at | TIMESTAMP | |

**items** — bản gốc trong hub

| Cột | Kiểu | Ghi chú |
|---|---|---|
| id | TEXT PK | |
| user_id | TEXT FK | AD-16 |
| language | TEXT | `ja` |
| lemma | TEXT | dạng gốc, từ SudachiPy hoặc AI |
| reading | TEXT | furigana |
| meaning | TEXT | nghĩa tiếng Việt |
| part_of_speech | TEXT | |
| item_type | TEXT | `vocab` / `grammar` / `idiom` / `set_phrase` / `compound` |
| confidence | REAL | 0.0 đến 1.0 |
| status | TEXT | xem 3.3 |
| is_dictionary_entry | BOOLEAN | `false` với từ ghép tự tạo như 主導的原理 |
| ai_note | TEXT NULL | ghi chú của AI khi không chắc |
| created_at | TIMESTAMP | |
| committed_at | TIMESTAMP NULL | |
| updated_at | TIMESTAMP | |

Ràng buộc: `UNIQUE (user_id, language, lemma)`.

**occurrences**

| Cột | Kiểu | Ghi chú |
|---|---|---|
| id | TEXT PK | |
| item_id | TEXT FK | |
| raw_span_id | TEXT FK | |
| batch_id | TEXT FK | |
| context_id | TEXT FK NULL | |
| surface_form | TEXT | dạng chia gặp thực tế, ví dụ 突き動かされて |
| source_sentence | TEXT NULL | |
| page | INT NULL | |
| captured_at | TIMESTAMP | |

**projections** — dấu vết của mỗi bản chiếu (AD-2)

| Cột | Kiểu | Ghi chú |
|---|---|---|
| id | TEXT PK | |
| item_id | TEXT FK | |
| target | TEXT | `anki` ở P0 |
| external_id | TEXT NULL | note id của Anki |
| deck | TEXT | tên deck đã ghi vào |
| content_hash | TEXT | hash nội dung đã đẩy, để biết cần update hay không |
| synced_at | TIMESTAMP NULL | |
| last_error | TEXT NULL | |

Ràng buộc: `UNIQUE (item_id, target)`.

**ai_calls** — AD-18, G-9

| Cột | Kiểu | Ghi chú |
|---|---|---|
| id | TEXT PK | |
| user_id | TEXT FK | |
| batch_id | TEXT FK NULL | |
| purpose | TEXT | `vision_extract` / `enrich` |
| model | TEXT | |
| input_tokens | INT | |
| output_tokens | INT | |
| cost_usd | REAL | |
| latency_ms | INT | |
| ok | BOOLEAN | |
| created_at | TIMESTAMP | |

**review_logs** — AD-12, G-8

| Cột | Kiểu | Ghi chú |
|---|---|---|
| id | TEXT PK | |
| item_id | TEXT FK | |
| source | TEXT | `anki` |
| reviewed_at | TIMESTAMP | |
| ease | INT NULL | |
| interval_days | INT NULL | |
| was_correct | BOOLEAN NULL | |

Bảng này **được tạo ở P0 nhưng chưa có dữ liệu**, vì việc đọc review history từ Anki về là F-29 ở P3. Tạo sớm là có ý thức: AD-12 yêu cầu schema đỡ được tầng AI, và thêm bảng sau thì phải migrate, còn tạo trước thì không tốn gì.

### 3.3 Máy trạng thái của item

```
raw_span.pending
      │  enrich thành công
      ▼
   item.pending_review ──approve──► item.committed ──project──► item.projected
      │                                   ▲
      └──reject──► item.rejected          │
                                          │
   item.auto_committed ───────────────────┘
```

Luật chuyển trạng thái:

| Từ | Đến | Điều kiện |
|---|---|---|
| `pending_review` | `committed` | Người dùng approve trong Review UI |
| `pending_review` | `rejected` | Người dùng reject |
| (mới tạo) | `committed` | Auto-commit, xem 6.3 |
| `committed` | `projected` | Đẩy sang Anki thành công |
| `projected` | `committed` | Xóa deck Anki, chuẩn bị sinh lại (F-13) |

Item không bao giờ bị xóa khỏi DB. `rejected` là trạng thái, không phải delete. Lý do: G-2 yêu cầu không mất item, và một từ bị reject hôm nay có thể capture lại tháng sau, lúc đó cần biết là đã từng bị bỏ.

---

## 4. Hợp đồng giữa các tầng

Định nghĩa trong `core/ports.py` bằng `typing.Protocol`. Không dùng abstract base class, để implementation không phải import ngược.

### 4.1 HighlightExtractor (AD-21)

```python
class CaptureSource(BaseModel):
    channel: str
    path: Path | None
    text: str | None
    mime: str | None
    source_name: str
    source_hash: str

class RawSpan(BaseModel):
    surface_form: str
    source_sentence: str | None
    page: int | None
    needs_review: bool

class HighlightExtractor(Protocol):
    name: str
    def supports(self, src: CaptureSource) -> bool: ...
    def extract(self, src: CaptureSource) -> list[RawSpan]: ...
```

Ba implementation ở P0:

| Implementation | supports | needs_review |
|---|---|---|
| `PdfAnnotationExtractor` | mime PDF **và** trang có text layer | `False` |
| `VisionExtractor` | mime ảnh, hoặc PDF không có text layer | `True` (AD-22) |
| `PlainTextExtractor` | có `text` | `False` |

Cách xác định PDF có text layer: mở bằng PyMuPDF, lấy `page.get_text()` của các trang có annotation. Nếu chuỗi rỗng hoặc chỉ khoảng trắng thì coi là scan và chuyển sang `VisionExtractor`. Đây là điểm phân nhánh tại 4.7 của PRD, và nó phải tự động, không hỏi người dùng.

### 4.2 ReviewEngine (AD-15)

```python
class Card(BaseModel):
    atlas_id: str
    deck: str
    fields: dict[str, str]
    tags: list[str]

class ProjectionResult(BaseModel):
    atlas_id: str
    external_id: str | None
    ok: bool
    error: str | None

class ReviewEngine(Protocol):
    name: str
    def health(self) -> bool: ...
    def upsert(self, cards: list[Card]) -> list[ProjectionResult]: ...
    def delete_by_atlas_ids(self, atlas_ids: list[str]) -> int: ...
```

`AnkiReviewEngine` là implementation duy nhất ở P0. Không nơi nào ngoài `projections/anki.py` được biết chữ "Anki" hay "AnkiConnect".

### 4.3 Repository (AD-5)

Mọi truy vấn SQL nằm trong `repo/`. Tầng khác nhận và trả về Pydantic hoặc model, không nhận `Session`. Một `UnitOfWork` bọc transaction, dùng ở `enrich/pipeline.py` và các route.

---

## 5. Luồng capture (F-01 đến F-07)

### 5.1 Ba kênh vào

| Kênh | Cách hoạt động |
|---|---|
| Web upload | Người dùng kéo file PDF hoặc ảnh vào trang, hoặc dán text |
| Thư mục canh | `watch_folder.py` theo dõi một thư mục cấu hình được. File mới hoặc `mtime` đổi thì tạo batch. Nhờ vậy chỉ cần Ctrl+S trong app đọc PDF là xong, không phải mở Atlas |
| Telegram | Polling `getUpdates`, nhận text và ảnh |

### 5.2 Chống capture lại cùng nội dung

`capture_batches.source_hash` là SHA256 của file. Khi highlight thêm rồi lưu lại, hash đổi nên tạo batch mới, và các span đã có sẽ trùng lemma nên gộp vào item cũ thành occurrence mới thay vì tạo item trùng. Nghĩa là **capture lại cùng file nhiều lần là an toàn**, không sinh rác.

### 5.3 Lọc màu vàng (F-03)

PyMuPDF trả `annot.colors["stroke"]` dạng RGB 0.0 đến 1.0. Coi là vàng khi `r > 0.8 and g > 0.7 and b < 0.5`. Ngưỡng này là tham số cấu hình, không hardcode, vì mỗi app tô một sắc vàng khác nhau.

Với đường vision, việc lọc màu nằm trong prompt, xem 7.2.

### 5.4 Bảo mật Telegram

Bot là công khai, ai tìm được cũng gửi được. **Bắt buộc whitelist `chat_id`.** Message từ `chat_id` không nằm trong `TELEGRAM_ALLOWED_CHAT_IDS` bị bỏ im lặng, có ghi log, không trả lời. Không trả lời là có chủ ý: trả lời "bạn không có quyền" là xác nhận bot tồn tại.

Xử lý offset: lưu `last_update_id` vào DB, không vào bộ nhớ. Gọi `getUpdates(offset=last+1)`, chỉ ghi `last_update_id` **sau khi** đã commit batch. Nếu crash giữa đường thì lần sau lấy lại cùng update, và `source_hash` cùng ràng buộc unique lemma bảo đảm không nhân đôi. Ưu tiên at-least-once cộng idempotent hơn là exactly-once.

---

## 6. Luồng xử lý (F-08 đến F-10)

Kích hoạt khi mở app (AD-9), và có nút chạy tay. Không dùng cron hay scheduled task.

### 6.1 Lemmatization trước, AI sau (F-08)

`SudachiPy` chạy trước, ở mode C (đơn vị dài nhất), cho ra `lemma` và `reading` và `part_of_speech`. Chạy local, miễn phí, chính xác hơn AI ở đúng việc này.

Nếu SudachiPy tách một span thành nhiều morpheme (ví dụ 馬車馬のように), giữ nguyên span làm một đơn vị và đánh dấu `item_type` là ứng viên `idiom` hoặc `set_phrase`, để AI xác nhận ở bước sau. Không tự tách thành từng từ, vì tách 馬車馬のように ra là mất nghĩa.

### 6.2 Enrichment (F-09)

Gộp nhiều span vào **một** lần gọi AI, tối đa 25 span mỗi lần. Lý do ở 7.3 của PRD: chi phí tính theo item, nên gọi theo lô rẻ hơn gọi từng cái.

Đầu vào cho AI: `surface_form`, `lemma`, `reading` và `part_of_speech` từ SudachiPy, `source_sentence`. Việc đưa kết quả SudachiPy vào prompt là có chủ ý: nó neo AI vào dạng gốc đúng thay vì để AI tự đoán.

Đầu ra: xem hợp đồng ở 7.1.

### 6.3 Quyết định trạng thái (AD-11, AD-22)

Item vào `committed` (auto-commit) khi **tất cả** các điều kiện sau đúng:

1. `raw_span.needs_review` là `False`
2. `confidence >= AUTO_COMMIT_THRESHOLD` (mặc định `0.85`, cấu hình được)
3. `is_dictionary_entry` là `True`
4. Cả `reading`, `meaning`, `part_of_speech` đều không rỗng

Ngược lại vào `pending_review`.

Hệ quả thực tế theo dữ liệu mẫu đã xem: từ vựng thường trong PDF Riki gần như luôn auto-commit; từ từ sách scan luôn vào review vì điều kiện 1; từ ghép tự tạo như 主導的原理 vào review vì điều kiện 3.

Ngưỡng `0.85` là con số khởi điểm, không phải kết quả đo. Sau hai tuần dùng thật nên xem lại: nếu review queue gần như rỗng thì hạ, nếu phải sửa nhiều item đã auto-commit thì nâng.

---

## 7. Hợp đồng với AI

Nguyên tắc: mọi output của AI đi qua Pydantic. Không parse chuỗi bằng regex. Sai format thì fail sớm và ghi log, không để dữ liệu rác vào hub.

### 7.1 Enrichment

```python
class EnrichedTerm(BaseModel):
    surface_form: str
    lemma: str
    reading: str
    meaning: str            # tiếng Việt, ngắn gọn
    part_of_speech: str
    item_type: Literal["vocab", "grammar", "idiom", "set_phrase", "compound"]
    is_dictionary_entry: bool
    confidence: float = Field(ge=0.0, le=1.0)
    note: str | None = None

class EnrichResponse(BaseModel):
    terms: list[EnrichedTerm]
```

Yêu cầu về prompt, không phải nguyên văn prompt:

- Nêu rõ `lemma` và `reading` từ SudachiPy là tham chiếu, chỉ sửa khi chắc chắn SudachiPy sai, và khi sửa thì phải giải thích trong `note`.
- `is_dictionary_entry` là `false` khi cụm không tồn tại như một mục từ điển độc lập (từ ghép tác giả tự tạo, cụm mô tả).
- `confidence` phản ánh độ chắc của **nghĩa**, không phải độ chắc của việc đọc chữ.
- Không sinh câu ví dụ. Câu ví dụ lấy từ `occurrences.source_sentence`, theo 4.7 của PRD.
- Phải trả về đúng số phần tử bằng số span đầu vào, cùng thứ tự.

### 7.2 Vision extraction

```python
class VisionSpan(BaseModel):
    surface_form: str
    source_sentence: str | None
    highlight_color: Literal["yellow", "other"]

class VisionResponse(BaseModel):
    spans: list[VisionSpan]
```

Yêu cầu về prompt:

- Chỉ trả về nội dung được tô **vàng**. Các màu khác, vòng khoanh, gạch chân đều bỏ qua (AD-23).
- Highlight có thể bị cắt qua cuối dòng. Phải ghép lại thành một cụm liền, không trả về hai mảnh.
- Highlight có thể phủ thiếu ký tự đầu hoặc cuối của từ. Mở rộng ra ranh giới từ tự nhiên.
- `source_sentence` là câu đầy đủ chứa cụm đó, lấy từ trang.
- Không dịch, không giải thích. Chỉ trích chữ.

Ba yêu cầu ở giữa xuất phát từ lỗi quan sát được trên tài liệu mẫu thật: ボランタリーな活動 bị chia hai dòng, và 突き動かされて có phần đầu nằm sát mép highlight.

Toàn bộ output của đường này có `needs_review=True`, nên lỗi còn lại được người dùng bắt ở Review UI.

### 7.3 Ghi cost (AD-18)

Mọi lần gọi AI, kể cả khi thất bại, ghi một dòng `ai_calls`. Việc này thực hiện trong `ai_client.py` bằng một decorator hoặc context manager, để không nơi nào gọi AI mà quên ghi. Có fitness function kiểm điều này, xem 11.2.

---

## 8. Projection sang Anki (F-12, F-13)

### 8.1 Note type

Atlas tự tạo note type khi chạy lần đầu, không dùng Basic.

Tên: `Atlas JA Vocab`

| Field | Nội dung |
|---|---|
| `AtlasID` | `items.id`. **Field quan trọng nhất** |
| `Term` | `lemma` |
| `Reading` | `reading` |
| `Meaning` | `meaning` |
| `PartOfSpeech` | `part_of_speech` |
| `SourceSentence` | `source_sentence` của occurrence gần nhất |
| `SourceRef` | tên file và số trang |

`AtlasID` là điều kiện để G-4 và phép thử S-3 thực hiện được: nó cho phép Atlas tìm lại thẻ do mình sinh ra, cập nhật thay vì tạo trùng, và xóa sạch rồi sinh lại. Không có field này thì mỗi lần chạy lại sẽ nhân đôi thẻ.

Card template: mặt trước `Term`, mặt sau `Reading`, `Meaning`, `PartOfSpeech`, rồi `SourceSentence` in nhỏ hơn. `AtlasID` không hiển thị.

### 8.2 Tên deck

`Atlas::JA::{context.deck_suffix}`, ví dụ `Atlas::JA::N1`.

Prefix `Atlas::` là bắt buộc: nó bảo đảm F-13 chỉ xóa những gì Atlas quản lý, không bao giờ chạm vào deck người dùng tự tạo.

### 8.3 Tag

`atlas`, `atlas::{item_type}`, `atlas::ctx::{deck_suffix}`.

### 8.4 Upsert

1. Tính `content_hash` từ các field sẽ ghi.
2. Nếu `projections` chưa có dòng cho `(item_id, 'anki')` thì `addNote`, lưu `external_id`.
3. Nếu đã có và `content_hash` khác thì `updateNoteFields`.
4. Nếu đã có và hash giống thì bỏ qua, không gọi Anki.

Bước 4 quan trọng vì F-13 sẽ chạy lại toàn bộ, và không có nó thì mỗi lần rebuild sẽ gọi Anki hàng nghìn lần vô ích.

### 8.5 Rebuild (F-13)

Một hành động, thực hiện đúng phép thử S-3:

1. `findNotes` với query `note:"Atlas JA Vocab"`, thu `AtlasID` hiện có.
2. Xóa những note có `AtlasID` không còn tồn tại hoặc item đã `rejected`.
3. Upsert toàn bộ item ở trạng thái `committed` hoặc `projected`.
4. Báo cáo: đã thêm bao nhiêu, cập nhật bao nhiêu, xóa bao nhiêu.

Rebuild phải chạy được khi deck trống hoàn toàn. Đó là tình huống UC-5.

---

## 9. Web UI (F-11)

Server render HTML, HTMX cho tương tác cục bộ. Không SPA, không build step.

### 9.1 Trang

| Đường dẫn | Nội dung |
|---|---|
| `GET /` | Dashboard tối giản: số item chờ duyệt, số batch chưa xử lý, context đang active, nút Process, nút Rebuild |
| `GET /review` | Bảng review queue |
| `GET /items` | Danh sách item đã committed, có tìm kiếm |
| `GET /contexts` | Quản lý context |

### 9.2 Review queue

Một bảng, mỗi dòng một item ở `pending_review`, cột: `surface_form`, `lemma`, `reading`, `meaning`, `item_type`, `confidence`, câu nguồn.

Yêu cầu tương tác:

- Sửa inline mọi field text, `PATCH /items/{id}` trả về fragment của đúng dòng đó.
- Nút approve và reject trên từng dòng, `hx-swap` xóa dòng khỏi bảng.
- Câu nguồn hiển thị đầy đủ, có tô đậm phần `surface_form` trong câu. Đây là thứ giúp duyệt nhanh: nhìn từ trong ngữ cảnh nhanh hơn đọc nghĩa.
- Sắp xếp mặc định theo `confidence` tăng dần, để thứ đáng nghi nhất lên đầu.

Không làm ở P0: phân trang, filter, bulk action, kéo thả, phím tắt. Theo ghi chú khối lượng ở mục 6 của PRD, đây là chỗ dễ phình nhất.

### 9.3 API

| Method | Đường dẫn | Trả về |
|---|---|---|
| POST | `/capture/upload` | fragment trạng thái |
| POST | `/capture/paste` | fragment |
| POST | `/process/run` | fragment kết quả |
| PATCH | `/items/{id}` | fragment dòng |
| POST | `/items/{id}/approve` | rỗng, HTMX xóa dòng |
| POST | `/items/{id}/reject` | rỗng |
| POST | `/projections/rebuild` | fragment báo cáo |
| POST | `/contexts/{id}/activate` | fragment |
| GET | `/healthz` | JSON |

Các route trả HTML fragment, nhưng logic nằm ở tầng dưới, nên thêm một tập route JSON ở P5 khi cần SPA là việc thêm chứ không phải sửa.

---

## 10. Cấu hình và secrets

Đọc từ biến môi trường qua `pydantic-settings`. File `.env` cho local, có trong `.gitignore`.

| Biến | Mặc định | Ghi chú |
|---|---|---|
| `ANTHROPIC_API_KEY` | không có | Bắt buộc |
| `TELEGRAM_BOT_TOKEN` | không có | Bắt buộc |
| `TELEGRAM_ALLOWED_CHAT_IDS` | không có | Bắt buộc, xem 5.4 |
| `ATLAS_DB_PATH` | `./data/atlas.db` | |
| `ATLAS_WATCH_FOLDER` | `./data/inbox` | |
| `ANKI_CONNECT_URL` | `http://127.0.0.1:8765` | |
| `AUTO_COMMIT_THRESHOLD` | `0.85` | Xem 6.3 |
| `ENRICH_BATCH_SIZE` | `25` | |
| `YELLOW_RGB_BOUNDS` | `0.8,0.7,0.5` | Xem 5.3 |
| `MODEL_ENRICH` | model text | |
| `MODEL_VISION` | model vision | |

Tuyệt đối không: hardcode key trong code, nhập key qua form của app, hay commit `.env`. Theo 7.2 của PRD.

---

## 11. Xử lý lỗi và test

### 11.1 Degrade (7.1 của PRD)

Nguyên tắc: thiếu điều kiện thì dừng ở trạng thái an toàn, giữ nguyên item, không bao giờ mất (G-2).

| Tình huống | Hành vi |
|---|---|
| AnkiConnect không phản hồi | Item vẫn ở `committed`. `projections.last_error` được ghi. Lần chạy sau tự thử lại. Không chặn người dùng |
| Gọi AI thất bại | `raw_span.status = 'failed'`, ghi `error`. Lần process sau thử lại. Ghi một dòng `ai_calls` với `ok=false` |
| Vision trả JSON sai format | Coi như thất bại, không cố sửa chuỗi. Thử lại tối đa 2 lần rồi để `failed` |
| Telegram mất kết nối | Telegram giữ update hộ. Xem 5.4 |
| SudachiPy không tách được | Dùng `surface_form` làm `lemma`, đặt `needs_review=True` |

### 11.2 Fitness function (AD-24)

Chạy trong CI, fail thì đỏ.

| Kiểm tra | Cách |
|---|---|
| Ranh giới import | `import-linter` theo bảng 2.2 |
| `user_id` mọi bảng | Quét `Base.metadata.tables`, trừ danh sách miễn trừ tường minh (`occurrences`, `projections`, `review_logs` liên kết qua `items`) |
| Cost log không bị bỏ | Test gọi enrichment với client giả, kiểm có đúng một dòng `ai_calls` |
| Vision không auto-commit | Test: span từ `VisionExtractor` sau enrichment với confidence 0.99 vẫn ở `pending_review` |
| Rebuild idempotent | Chạy rebuild hai lần liên tiếp, lần hai không gọi Anki lần nào (kiểm qua mock) |
| Regenerate đầy đủ | Tạo N item, project, xóa sạch deck, rebuild, so sánh tập `AtlasID` |
| Không có chữ "anki" ngoài module của nó | Grep `atlas/` trừ `projections/anki.py` |

### 11.3 Test suite

Yêu cầu: chạy dưới 2 phút (7.4 của PRD). Mọi gọi AI và AnkiConnect trong test đều dùng fake, không gọi mạng.

Cần có fixture là **tài liệu thật**: một trang PDF born-digital có highlight vàng, và một ảnh trang scan có highlight vàng. Hai file này là tài sản test quan trọng nhất của dự án, vì chúng là thứ duy nhất phát hiện được hồi quy ở tầng extractor.

---

## 12. Đóng gói và CI/CD

`Dockerfile` từ P0, dù P0 chạy local. Thêm khoảng một giờ, tiết kiệm một buổi khi lên App Runner ở phase sau (7.5 của PRD).

Lưu ý về image: SudachiDict-full khá lớn, nên dùng multi-stage build và cài dict ở stage cuối để tận dụng cache.

CI (GitHub Actions), theo AD-25:

1. `uv sync`
2. `ruff check` và `ruff format --check`
3. `mypy`
4. `import-linter`
5. `pytest` gồm fitness function
6. `docker build`

Agent mở PR, CI phải xanh, **người merge**. Deploy tự động chỉ chạy sau merge vào `main`.

---

## 13. Câu hỏi mở và tham số cần đo

| # | Việc | Khi nào biết |
|---|---|---|
| O-1 | `AUTO_COMMIT_THRESHOLD` đúng là bao nhiêu | Sau 2 tuần dùng thật, xem tỷ lệ phải sửa item đã auto-commit |
| O-2 | Vision đọc trang scan chính xác đến đâu | Ngay khi F-02 chạy được. Nên đo bằng cách đếm tay trên 5 trang thật |
| O-3 | Chi phí thật mỗi trang và mỗi item | Vài ngày sau khi chạy, đọc từ `ai_calls` |
| O-4 | SudachiPy mode C có phù hợp không, hay cần mode B | Khi thấy tỷ lệ tách sai với từ ghép |
| O-5 | Ngưỡng màu vàng có đúng với app bạn dùng | Ngay lần capture đầu tiên |

O-2 là câu quan trọng nhất. Nếu vision đọc sai quá nhiều thì review queue sẽ luôn đầy, S-5 sẽ báo động, và cần xem lại prompt hoặc cách export trang từ GoodNotes (độ phân giải, có nên tách từng câu).
