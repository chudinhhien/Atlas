# Atlas

Hub tập hợp kiến thức đã học của một người dùng duy nhất. Bắt nội dung từ tài liệu (highlight PDF, trang scan, text), làm giàu bằng AI, người dùng duyệt, rồi sinh bản chiếu ra Anki.

Phạm vi đang làm: **P0**. Chỉ tiếng Nhật, chỉ từ vựng, chỉ Anki, chỉ chạy local.

## Nguồn sự thật

| Tài liệu | Đường dẫn | Chứa gì |
|---|---|---|
| PRD | `PRD/PRD_1.md` | 25 architecture decision (AD-n), 10 goal (G-n), 16 non-goal, phase plan (F-n), 6 phép thử thành công (S-n), 4 rủi ro (R-n) |
| SRS | `SRS/SRS-P0.md` | Schema, hợp đồng interface, luồng xử lý, hợp đồng JSON với AI, API, test |

**Đọc SRS trước khi viết code cho bất kỳ task nào.** Đừng suy luận lại thiết kế, nó đã được quyết.

Khi một quyết định trong PRD hoặc SRS tỏ ra sai trong lúc code: **dừng, nói ra, đề xuất sửa tài liệu trước.** Không âm thầm code khác tài liệu. Tài liệu lệch code là cách dự án này chết.

## Luật không được vi phạm

Đây là các AD hay bị vi phạm nhất khi code. CI kiểm được phần lớn, nhưng đừng dựa vào CI.

1. **`core/` không import gì từ `atlas/` ngoài chính `core/`.** Không import `repo`, `extractors`, `projections`, `web`. (AD-5, AD-15)
2. **Chữ "anki" chỉ tồn tại trong `projections/anki.py`.** Không nơi nào khác biết Anki tồn tại. (AD-15)
3. **Mọi bảng có `user_id`**, dù chỉ có một người dùng. Trừ bảng liên kết qua `items`. (AD-16)
4. **Mọi lần gọi AI ghi một dòng `ai_calls`**, kể cả khi thất bại. (AD-18)
5. **Span từ `VisionExtractor` luôn vào `pending_review`**, bất kể confidence cao đến đâu. (AD-22)
6. **Item không bao giờ bị DELETE.** `rejected` là một trạng thái. (G-2)
7. **Mọi output của AI đi qua Pydantic.** Không parse chuỗi bằng regex, không `json.loads` trần. (SRS 7)
8. **Secrets chỉ đọc từ biến môi trường.** Không hardcode, không nhập qua form, không commit `.env`.
9. **Projection là một chiều.** Không bao giờ đọc thay đổi từ Anki rồi ghi ngược vào hub. (AD-2)
10. **Không dùng `localStorage`/`sessionStorage`** và không tự động chụp màn hình hay điều khiển trình duyệt qua dòng lệnh. (PRD 7.2)

## Stack

Python 3.12, FastAPI, uvicorn, SQLAlchemy 2.0, Alembic, SQLite, Pydantic v2, pydantic-settings, SudachiPy + SudachiDict-full, PyMuPDF, python-telegram-bot, anthropic SDK.

Frontend: **HTMX + Jinja2 + Tailwind, server render, không build step, không React, không SPA.**

Quản lý package: `uv`. Test: pytest. Lint: ruff. Type: mypy. Ranh giới: import-linter.

## Lệnh

```bash
uv sync                      # cài dependency
uv run uvicorn atlas.web.main:app --reload
uv run pytest                # phải chạy dưới 2 phút
uv run ruff check .
uv run ruff format .
uv run mypy atlas
uv run lint-imports          # import-linter, kiểm ranh giới tầng
uv run alembic upgrade head
uv run alembic revision --autogenerate -m "..."
```

## Cấu trúc repo

```
atlas/
  core/          models.py schemas.py enums.py ports.py   # không import gì
  repo/          chỗ duy nhất biết SQL
  extractors/    pdf_annot.py vision.py plain_text.py
  enrich/        lemmatize.py ai_client.py pipeline.py
  projections/   anki.py
  capture/       telegram_bot.py watch_folder.py
  web/           routes/ templates/ static/
  migrations/
  config.py
tests/
```

## Sprint hiện tại

**Sprint 1 — walking skeleton.** Mục tiêu: dán một từ tiếng Nhật vào một endpoint, nó đi qua lemmatize, enrich, vào SQLite, ra thẻ trong Anki. Chưa cần UI đẹp, chưa cần extractor PDF hay vision, chưa cần Telegram.

Kèm theo: Dockerfile, CI, cấu hình import-linter, schema đầy đủ theo SRS mục 3, migration đầu tiên.

Sprint sau: 2 Review UI, 3 PDF annotation + watch folder, 4 Telegram, 5 vision, 6 rebuild.

## Definition of done

Một task xong khi cả bốn điều sau đúng:

1. `pytest`, `ruff`, `mypy`, `lint-imports` đều xanh
2. Có test cho phần vừa viết
3. Đã cập nhật SRS nếu thiết kế thay đổi
4. Người dùng đã chạy thử được bằng tay

## Quy trình

Mở PR, CI phải xanh, **người merge**. Không tự merge, không đẩy thẳng vào `main`. (AD-25)

Commit nhỏ, một mục đích mỗi commit.

## Cách làm việc mong đợi

Task nhỏ, làm xong một cái mới sang cái khác. Nếu một task cần hơn khoảng 300 dòng thay đổi thì đề nghị chia nhỏ trước khi bắt đầu.

Khi không chắc về một quyết định thiết kế, hỏi chứ đừng đoán. Chủ dự án là người duy nhất dùng hệ thống này, nên không có ai khác phát hiện khi nó sai.
