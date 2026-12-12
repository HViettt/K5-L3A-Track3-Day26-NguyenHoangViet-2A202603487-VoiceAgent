# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn mục chưa điền.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

**Domain:** quy chế học vụ tại Trường Đại học Giao thông vận tải TP.HCM; agent là trợ lý
học vụ trả lời bằng tiếng Việt.

**Người dùng mục tiêu:** sinh viên cần tra cứu nhanh các quy định học vụ.

**Phạm vi:** chỉ trả lời các câu hỏi có thông tin trong `knowledge/faq.md` (19 mục), lấy qua
tool `search_knowledge`. Câu hỏi ngoài tài liệu được từ chối lịch sự và gợi ý hỏi chủ đề khác.

```mermaid
flowchart LR
    U["Sinh viên"] -->|nói| TIN["WebRTC input"]
    TIN --> STT["STT<br/>Deepgram nova-3 · vi"]
    STT --> UA["User aggregator<br/>Silero VAD: stop_secs 0.2, confidence 0.7"]
    UA --> LLM["LLM<br/>Groq gpt-oss-120b<br/>(endpoint tương thích OpenAI)"]
    LLM <-->|function calling| TOOL["search_knowledge"]
    TOOL --> KB[("knowledge/faq.md<br/>19 mục")]
    LLM --> TTS["TTS<br/>Cartesia sonic-3<br/>voice Tram · speed 1.0"]
    TTS --> TOUT["WebRTC output"]
    TOUT -->|nghe| U
    TOUT --> AA["Assistant aggregator"]
    UA -.->|on_user_turn_stopped| LOG[("logs/transcript-*.jsonl")]
    AA -.->|on_assistant_turn_stopped| LOG
```

Thứ tự pipeline thực tế trong `bot.py` là `transport.input()` → STT → user aggregator
(Silero VAD và gom lượt nói) → LLM → TTS → `transport.output()` → assistant aggregator.
Transport được tạo với WebRTC bật cả âm thanh vào và ra. Khi client sẵn sàng, nếu có
`AGENT_GREETING` thì bot phát câu chào bằng `TTSSpeakFrame`; nếu để trống thì gửi
`LLMRunFrame` để LLM tự chào.

Transcript được ghi vào `logs/transcript-<session_id>.jsonl`, mỗi dòng có `ts`, `session`,
`role`, `text` và metadata như `interrupted` hoặc `greeting`. Hai lượt được ghi từ sự kiện
`on_user_turn_stopped` và `on_assistant_turn_stopped`.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | Deepgram `nova-3` | `AGENT_LANGUAGE=vi` | Provider còn truy cập khi tài khoản OpenAI hết credit; streaming, TTFB 0.52–0.56s thực đo. Điểm yếu: nghe hỏng một số từ tiếng Việt (xem `docs/EVALUATION.md`). |
| LLM | Groq `gpt-oss-120b` qua `LLM_BASE_URL` tương thích OpenAI | `temperature=0.3`, `max_tokens=200` | Chọn sau 3 cấu hình tuning: gọi `search_knowledge` ổn định, không rơi vào vòng hỏi-lại như `qwen3.8-27b`, TTFB 0.330s ở lượt trong phạm vi. Hạn mức free 8.000 TPM/1.000 RPD. |
| TTS | Cartesia `sonic-3` | `voice=882d4b0b-…` (giọng "Tram", tiếng Việt bản xứ), `speed=1.0` | Cần giọng tiếng Việt; TTFB 0.188–0.204s thực đo. OpenAI realtime không dùng được vì hết credit. |
| VAD / turn-taking | Silero | `stop_secs=0.2`, `confidence=0.7`, `ALLOW_INTERRUPTIONS=false` | VAD 0.2 trả lời nhanh; barge-in tắt ở cấu hình chốt vì khi dùng loa ngoài, mic nghe lại tiếng bot và tự cắt câu (thực tế `cfg2b`); khi quay video demo bật lại `true` kèm tai nghe. |
| Knowledge base | 19 mục, tự soạn theo quy chế đào tạo tín chỉ Việt Nam | `KB_TOP_K=2`, `KB_MIN_SCORE=0.2` | Tìm kiếm từ khóa tiếng Việt đã chuẩn hóa bằng unigram và bigram, không cần embedding; `KB_TOP_K` giảm 3→2 để tiết kiệm token tránh trần 8.000 TPM của Groq. Retrieval accuracy 100% (23/23). |

## 3. Grounding và an toàn

System prompt trong `prompts.py` bắt buộc agent:

- Luôn trả lời bằng tiếng Việt.
- Không dùng markdown, emoji, ký hiệu đặc biệt, bảng hay gạch đầu dòng; mỗi câu trả lời tối đa
  3 câu ngắn, trừ khi người dùng yêu cầu giải thích thêm.
- Với mọi câu hỏi kiến thức, phải gọi `search_knowledge` trước khi trả lời và chỉ dùng thông
  tin tool trả về; không được bịa thông tin.
- Nếu tool trả về `found=false`, nói đúng câu "Xin lỗi, mình chưa có thông tin này trong tài
  liệu." rồi gợi ý người dùng hỏi chủ đề khác.
- Câu chào hỏi, cảm ơn, tạm biệt được trả lời tự nhiên, không cần gọi tool. Nếu không nghe rõ
  hoặc câu hỏi mơ hồ, agent hỏi lại một câu ngắn để làm rõ.

LLM được đăng ký function `search_knowledge`; hàm này tìm trong `knowledge/faq.md` bằng
`KnowledgeBase.search`, trả về `found` và tối đa `KB_TOP_K` kết quả có điểm từ
`KB_MIN_SCORE` trở lên. Query rỗng trả về `found=false` với `reason=empty_query`; câu hỏi
không khớp mục nào cũng trả về `found=false` và danh sách rỗng.

Grounding hiện được thực thi ở mức prompt: code không có bộ kiểm tra câu trả lời sau LLM để
chặn trường hợp model bỏ qua tool. Vì vậy, ngoài việc mô tả đúng ràng buộc trong prompt, cần
coi đây là điểm cần kiểm chứng khi chạy thật.

Transcript không ghi dữ liệu nhạy cảm của hệ thống: không có audio, API key hay cấu hình bí
mật; mỗi dòng chỉ lưu text lời hỏi/đáp và metadata phiên. `TranscriptLogger` bỏ qua text
rỗng; lượt trợ lý có thể có trường `interrupted`. Vì text được lưu nguyên văn và không có bộ
lọc dữ liệu cá nhân riêng, người dùng không nên đọc thông tin nhạy cảm trong phiên.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency đo được (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét (nguồn đo) |
| --- | --- | --- | ---: | --- | --- |
| 0 | Baseline: OpenRouter `nemotron-3-ultra`, Silero VAD `stop_secs=0.2` | LLM TTFB 1.036; LLM xử lý tổng 3.962, trong đó thinking 2.811; TTS Cartesia TTFB 0.223, TTFA 0.359 | 1 | 3/5 đúng (A, trượt môn, học phí); 1 câu STT hỏng phải hỏi lại; 1 câu giá vàng sai chủ đề | Log terminal lần chạy 15:45 (lead cung cấp): prompt 2.107 token, reasoning 116 token. `logs/transcript-cfg0-baseline-2a03c8ba.jsonl`: A phải hỏi lại rồi trả lời đúng, trượt môn và học phí đúng; câu "giá vàng" bị trả lời lạc sang học phí. |
| 1 | `VAD_STOP_SECS=0.6`, giữ nguyên OpenRouter `nemotron-3-ultra` | Không đo được — terminal đã đóng | 0 | 4/5 đúng; câu giá vàng bot im lặng | `logs/transcript-cfg1-vad06-5f4ba81c.jsonl`: ít bị cắt hơn VAD 0.2; A, thi lại, học phí, bảo lưu đúng. Ba lượt hỏi giá vàng liên tiếp không có lượt assistant nào; nghi hết hạn mức OpenRouter nhưng không có log 429 để xác nhận. |
| 2 | Đổi LLM sang Groq `qwen3.8-27b`, VAD 0.2 | API probe: tool-call 0.63 + reply 0.34; phiên thật không đo TTFB | 1 | 2/5 xong | `logs/transcript-cfg2-groq-qwen-572ea085.jsonl`: hai câu đầu đúng sau một vòng hỏi lại; câu học phí rơi vào vòng hỏi-lại rồi bot câm vì 429 khi đụng trần 8.000 TPM. API nhanh nhưng phiên thật không ổn định nên bị loại. |
| 3 | Groq `gpt-oss-120b`; VAD 0.2; `ALLOW_INTERRUPTIONS=false`; `KB_TOP_K=2`; `MAX_TOKENS=200` | STT Deepgram 0.520–0.562; LLM 0.330 trong phạm vi, 19.562–21.713 ở lượt từ chối; TTS Cartesia 0.188–0.204. Cộng TTFB các tầng ở lượt trong phạm vi: khoảng 1.04–1.10 | 0 | 13/13 câu trong phạm vi bám tài liệu; 4/4 lượt từ chối đúng | Log terminal 16:47–16:48 (lead cung cấp): prompt khoảng 2.100 token/lượt. `logs/transcript-1ec5fb28.jsonl`: trả lời đúng các chủ đề học vụ, từ chối giá vàng, thời tiết và câu hỏi danh tính; còn lặp ý và một câu bảo lưu bị cắt cuối. |

**Kết luận:** chốt Groq `gpt-oss-120b` với VAD 0.2, `KB_TOP_K=2`, `MAX_TOKENS=200` và
`ALLOW_INTERRUPTIONS=false`. Lý do: model gọi tool ổn định, không rơi vào vòng lặp hỏi-lại
như `qwen3.8-27b`, và không có reasoning quá dài ở các câu trong phạm vi (LLM TTFB 0.330s).

Trade-off đã đo: hạn mức Groq free là 8.000 TPM và 1.000 RPD cho mỗi model, nên phải giảm
`KB_TOP_K` xuống 2 và `MAX_TOKENS` xuống 200 để tránh 429; các lượt từ chối ngoài phạm vi
chậm 19.562–21.713s vì model reasoning lâu; OpenRouter free chỉ cho 50 request/ngày
(`429 free-models-per-day`) nên không đủ dùng cho phiên đánh giá dài.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Tool trả `found=false`; agent từ chối lịch sự bằng câu mặc định và gợi ý hỏi chủ đề khác. | Đã — phiên chính từ chối đúng 4/4 lượt (`docs/EVALUATION.md`); lưu ý lượt từ chối chậm 19.6–21.7s vì model reasoning. |
| STT nghe sai / câu mơ hồ | Agent hỏi lại một câu ngắn để làm rõ, không tự đoán nội dung. | Đã — nhiều lượt hỏi lại rồi trả lời đúng; một số lượt STT hỏng nặng làm không trả lời được (xem `docs/EVALUATION.md`). |
| Người dùng ngắt lời | `ALLOW_INTERRUPTIONS=true` bỏ `AlwaysUserMuteStrategy`, cho phép người dùng nói chen khi bot đang nói; lượt trợ lý có thể được ghi với `interrupted=true`. | Đã — `cfg2b` cho thấy barge-in hoạt động nhưng mic nghe tiếng loa sẽ tự cắt câu; cấu hình chốt đặt `false`, video demo bật `true` kèm tai nghe. |
| Provider lỗi 401/429/timeout | Kiểm tra trước bằng `voice-agent check --online`: 401/403 báo key bị từ chối, 429 báo hết quota, timeout báo không kết nối được. Mã dự án không cấu hình retry/fallback; lỗi provider khi đang chạy có thể làm lượt trả lời không hoàn tất, nên cần xem log và không tự bịa câu trả lời. | Đã — gặp thật 2 loại: OpenAI 429 "no credits", OpenRouter 429 "free-models-per-day" (50 req/ngày), Groq 429 trần 8.000 TPM khi vòng hỏi-lại liên tục (bot câm tới đầu phút sau). |
| Người dùng im lặng lâu | Bot giữ phiên và chờ; `bot.py` không có timeout im lặng hay câu nhắc tự động, chỉ xử lý khi có lượt nói mới. | Đã — các phiên có khoảng nghỉ giữa câu hỏi, bot giữ kết nối và chờ lượt nói mới. |

## 6. Reproducibility

- Python `3.12.10`; `pipecat-ai` `1.18.0` (xác nhận bằng
  `.venv\Scripts\python.exe -m pip show pipecat-ai`).
- Model đang cấu hình: STT `deepgram:nova-3`, LLM `openai:gpt-oss-120b` qua
  `LLM_BASE_URL=https://api.groq.com/openai/v1` (`temperature=0.3`, `max_tokens=200`),
  TTS `cartesia:sonic-3` (`voice=882d4b0b-…` giọng tiếng Việt "Tram", `speed=1.0`).
- API keys: Groq, Deepgram, Cartesia (đặt trong `.env`, không commit). Baseline OpenAI
  (`.env.example`) không chạy được vì tài khoản hết credit (`429 no credits`).
- Chạy agent: `.venv\Scripts\voice-agent.exe run`; giao diện ở `http://localhost:7860/client`.
- Chạy test: `pytest -q`.
- Chạy eval retrieval: `voice-agent eval`.
- Phần cứng/mạng: máy Windows 11, mạng nhà nét thông thường — số liệu CP4/CP5 đo trên cấu
  hình này.
