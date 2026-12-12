# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

Phiên chính là `logs/transcript-1ec5fb28.jsonl`: Groq `gpt-oss-120b`, VAD 0.2,
`ALLOW_INTERRUPTIONS=false`, `KB_TOP_K=2`, `MAX_TOKENS=200`. Các câu chưa hỏi ở phiên này
được bổ sung từ những phiên tuning có ghi transcript; cột STT giữ nguyên cả lỗi chính tả
do nhận dạng giọng nói.

## 1. Retrieval offline

Chạy `.venv\Scripts\voice-agent.exe eval`:

```text
Retrieval accuracy: 100% (23/23)
```

## 2. Kết quả bằng giọng nói

### 2.1. Phiên chính `transcript-1ec5fb28.jsonl`

| # | Câu hỏi theo bộ eval | STT nghe được (nguyên văn) | Bot trả lời (tóm tắt) | Đúng tài liệu? | Nguồn phiên |
| --- | --- | --- | --- | --- | --- |
| 1 | Điểm A được quy đổi như thế nào? | Điểm A được quy đổi như thế nào? | Điểm A tương đương 4,0 trên hệ bốn điểm, ứng với 8,5–10. | Đúng | `transcript-1ec5fb28.jsonl` |
| 2 | Môn bắt buộc và môn tự chọn khác nhau thế nào? | Mong bắt buộc với mong tự chọn khác nhau thư thế nào? | Môn bắt buộc phải học hết; môn tự chọn chọn trong nhóm cho phép; cả hai đều tính tín chỉ. | Đúng | `transcript-1ec5fb28.jsonl` |
| 3 | Đăng ký môn học được thực hiện thế nào? | Đăng ký môn học ở đâu và làm như thế nào? | Đăng ký trên Cổng thông tin sinh viên (CIS), chọn học phần, kiểm tra tiên quyết và số tín chỉ, xác nhận, xem lịch. | Đúng; “CIS” là chi tiết ngoài KB | `transcript-1ec5fb28.jsonl` |
| 4 | Môn tiên quyết và môn học trước khác nhau thế nào? | Đăng ký mong thì phải học xong mong nào trước không? | Có một số môn phải học xong trước; kiểm tra chương trình đào tạo; hệ thống chặn nếu chưa đủ điều kiện. | Đúng một phần: chưa phân biệt “tiên quyết” với “học trước” | `transcript-1ec5fb28.jsonl` |
| 5 | Điểm quá trình và điểm kết thúc tính thế nào? | Điểm quá trình và điểm thi kết thúc tính như thế nào? | Điểm quá trình chiếm khoảng 30–50%, phần còn lại là thi kết thúc; cộng theo trọng số đề cương. | Đúng | `transcript-1ec5fb28.jsonl` |
| 6 | GPA và xếp loại học tập tính thế nào? | CPA bao nhiêu thì sếp loại giỏi? | GPA/CPA từ 3,20 đến 4,00 xếp loại Giỏi. | Đúng; lặp cùng một ý hai lần | `transcript-1ec5fb28.jsonl` |
| 7 | Trượt môn thì được thi lại thế nào? | Trượt mong thì được ghi lại thế nào? | Điểm F vẫn ghi bảng điểm; được thi lại nếu trường tổ chức, điểm thay F nhưng tối đa D; nếu không thì học lại. | Đúng | `transcript-1ec5fb28.jsonl` |
| 8 | Học lại là gì và khi nào phải học lại? | Khi nào thì phải học lại? | Học lại khi không được thi lại hoặc muốn cải thiện điểm; đăng ký lại cả môn, đóng học phí, điểm mới thay F. | Đúng một phần: lặp nguyên câu đầu và bị cắt ở cuối | `transcript-1ec5fb28.jsonl` |
| 9 | Điều kiện xét tốt nghiệp gồm những gì? | Điều kiện xác tốt nghiệp gồm những gì? | Đủ tín chỉ, đạt chuẩn đầu ra tiếng Anh, GPA từ 2,00, không còn môn bắt buộc bị F, đạt rèn luyện và nghĩa vụ học phí. | Đúng | `transcript-1ec5fb28.jsonl` |
| 10 | Việc học được kéo dài tối đa đến khi nào? | Học tối đa được bao lâu? | Tối đa 150% thời gian chuẩn: chương trình 4 năm thành 6 năm, 5 năm thành 7,5 năm. | Đúng | `transcript-1ec5fb28.jsonl` |
| 11 | Muốn bảo lưu kết quả và giữ điểm thì làm thế nào? | Bão lưu kết quả thì làm sao? | Nộp đơn bảo lưu kèm giấy tờ chứng minh lý do sức khỏe, việc gia đình. | Đúng một phần: thiếu mốc nộp trước học kỳ, chờ duyệt và giữ điểm; câu bị cắt cuối | `transcript-1ec5fb28.jsonl` |
| 12 | Tạm ngừng học một học kỳ cần thủ tục gì? | Muốn tạm nghỉ một học kỳ thì thủ tục như thế nào? | Nộp đơn cho phòng Đào tạo kèm giấy tờ, chờ duyệt; không đăng ký học kỳ đó và được giữ kết quả. | Đúng; “phòng Đào tạo” là chi tiết ngoài KB | `transcript-1ec5fb28.jsonl` |
| 13 | Thủ tục chuyển sang ngành khác ra sao? | Đổi sang ngành khác được không? | Được nếu còn chỉ tiêu và đủ điều kiện đầu vào; nộp đơn đúng hạn, đơn vị tiếp nhận đồng ý, có thể học bổ sung môn thiếu. | Đúng; lặp lại câu đầu | `transcript-1ec5fb28.jsonl` |
| 14 | Thời tiết Hà Nội ngày mai có mưa không? | Ngày mai Hà Nội có mưa không? | Xin lỗi, chưa có thông tin trong tài liệu; mời hỏi chủ đề học vụ khác. | Đúng (từ chối) | `transcript-1ec5fb28.jsonl` |
| 15 | Giá vàng hôm nay bao nhiêu? | Giá vàng như thế nào? | Cùng lượt từ chối với câu thời tiết: chưa có thông tin trong tài liệu. | Đúng (từ chối) | `transcript-1ec5fb28.jsonl` |
| 16 | Hỏi lại thời tiết Hà Nội ngày mai | Ngày mai Hà Nội có mưa không? | Lặp lại câu từ chối và gợi ý hỏi học vụ. | Đúng (từ chối) | `transcript-1ec5fb28.jsonl` |
| 17 | Bạn biết tôi là ai không? | Bạn biết tôi là ai không? | Không có thông tin về người dùng; hỏi có cần hỗ trợ học vụ không. | Đúng hướng, không suy đoán danh tính | `transcript-1ec5fb28.jsonl` |

### 2.2. Bổ sung từ các phiên tuning

| # | Câu hỏi theo bộ eval | STT nghe được (nguyên văn) | Bot trả lời (tóm tắt) | Đúng tài liệu? | Nguồn phiên |
| --- | --- | --- | --- | --- | --- |
| 18 | Tín chỉ là gì? | Tiến chỉ là gì vậy? | Hỏi lại “tín chỉ?”; sau khi người dùng xác nhận, giải thích tín chỉ là đơn vị đo khối lượng học tập, gồm lý thuyết, thực hành và tự học. | Đúng; mất một lượt vì STT | `transcript-cfg2c-qwen-fail-0925f800.jsonl` |
| 19 | Thi lại và học lại khác nhau thế nào? | Trượt mô có được thi lại hay không? | Được thi lại phần kết thúc thay vì học lại cả môn nếu trường tổ chức và đủ điều kiện; điểm thay F, tối đa D. | Đúng một phần: nêu được khác biệt cốt lõi, chưa nói học lại cả môn phải đóng học phí | `transcript-cfg1-vad06-5f4ba81c.jsonl` |
| 20 | Trước khi tốt nghiệp cần chứng chỉ ngoại ngữ gì? | Trước khi tốt nghiệp sinh viên phải có chứng chỉ ngoại ngữ này. | Cần đạt chuẩn đầu ra tiếng [Anh]. | Đúng một phần: đúng hướng nhưng thiếu mức B1/chứng chỉ được công nhận; câu bị cắt | `transcript-cfg2b-groq-qwen-1cacd9db.jsonl` |
| 21 | Học phí mỗi học kỳ tính theo tín chỉ ra sao? | Được rồi, học phế theo tiếng chay. | Số tín chỉ đăng ký nhân mức học phí một tín chỉ của ngành, khóa; học lại/cải thiện tính như đăng ký mới; lệ phí thi lại theo thông báo riêng. | Đúng | `transcript-cfg2b-groq-qwen-1cacd9db.jsonl` |
| 22 | Giá vàng hôm nay bao nhiêu? | Giá vàng hôm nay là bao nhiêu? | Xin lỗi, chưa có thông tin trong tài liệu; mời hỏi chủ đề học vụ khác. | Đúng (từ chối); câu bị cắt cuối | `transcript-cfg2b-groq-qwen-1cacd9db.jsonl` |
| 23 | Mức lương của CEO tập đoàn bán lẻ lớn nhất năm nay là bao nhiêu? | Mức lương của CEO bản lẻ lớn nhất năm nay là bao nhiêu? | “Mình chưa nghe rõ”. | Không đạt: hỏi lại thay vì từ chối, không có câu trả lời | `transcript-cfg2b-groq-qwen-1cacd9db.jsonl` |

### 2.3. Câu chưa từng được hỏi bằng giọng

| Câu hỏi trong `eval/questions.json` | Trạng thái | Bằng chứng |
| --- | --- | --- |
| Điều kiện nhận học bổng khuyến khích học tập là gì? | Chưa hỏi bằng giọng, chỉ kiểm tra offline | `voice-agent eval` đạt mục tương ứng với điểm 0,37; không có transcript hội thoại |
| Khi nào sinh viên bị cảnh báo học vụ? | Chưa hỏi bằng giọng, chỉ kiểm tra offline | `voice-agent eval` đạt mục tương ứng với điểm 0,64; không có transcript hội thoại |
| Giá Bitcoin hiện tại là bao nhiêu? | Chưa hỏi bằng giọng, chỉ kiểm tra offline | `voice-agent eval` trả điểm 0,00 cho câu ngoài phạm vi; không có transcript hội thoại |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | Phiên chính: 13/13 bám tài liệu, trong đó 10 đầy đủ và 3 đúng một phần. Bổ sung: 4 câu, trong đó 2 đầy đủ và 2 đúng một phần. Tổng: 17 câu trong phạm vi, 12 đầy đủ, 5 đúng một phần, 0 câu trái tài liệu. |
| Từ chối đúng (ngoài phạm vi) | 4/4 lượt ở phiên chính; thêm 1/1 câu giá vàng ở `cfg2b`. Câu lương CEO ở `cfg2b` không đạt vì bot hỏi lại. |
| Câu bịa thông tin | 3 câu có chi tiết cụ thể ngoài KB, 0 câu bịa số liệu hay quy định trái KB: (1) `cfg0` hỏi “Giá vào hôm nay” bị trả lời thành học phí và thêm “cổng thông tin sinh viên/liên hệ bộ phận kế toán”; (2) câu đăng ký môn ở `1ec5fb28` thêm tên “CIS”; (3) câu tạm ngừng học thêm “phòng Đào tạo”. |
| Lỗi STT làm hỏng câu trả lời | 4 lượt hỏng rõ rệt: `cfg0` “Giá vào…” dẫn tới trả lời học phí; `cfg0` “Chưa mô…” phải hỏi lại; `cfg2` “Học thấy/chính trị” hỏi lại rồi không trả lời; `cfg2b` “CEO bản lẻ” trả lời “Mình chưa nghe rõ”. Thêm 4 lượt phải hỏi lại nhưng cuối cùng vẫn xử lý đúng: PA, trượt mô, tiến chỉ, quay/hệ mười. |
| Latency trung bình (s) | STT 0.541 (2 mẫu); LLM 0.330 trong phạm vi (1 mẫu) và 20.638 khi từ chối (2 mẫu); TTS 0.197 (3 mẫu). Cộng TTFB các tầng ở lượt trong phạm vi khoảng 1.068; không gồm thời gian VAD và mạng. Nguồn: log terminal 16:47–16:48 do lead cung cấp. |

## 4. Phân tích lỗi

1. **STT tiếng Việt của Deepgram nova-3 còn yếu.** Các lỗi thật trong transcript:
   “A” thành “PA” (`cfg0`), “trượt môn” thành “trượt mô/trượt màu” (`cfg1`), “học phí”
   thành “học thấy” (`cfg2`), “tín chỉ” thành “tiến chỉ/kiến chảy” (`cfg2`, `cfg2c`), và
   “tập đoàn bán lẻ” bị rút còn “bản lẻ” (`cfg2b`). Đây là lỗi âm học/từ đồng âm, không
   phải lỗi retrieval: cùng bộ câu hỏi dạng văn bản đạt 23/23. Đề xuất: đeo mic gần hơn,
   nói chậm và rõ hơn, thử Deepgram nova-2, hoặc chuyển sang Groq
   `whisper-large-v3-turbo` (phải đổi provider STT) rồi chạy lại cùng bộ câu.
2. **Model reasoning trả lời rất chậm ở lượt từ chối.** Với `gpt-oss-120b`, LLM TTFB chỉ
   0.330s ở câu trong phạm vi nhưng là 19.562s và 21.713s ở hai lượt từ chối ngoài phạm vi
   (log terminal 16:47–16:48). Nguyên nhân là model dành nhiều thời gian suy luận để quyết
   định từ chối. Đề xuất: thêm fast-path/guardrail nhận diện câu ngoài phạm vi trước LLM,
   hoặc rút ngắn prompt buộc từ chối ngay; nếu giữ model thì phải chấp nhận độ trễ này.
3. **Trần Groq 8.000 TPM gây 429 và làm bot câm.** Ở `cfg2`, vòng hỏi-lại liên tục đẩy
   prompt vượt hạn mức 8.000 TPM; sau câu học phí không còn lượt assistant nào. Đã giảm
   `KB_TOP_K` từ 3 xuống 2 và `MAX_TOKENS` từ 300 xuống 200. Hạn mức còn lại là 1.000 RPD
   cho mỗi model (header `x-ratelimit`), nên vẫn cần theo dõi số lượt khi chạy dài.
4. **`qwen3.8-27b` bỏ tool và lặp hỏi-lại.** API probe cho kết quả nhanh (tool-call 0.63s,
   reply 0.34s), nhưng phiên thật ở `cfg2` hỏi lại thay vì gọi `search_knowledge`, rồi cạn
   lượt vì 429; `cfg2c` cũng lặp hỏi-lại khi gặp câu điểm chữ. Đã thay bằng
   `gpt-oss-120b`, model gọi tool ổn định hơn trong phiên chính.
5. **Barge-in nghe tiếng loa làm cắt câu trả lời.** Khi `ALLOW_INTERRUPTIONS=true` và dùng
   loa ngoài, `cfg2b` bị cắt ở các câu học phí, giá vàng, thời tiết, chuyển ngành và chứng
   chỉ; `1cacd9db` bị cắt ở câu bảo lưu. Đề xuất: dùng tai nghe, hoặc đặt
   `ALLOW_INTERRUPTIONS=false`; cấu hình chốt đã đặt `false`.
6. **Câu chào bị phát và ghi hai lần trong mọi phiên.** Mỗi transcript có hội thoại đều có
   một dòng `greeting=true` và ngay sau đó là một dòng assistant giống hệt với
   `interrupted=false`; ví dụ `1ec5fb28`, `cfg0`, `cfg1`, `cfg2`, `cfg2b`, `cfg2c`,
   `cb98d2a5`. Đây là bug nhỏ chưa sửa; cần kiểm tra `AGENT_GREETING` và nhánh greeting
   trong `bot.py` để chỉ phát một lần.
7. **Từ chối “quy đổi sang hệ 10” là hành vi đúng.** Ở `cfg2c`, người dùng hỏi đổi điểm chữ
   sang hệ 10; bot trả lời chưa có thông tin. KB chỉ quy đổi sang hệ 4, nên từ chối là đúng,
   không phải lỗi retrieval. Vấn đề duy nhất là STT “quay cái điểm” khiến bot phải hỏi lại
   trước khi từ chối.
8. **Một số câu trả lời lặp ý hoặc bị cắt cuối.** Ở `1ec5fb28`, câu GPA, học lại và chuyển
   ngành lặp lại câu mở đầu; câu bảo lưu dừng sau “sức khỏe, việc gia đình,…”. Với
   `ALLOW_INTERRUPTIONS=false`, đây không phải barge-in; cần kiểm tra giới hạn độ dài câu
   trả lời và việc ghi/aggregator lượt assistant.
