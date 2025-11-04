Xây dựng ứng dụng học tiếng Anh online: 
Chức năng cần có: 
•  Tạo tài khoản và xácỨng dụng cho phép người dùng học tiếng Anh qua các bài học, bài kiểm tra, bài tập và trò chơi. Ứng dụng cũng cần cho phép người dùng giao lưu với nhau và với giáo viên qua chat hoặc voice call. Các chức năng cần có:
•  Đăng ký và đăng nhập tài khoản người dùng

•  Chọn mức độ tiếng Anh: sơ cấp, trung cấp, cao cấp

•  Xem danh sách các bài học theo chủ đề và mức độ

•  Học bài học: xem video, nghe audio, đọc văn bản, xem từ vựng và ngữ pháp

•  Làm bài kiểm tra: trắc nghiệm, điền từ, sắp xếp câu

•  Làm bài tập: viết lại câu, viết đoạn văn, nói theo chủ đề

•  Chơi trò chơi: ghép từ, ghép câu, ghép tranh

•  Nhận điểm và phản hồi từ hệ thống hoặc giáo viên

•  Chat với người dùng khác hoặc giáo viên

•  Thực hiện voice call với người dùng khác hoặc giáo viên thực người dùng

Yêu cầu: 
Yêu cầu:
•  Kết nối client server bằng socket (2 điểm)

•  Ghi log các message nhận được và gửi đi bên server (1 điểm)

•  Đăng ký và đăng nhập tài khoản người dùng (2 điểm)

•  Chọn mức độ tiếng Anh: sơ cấp, trung cấp, cao cấp (1 điểm)

•  Xem danh sách các bài học theo chủ đề và mức độ (2 điểm)

•  Học bài học: xem video, nghe audio, đọc văn bản, xem từ vựng và ngữ pháp (3 điểm)

•  Làm bài kiểm tra: trắc nghiệm, điền từ, sắp xếp câu (3 điểm)

•  Làm bài tập: viết lại câu, viết đoạn văn, nói theo chủ đề (3 điểm)

•  Chơi trò chơi: ghép từ, ghép câu, ghép tranh (4 điểm)

•  Nhận điểm và phản hồi từ hệ thống hoặc giáo viên (2 điểm)

•  Chat với người dùng khác hoặc giáo viên (2 điểm)

•  Thực hiện voice call với người dùng khác hoặc giáo viên (2 điểm) địa chỉ các máy có các tệp này cho người dùng chọn. (2 điểm)
- Admin thêm các bài của trò chơi ghép từ, ghép câu, ghép tranh (3 điểm)
List Usecase đã chuẩn lọc ra: 
Client: 
    -  Đăng nhập/Đăng ký 
    - Chọn cấp độ
    - Xem danh sách bài học
    - Học bài
    - Làm bài tập
    - Làm bài kiểm tra
    - Chơi trò chơi
    - Chat với người khác
    - Nhận điểm và phản hồi
    - Video call
Admin:
    - Thêm trò chơi

- Thiết kế Trình bày: 
· Mô tả ứng dụng
· Luật của trò chơi, ứng dụng (nếu có)
· Kiến trúc (cần có hình)
· Chức năng
· Use case
· Quy trình hoạt động của mỗi chức năng
· Biểu đổ trình tự giao tiếp các bản tin giữa client với server, hoặc
giữa các client
· Thiết kế bản tin
· Format của bản tin
· Luồng bản tin trong mỗi chức năng
· Việc client/server cần làm để xử lý mỗi bản tin nhân được.

- Hiện tại tôi đã làm được Sequence Diagram của Đăng nhập đăng ký hãy tham khảo:
# Đăng nhập:
image.png
1.       \"action\": \"login\",\"username\": \"%s\", \"password\": \"%s\"
1.1.    1: Login Successful || 2: Login Failed
Client
"Gửi yêu cầu đăng nhập
 \""action\"": \""login\"",\""username\"": \""%s\"", \""password\"": \""%s\""
"	"Kiểm tra action, nếu là login thì sẽ kiểm tra username, password
Nếu là 1 thì vào trang chủ( Học, Làm bài tập, Kiểm tra, Chơi, Chat)
Nếu sai thì trả về 2
"
Server
"Nhận response từ server trả về:
Nếu là 1 thì vào trang chủ
Nếu là 2 thì ở lại trang đăng nhập
"	
# Đăng ký:

image.png
 1.  \"action\": \"register\",\"username\": \"%s\", \"password\": \"%s\", \"fullname\": \"%s\"
 1.1.   1: Register Successful || 2: Register Failed
 Client	
"Gửi yêu cầu đăng ký
\""action\"": \""register\"",\""username\"": \""%s\"", \""password\"": \""%s\"", \""fullname\"": \""%s\""
"	"Kiểm tra action, nếu là register thì sẽ kiểm tra xem người dùng đã đăng ký chưa
Nếu chưa thì trả về 1
Nếu có thì trả về 2
"
Server
"Nhận response từ server trả về:
Nếu là 1 thì quay lại trang đăng nhập để login
Nếu là 2 thì thông báo đã đăng ký
"
# Chọn cấp độ:
image.png
1.  \"action\": \"level\",\"level\": \"%d\",level 
1.1 \"action\": \"level\",\"level\": \"%d\",level 
Client	
"Gửi yêu cầu đăng ký
\""action\"": \""level\"",\""level\"": \""%d\""
"	"Kiểm tra action, nếu là level thì kiểm tra level người dùng chọn:
Nếu là 1: Sơ cấp
Nếu là 2: Trung cấp
Nếu là 3: Cao cấp 

"
Server
"Nhận response từ server trả về:
Danh sách tên các bài học
\""id\"": %d, \”topic\”: \""%s\"", &id, name
"	"Response trả về danh sách bài học theo từng cấp độ
\""id\"": %d, \”topic\”: \""%s\"", topic[i].id, topic[i].name

"

# Xem danh sách bài học:
image.png
1.  "action": "list_lessons", "topicId": %d, id
1.1.   1: Success (có danh sách) || 2: Empty/Not found
Client	
"Gửi yêu cầu xem danh sách bài học theo cấp độ và chủ đề
\"action\": \"list_lessons\", \"topicId\": %d\t"
"\t"Nhận danh sách bài học theo: id, tiêu đề
Nếu status = 1: Hiển thị danh sách, cho phép chọn bài để sang usecase \"Học bài\"
Nếu status = 2: Thông báo chưa có bài học phù hợp
"
Server
"Xử lý yêu cầu list_lessons:
Kiểm tra level và topicId hợp lệ, truy vấn dữ liệu
Trả về danh sách bài học theo format (C string):
\"status\": 1,
\"lessons\": [
  { \"id\": %d, \"title\": \"%s\" } // lesson[i].id, lesson[i].title
]
Nếu không có dữ liệu:
\"status\": 2
"

Thiết kế bản tin (chuỗi JSON trong C):
- Request (Client → Server):
  "{\"action\":\"list_lessons\",\"topicId\":%d}"
- Response thành công (Server → Client):
  "{\"status\":1,\"lessons\":[{\"id\":%d,\"title\":\"%s\"}]}"
- Response không có dữ liệu (Server → Client):
  "{\"status\":2}"

Luồng bản tin:
1) Client gửi request list_lessons với topicId
2) Server validate tham số, truy vấn theo topicId (và level nội bộ nếu có)
3) Server trả về danh sách bài học (status=1) hoặc thông báo rỗng (status=2)
4) Client hiển thị danh sách; cho phép chọn bài để sang usecase "Học bài"

# UseCase Học bài:

Xem video:
image.png
1.  "action": "learn_video", "lessonId": %d, id
1.1.   1: Success (có nội dung) || 2: Not found || 3: Restricted
Client	
"Gửi yêu cầu tải nội dung video của bài học đã chọn
\"action\":\"learn_video\",\"lessonId\":%d\t"
"\t"Nhận nội dung và phát video:
Nếu status = 1: Hiển thị player (title, url, durationSec), nút Play/Pause, Seek
Nếu status = 2: Thông báo bài học không tồn tại
Nếu status = 3: Thông báo chưa được quyền truy cập
"
Server
"Xử lý yêu cầu learn_video:
Kiểm tra quyền truy cập theo user và lessonId, tra cứu nội dung
Nếu có dữ liệu, trả về format (C string):
\"status\": 1,
\"title\": \"%s\", // tiêu đề bài
\"videoUrl\": \"%s\", // đường dẫn file/stream
\"durationSec\": %d
Nếu không tìm thấy: \"status\": 2
Nếu không đủ quyền: \"status\": 3
"

Thiết kế bản tin (chuỗi JSON trong C):
- Request (Client → Server):
  "{\"action\":\"learn_video\",\"lessonId\":%d}"
- Response thành công (Server → Client):
  "{\"status\":1,\"title\":\"%s\",\"videoUrl\":\"%s\",\"durationSec\":%d}"
- Response không tìm thấy (Server → Client):
  "{\"status\":2}"
- Response không đủ quyền (Server → Client):
  "{\"status\":3}"

Luồng bản tin:
1) Client chọn 1 bài học (type=video) từ danh sách → lấy lessonId
2) Client gửi request learn_video với lessonId
3) Server kiểm tra lesson, quyền truy cập, truy vấn nội dung
4) Server trả về JSON tương ứng (status=1/2/3)
5) Client phát video nếu status=1; hiển thị thông báo nếu 2/3

Làm phần Chat với người khác (có thể là giáo viên):
# Chat 1-1/room:
image.png
"action": "chat_join", "roomId": %d, id
1.1. 1: Success (vào phòng) || 2: Not found || 3: Restricted
Client
"Gửi yêu cầu vào phòng chat (hoặc mở đoạn chat 1-1 đã được map thành roomId)
\"action\":\"chat_join\",\"roomId\":%d\t"
"\t"Nhận trạng thái vào phòng và (tuỳ chọn) lịch sử tin nhắn gần nhất
Nếu status = 1: Hiển thị UI phòng chat, cho phép gửi/nhận tin nhắn realtime
Nếu status = 2/3: Thông báo không thể vào phòng
"
Gửi tin nhắn:
"Gửi nội dung text
\"action\":\"chat_send\",\"roomId\":%d,\"text\":\"%s\"\t"
"\t"Khi gửi thành công sẽ nhận được bản tin phản chiếu/broadcast từ server (chat_recv)
"
Server
"Xử lý chat_join:
Kiểm tra quyền, tồn tại roomId
Nếu OK, trả về: \"status\": 1 (kèm tuỳ chọn lịch sử)
Nếu không: \"status\": 2 hoặc \"status\": 3
Xử lý chat_send:
Validate tham số, lưu log, broadcast cho các client trong room dưới dạng chat_recv
"
Thiết kế bản tin (chuỗi JSON trong C):
Join room (Client → Server):
"{\"action\":\"chat_join\",\"roomId\":%d}"
Join OK (Server → Client):
"{\"status\":1,\"roomId\":%d}"
Join lỗi (không tồn tại/phân quyền) (Server → Client):
"{\"status\":2}" hoặc "{\"status\":3}"
Yêu cầu lịch sử (Client → Server) — tuỳ chọn:
"{\"action\":\"chat_history\",\"roomId\":%d,\"limit\":%d}"
Lịch sử (Server → Client):
"{\"status\":1,\"messages\":[{\"from\":\"%s\",\"text\":\"%s\",\"timestamp\":%ld}]}"
Gửi tin nhắn (Client → Server):
"{\"action\":\"chat_send\",\"roomId\":%d,\"text\":\"%s\"}"
Broadcast tin nhắn mới đến mọi client trong room (Server → Client):
"{\"action\":\"chat_recv\",\"roomId\":%d,\"from\":\"%s\",\"text\":\"%s\",\"timestamp\":%ld}"
Rời phòng (Client → Server) — tuỳ chọn:
"{\"action\":\"chat_leave\",\"roomId\":%d}"
Xác nhận rời phòng (Server → Client):
"{\"status\":1}"
Luồng bản tin:
1) Client join phòng → gửi chat_join với roomId
2) Server xác thực/kiểm tra → trả status (1/2/3); nếu 1 thì có thể trả kèm lịch sử
3) Client gửi tin → chat_send
4) Server lưu và broadcast → chat_recv đến tất cả client trong room, gồm cả người gửi (phản chiếu)
5) Client hiển thị tin mới theo thời gian thực; có thể chat_leave khi thoát phòng
UseCase Video call với giáo viên:
# Video call (1–1):
image.png
"action": "vc_invite", "toUserId": %d
1.1. Server chuyển tiếp lời mời đến giáo viên; giáo viên Accept/Reject
Client
"Gửi lời mời gọi video đến giáo viên
\"action\":\"vc_invite\",\"toUserId\":%d\t"
"\t"Khi bên kia chấp nhận, hai bên vào phòng gọi và trao đổi SDP/ICE
Nếu bị từ chối hoặc bận, hiển thị thông báo
"
Server
"Xử lý vc_invite:
Kiểm tra trạng thái người nhận (online/bận), tạo/tìm roomId
Forward cho giáo viên bản tin incoming kèm roomId
Xử lý vc_accept / vc_reject:
Nếu accept: xác nhận cho cả hai phía (status=1, roomId)
Nếu reject/bận: trả về reject/busy
Trung chuyển tín hiệu WebRTC: vc_sdp_offer, vc_sdp_answer, vc_ice
Xử lý vc_end: kết thúc cuộc gọi, broadcast cho bên còn lại
"
Thiết kế bản tin (chuỗi JSON trong C):
Mời gọi (Học viên → Server):
"{\"action\":\"vc_invite\",\"toUserId\":%d}"
Server báo cuộc gọi đến (Server → Giáo viên):
"{\"action\":\"vc_incoming\",\"fromUserId\":%d,\"roomId\":%d}"
Chấp nhận cuộc gọi (Giáo viên → Server):
"{\"action\":\"vc_accept\",\"roomId\":%d}"
Xác nhận chấp nhận (Server → Cả hai phía):
"{\"action\":\"vc_accept\",\"status\":1,\"roomId\":%d}"
Từ chối cuộc gọi (Giáo viên → Server):
"{\"action\":\"vc_reject\",\"roomId\":%d}"
Thông báo bị từ chối/bận (Server → Người gọi):
"{\"action\":\"vc_reject\",\"status\":2}"
Gửi SDP offer (bên khởi tạo → Server):
"{\"action\":\"vc_sdp_offer\",\"roomId\":%d,\"sdp\":\"%s\"}"
Chuyển tiếp SDP offer (Server → Bên kia):
"{\"action\":\"vc_sdp_offer\",\"roomId\":%d,\"sdp\":\"%s\"}"
Gửi SDP answer (bên nhận → Server):
"{\"action\":\"vc_sdp_answer\",\"roomId\":%d,\"sdp\":\"%s\"}"
Chuyển tiếp SDP answer (Server → Bên kia):
"{\"action\":\"vc_sdp_answer\",\"roomId\":%d,\"sdp\":\"%s\"}"
Gửi ICE candidate (mỗi phía → Server):
"{\"action\":\"vc_ice\",\"roomId\":%d,\"candidate\":\"%s\"}"
Chuyển tiếp ICE candidate (Server → Bên kia):
"{\"action\":\"vc_ice\",\"roomId\":%d,\"candidate\":\"%s\"}"
Kết thúc cuộc gọi (một phía → Server):
"{\"action\":\"vc_end\",\"roomId\":%d}"
Broadcast kết thúc (Server → Bên còn lại):
"{\"action\":\"vc_end\",\"status\":1,\"roomId\":%d}"
Luồng bản tin:
1) Học viên gửi vc_invite với toUserId
2) Server kiểm tra và gửi vc_incoming tới giáo viên (kèm roomId)
3) Giáo viên gửi vc_accept (hoặc vc_reject); Server phản hồi tương ứng
4) Hai phía trao đổi vc_sdp_offer / vc_sdp_answer và vc_ice qua Server
5) Đang call; khi một bên gửi vc_end, Server broadcast vc_end cho bên kia

# Làm bài tập Viết lại đoạn văn:
Client	Server
"Gửi nội dung cho server:
""{""
    ""\""action\"": \""write-paragraph\"", ""
    ""\""paragraph\"": \""%s\""""
    ""}"",
    content
"	"Nếu action là write-paragraph thì sẽ lưu bài văn bên server để cho giáo viên chấm
Gửi thông báo nộp bài cho client:
Nếu là status = 1 thì gửi thành công -> messenge = ""Send sucessfull""
Nếu là status = 2 thì gửi thất bại  -> messenge = ""Send failed""


"
"Nhận response từ Server trả về hiển thị dưới dạng thông báo:
Server (status = 1): Send sucessfull.
Server (status = 2): Send failed. 
"	"Trả kết quả về cho client:
\""status\"": 1,  \""message\"": %s, message
Trường hợp lỗi:
\""status\"": 2, \""message\"": %s, message

"

Luồng bản tin (Viết lại đoạn văn):
1) Client nhập đoạn văn → gửi write_paragraph với lessonId/promptId và nội dung
2) Server validate (tồn tại bài, độ dài, ký tự) → lưu bài nộp, tạo submissionId
3) Server trả JSON: status=1 (OK) kèm submissionId và trạng thái chấm “pending”; nếu lỗi trả status=2
4) Client hiển thị thông báo theo status và cho phép xem trạng thái chấm
5) (Tuỳ chọn) Khi có kết quả chấm, Client có thể gọi get_result để lấy điểm/nhận xét
Thiết kế bản tin (chuỗi JSON trong C):
Gửi bài (Client → Server):
"{\"action\":\"write_paragraph\",\"lessonId\":%d,\"promptId\":%d,\"paragraph\":\"%s\"}"
Phản hồi lưu bài (Server → Client):
"{\"action\":\"write_paragraph\",\"status\":1,\"submissionId\":%d,\"review\":\"pending\"}"
"{\"action\":\"write_paragraph\",\"status\":2,\"message\":\"%s\"}"
Lấy kết quả chấm (Client → Server) — tuỳ chọn:
"{\"action\":\"get_result\",\"submissionId\":%d}"
Phản hồi kết quả (Server → Client) — tuỳ chọn:
"{\"action\":\"get_result\",\"status\":1,\"score\":%d,\"feedback\":\"%s\"}"
"{\"action\":\"get_result\",\"status\":2,\"message\":\"%s\"}"

# Nói theo chủ đề: 
Client	Server
"Client gửi bài cho server:
""{""
        ""\""action\"": \""talk-topic\"", ""
        ""\""paragraph\"": \""%s\""""
        ""}"",
        voiceFile
"	"Nếu action là talk-topic thì sẽ lưu file âm thanh bên server để cho giáo viên chấm
Gửi thông báo nộp bài cho client:
Nếu là status = 1 thì gửi thành công -> messenge = ""Send sucessfull""
Nếu là status = 2 thì gửi thất bại -> messenge = ""Send failed""

"
"Nhận response từ Server trả về hiển thị dưới dạng thông báo:
Server (status = 1): Send sucessfull.
Server (status = 2): Send failed. 
"	"Trả kết quả về cho client:
\""status\"": 1,  \""message\"": %s, message
Trường hợp lỗi:
\""status\"": 2, \""message\"": %s, message

"
Luồng bản tin:
1) Client chọn chủ đề nói → gửi yêu cầu bắt đầu ghi âm
2) Server xác nhận tạo bài nộp (submissionId), trả cấu hình chunk
3) Client gửi các chunk âm thanh tuần tự
4) Client kết thúc nộp bài
5) Server lưu bài, trả trạng thái; khi chấm xong, Client có thể hỏi kết quả
Thiết kế bản tin (chuỗi JSON trong C):
Bắt đầu phiên ghi (Client → Server):
"{\"action\":\"talk_start\",\"topicId\":%d,\"durationSec\":%d,\"codec\":\"%s\"}"
Xác nhận bắt đầu (Server → Client):
"{\"action\":\"talk_start\",\"status\":1,\"submissionId\":%d,\"chunkSize\":%d}"
"{\"action\":\"talk_start\",\"status\":2,\"message\":\"%s\"}"
Gửi dữ liệu âm thanh theo khối base64 (Client → Server):
"{\"action\":\"talk_chunk\",\"submissionId\":%d,\"seq\":%d,\"data\":\"%s\"}"
Xác nhận từng khối (Server → Client):
"{\"action\":\"talk_chunk\",\"status\":1,\"seq\":%d}"
"{\"action\":\"talk_chunk\",\"status\":2,\"seq\":%d}"
Kết thúc nộp bài (Client → Server):
"{\"action\":\"talk_end\",\"submissionId\":%d}"
Phản hồi kết thúc (Server → Client):
"{\"action\":\"talk_end\",\"status\":1}"
"{\"action\":\"talk_end\",\"status\":2,\"message\":\"%s\"}"
Lấy kết quả chấm (tuỳ chọn) (Client → Server):
"{\"action\":\"get_result\",\"submissionId\":%d}"
Phản hồi kết quả (Server → Client):
"{\"action\":\"get_result\",\"status\":1,\"score\":%d,\"feedback\":\"%s\"}"
"{\"action\":\"get_result\",\"status\":2,\"message\":\"%s\"}"
Ghi chú ngắn:
seq tăng từ 1 cho mỗi chunk; server kiểm tra mất gói/lệch thứ tự.
codec gợi ý: "pcm16le", "opus"; chunkSize do server quy định (ví dụ 32KB sau base64).
# Làm bài trắc nghiệm:
"Chọn kiểm tra trắc nghiệm sẽ gửi yêu cầu tới server:
\""action\"":\""send-multiple-choice\""
"	"Gửi bài kiểm tra cho client gồm danh sách các câu hỏi và đáp án để chọn:
""{""
        ""\""type\"":\""multiple-choice\"",""
        ""\""questionId\"":\""%s\"",""
        ""\""question\"":\""%s\"",""
        ""\""options\"":{""
            ""\""A\"":\""%s\"",""
            ""\""B\"":\""%s\"",""
            ""\""C\"":\""%s\"",""
            ""\""D\"":\""%s\""""
        ""}"" ""}"",
 q.id,q.question,q.options[0],q.options[1],q.options[2],q.options[3]

"
"Nhận câu hỏi từ server:
""{""
 ""\""type\"":\""multiple-choice\"",""
 ""\""questionId\"":\""%s\"",""
 ""\""question\"":\""%s\"",""
 ""\""options\"":{""
 ""\""A\"":\""%s\"",""
 ""\""B\"":\""%s\"",""
 ""\""C\"":\""%s\"",""
 ""\""D\"":\""%s\""""
 ""}"" ""}"",
 q.id,q.question,q.options[0],q.options[1],q.options[2],q.options[3]

Gửi câu trả lời về cho server:
{""action"":""test-multiple-choice"",""questionId"":%d,""answer"":""%c"",Id, answer}
"	"Server kiểm tra câu trả lời rồi gửi thông báo kết quả về cho client:
{""result"": %d, result}
"
Luồng bản tin (Làm bài trắc nghiệm):
1) Client mở bài kiểm tra → gửi quiz_start với lessonId
2) Server tạo phiên làm bài (quizId) → trả status=1 + tổng số câu
3) Client yêu cầu câu tiếp theo → quiz_next
4) Server trả câu hỏi + 4 lựa chọn; Client gửi quiz_answer
5) Lặp lại bước 3–4 đến hết; Client gửi quiz_finish để chốt điểm; Server trả điểm/tổng kết
Thiết kế bản tin (chuỗi JSON trong C):
Bắt đầu bài (Client → Server):
"{\"action\":\"quiz_start\",\"lessonId\":%d}"
Phản hồi bắt đầu (Server → Client):
"{\"action\":\"quiz_start\",\"status\":1,\"quizId\":%d,\"total\":%d}"
"{\"action\":\"quiz_start\",\"status\":2,\"message\":\"%s\"}"
Lấy câu hỏi kế (Client → Server):
"{\"action\":\"quiz_next\",\"quizId\":%d}"
Phản hồi câu hỏi (Server → Client):
"{\"action\":\"quiz_next\",\"status\":1,\"questionId\":%d,\"question\":\"%s\",\"options\":{\"A\":\"%s\",\"B\":\"%s\",\"C\":\"%s\",\"D\":\"%s\"}}"
// Hết câu hỏi:
"{\"action\":\"quiz_next\",\"status\":2}"
Gửi đáp án (Client → Server):
"{\"action\":\"quiz_answer\",\"quizId\":%d,\"questionId\":%d,\"answer\":\"%c\"}"
Phản hồi ghi nhận (Server → Client):
"{\"action\":\"quiz_answer\",\"status\":1}"
"{\"action\":\"quiz_answer\",\"status\":2,\"message\":\"%s\"}"
Kết thúc/chấm điểm (Client → Server):
"{\"action\":\"quiz_finish\",\"quizId\":%d}"
Phản hồi điểm (Server → Client):
"{\"action\":\"quiz_finish\",\"status\":1,\"score\":%d,\"correct\":%d,\"total\":%d}"
"{\"action\":\"quiz_finish\",\"status\":2,\"message\":\"%s\"}"

# Làm bài tập điền từ:
Client	Server
"Chọn kiểm tra trắc nghiệm sẽ gửi yêu cầu tới server:
\""action\"":\""send-fill-blank\""
"	"Gửi bài kiểm tra cho client gồm danh sách các câu hỏi và đáp án để chọn:
""{""
 ""\""type\"":\""fill-blank\"",""
 ""\""questionId\"":\""%s\"",""
 ""\""question\"":\""%s\"",""
 ""\""options\"":{""
 ""\""A\"":\""%s\"",""
 ""\""B\"":\""%s\"",""
 ""\""C\"":\""%s\"",""
 ""\""D\"":\""%s\""""
 ""}"" ""}"",
 q.id,q.question,q.options[0],q.options[1],q.options[2],q.options[3]


"
"Nhận câu hỏi từ server:
""{""
 ""\""type\"":\""fill-blank\"",""
 ""\""questionId\"":\""%s\"",""
 ""\""question\"":\""%s\"",""
 ""\""options\"":{""
 ""\""A\"":\""%s\"",""
 ""\""B\"":\""%s\"",""
 ""\""C\"":\""%s\"",""
 ""\""D\"":\""%s\""""
 ""}"" ""}"",
 q.id,q.question,q.options[0],q.options[1],q.options[2],q.options[3]
Gửi câu trả lời về cho server:
{""action"":""test-fill-blank"",""questionId"":%d,""answer"":""%c"",Id, answer}
"	"Server kiểm tra câu trả lời rồi gửi thông báo kết quả về cho client:
{""result"": %d, result}
"
Luồng bản tin (Làm bài tập điền từ):
1) Client mở bài điền từ → gửi fill_start với lessonId
2) Server tạo phiên (fillId) → trả status=1 + tổng số câu
3) Client yêu cầu câu tiếp theo → fill_next
4) Server trả câu hỏi điền từ (có chỗ trống) + 4 lựa chọn; Client gửi fill_answer
5) Lặp lại bước 3–4 đến hết; Client gửi fill_finish để chốt điểm; Server trả điểm/tổng kết
Thiết kế bản tin (chuỗi JSON trong C):
Bắt đầu bài (Client → Server):
"{\"action\":\"fill_start\",\"lessonId\":%d}"
Phản hồi bắt đầu (Server → Client):
"{\"action\":\"fill_start\",\"status\":1,\"fillId\":%d,\"total\":%d}"
"{\"action\":\"fill_start\",\"status\":2,\"message\":\"%s\"}"
Lấy câu hỏi kế (Client → Server):
"{\"action\":\"fill_next\",\"fillId\":%d}"
Phản hồi câu hỏi (Server → Client):
"{\"action\":\"fill_next\",\"status\":1,\"questionId\":%d,\"question\":\"%s\",\"options\":{\"A\":\"%s\",\"B\":\"%s\",\"C\":\"%s\",\"D\":\"%s\"}}"
// Hết câu hỏi:
"{\"action\":\"fill_next\",\"status\":2}"
Gửi đáp án (Client → Server):
"{\"action\":\"fill_answer\",\"fillId\":%d,\"questionId\":%d,\"answer\":\"%c\"}"
Phản hồi ghi nhận (Server → Client):
"{\"action\":\"fill_answer\",\"status\":1}"
"{\"action\":\"fill_answer\",\"status\":2,\"message\":\"%s\"}"
Kết thúc/chấm điểm (Client → Server):
"{\"action\":\"fill_finish\",\"fillId\":%d}"
Phản hồi điểm (Server → Client):
"{\"action\":\"fill_finish\",\"status\":1,\"score\":%d,\"correct\":%d,\"total\":%d}"
"{\"action\":\"fill_finish\",\"status\":2,\"message\":\"%s\"}"

# Làm sắp xếp lại câu: 
Client	Server
"Chọn kiểm tra trắc nghiệm sẽ gửi yêu cầu tới server:
\""action\"":\""send-reorder\""
"	"Gửi bài kiểm tra cho client gồm danh sách các câu hỏi và đáp án để chọn:
""{""
    ""\""type\"": \""reorder\"", ""
    ""\""questionId\"": \""%s\"", ""
    ""\""question\"": \""%s\""""
    ""}"",
    q.id,
    q.text

"
"Nhận câu hỏi từ server:
:""{""
 ""\""type\"": \""reorder\"", ""
 ""\""questionId\"": \""%s\"", ""
 ""\""question\"": \""%s\""""
 ""}"",
 q.id,
 q.text

Gửi câu trả lời về cho server:
{""action"":""test-reorder"",""questionId"":\""%s\"",""answer"":""\""%s\"",id,answer}
"	"Server kiểm tra câu trả lời rồi gửi thông báo kết quả về cho client:
{""result"": %d, result}
"
Luồng bản tin (Sắp xếp lại câu):
1) Client mở bài sắp xếp → gửi reorder_start với lessonId
2) Server tạo phiên (reorderId) → trả status=1 + tổng số câu
3) Client yêu cầu câu tiếp theo → reorder_next
4) Server trả câu hỏi kèm các mảnh câu (phân tách) để sắp xếp; Client gửi reorder_answer (thứ tự đã sắp)
5) Lặp lại bước 3–4 đến hết; Client gửi reorder_finish; Server trả điểm/tổng kết
Thiết kế bản tin (chuỗi JSON trong C):
Bắt đầu bài (Client → Server):
"{\"action\":\"reorder_start\",\"lessonId\":%d}"
Phản hồi bắt đầu (Server → Client):
"{\"action\":\"reorder_start\",\"status\":1,\"reorderId\":%d,\"total\":%d}"
"{\"action\":\"reorder_start\",\"status\":2,\"message\":\"%s\"}"
Lấy câu hỏi kế (Client → Server):
"{\"action\":\"reorder_next\",\"reorderId\":%d}"
Phản hồi câu hỏi (Server → Client):
"{\"action\":\"reorder_next\",\"status\":1,\"questionId\":%d,\"question\":\"%s\",\"parts\":[\"%s\",\"%s\",\"%s\",\"%s\"]}"
// Hết câu hỏi:
"{\"action\":\"reorder_next\",\"status\":2}"
Gửi đáp án (thứ tự đã sắp) (Client → Server):
"{\"action\":\"reorder_answer\",\"reorderId\":%d,\"questionId\":%d,\"answer\":\"%s\"}"
Phản hồi ghi nhận (Server → Client):
"{\"action\":\"reorder_answer\",\"status\":1}"
"{\"action\":\"reorder_answer\",\"status\":2,\"message\":\"%s\"}"
Kết thúc/chấm điểm (Client → Server):
"{\"action\":\"reorder_finish\",\"reorderId\":%d}"
Phản hồi điểm (Server → Client):
"{\"action\":\"reorder_finish\",\"status\":1,\"score\":%d,\"correct\":%d,\"total\":%d}"
"{\"action\":\"reorder_finish\",\"status\":2,\"message\":\"%s\"}"
Ghi chú:
parts là mảng các mảnh câu (đã xáo trộn) để người dùng sắp xếp.
answer là chuỗi thứ tự đã sắp, ví dụ: "3,1,4,2" hoặc "part3,part1,part4,part2" (tùy quy ước).
# Ghép từ:
Client	Server
"Chọn kiểm tra trắc nghiệm sẽ gửi yêu cầu tới server:
 \""action\"": \""send-match-words\""
"	"Gửi bài kiểm tra cho client gồm danh sách các câu hỏi và đáp án để chọn:{
  ""type"": ""match-words"",
  ""questionId"": ""G001"",
  ""question"": ""Ghép các từ tiếng Anh với nghĩa tiếng Việt tương ứng."",
  ""englishWords"": [""apple"", ""dog"", ""book""],
  ""vietnameseWords"": [""con chó"", ""quả táo"", ""quyển sách""]
}

"
"Nhận câu hỏi từ server:
{
  ""type"": ""match-words"",
  ""questionId"": ""G001"",
  ""question"": ""Ghép các từ tiếng Anh với nghĩa tiếng Việt tương ứng."",
  ""englishWords"": [""apple"", ""dog"", ""book""],
  ""vietnameseWords"": [""con chó"", ""quả táo"", ""quyển sách""]
}

Gửi câu trả lời về cho server:
{
""action"": ""play-match-words"",
""questionId"": ""G001"",
""question"": ""Ghép các từ tiếng Anh với nghĩa tiếng Việt tương ứng."",
""answer"": [""quả táo"",""con chó"", ""quyển sách""]
}

"	"Server kiểm tra câu trả lời rồi gửi thông báo kết quả về cho client:
{""result"": %d, result}
"
Luồng bản tin (Ghép từ):
1) Client mở bài ghép từ → gửi match_start với gameId/lessonId
2) Server tạo phiên (matchId) → trả status=1 + tổng số câu
3) Client yêu cầu câu tiếp theo → match_next
4) Server trả câu hỏi kèm 2 danh sách (englishWords, vietnameseWords) đã xáo trộn; Client ghép và gửi match_answer (mảng thứ tự đã ghép)
5) Lặp lại bước 3–4 đến hết; Client gửi match_finish; Server trả điểm/tổng kết
Thiết kế bản tin (chuỗi JSON trong C):
Bắt đầu bài (Client → Server):
"{\"action\":\"match_start\",\"gameId\":%d}"
Phản hồi bắt đầu (Server → Client):
"{\"action\":\"match_start\",\"status\":1,\"matchId\":%d,\"total\":%d}"
"{\"action\":\"match_start\",\"status\":2,\"message\":\"%s\"}"
Lấy câu hỏi kế (Client → Server):
"{\"action\":\"match_next\",\"matchId\":%d}"
Phản hồi câu hỏi (Server → Client):
"{\"action\":\"match_next\",\"status\":1,\"questionId\":\"%s\",\"question\":\"%s\",\"englishWords\":[\"%s\",\"%s\",\"%s\"],\"vietnameseWords\":[\"%s\",\"%s\",\"%s\"]}"
// Hết câu hỏi:
"{\"action\":\"match_next\",\"status\":2}"
Gửi đáp án (mảng thứ tự đã ghép) (Client → Server):
"{\"action\":\"match_answer\",\"matchId\":%d,\"questionId\":\"%s\",\"answer\":[\"%s\",\"%s\",\"%s\"]}"
Phản hồi ghi nhận (Server → Client):
"{\"action\":\"match_answer\",\"status\":1}"
"{\"action\":\"match_answer\",\"status\":2,\"message\":\"%s\"}"
Kết thúc/chấm điểm (Client → Server):
"{\"action\":\"match_finish\",\"matchId\":%d}"
Phản hồi điểm (Server → Client):
"{\"action\":\"match_finish\",\"status\":1,\"score\":%d,\"correct\":%d,\"total\":%d}"
"{\"action\":\"match_finish\",\"status\":2,\"message\":\"%s\"}"
Ghi chú:
answer là mảng các từ tiếng Việt theo thứ tự đã ghép với englishWords (ví dụ: ["quả táo","con chó","quyển sách"] ứng với ["apple","dog","book"]).
Server kiểm tra đúng bằng cách so khớp thứ tự tương ứng.
# Ghép câu:
"Chọn kiểm tra trắc nghiệm sẽ gửi yêu cầu tới server:
 \""action\"": \""send-match-sentences\""
"	"Gửi bài kiểm tra cho client gồm danh sách các câu hỏi và đáp án để chọn:
{
  {
  ""type"": ""match-sentences"",
  ""questionId"": ""S001"",
  ""question"": ""Ghép các câu tiếng Anh với bản dịch tiếng Việt tương ứng."",
  ""englishSentences"": [
    ""I am hungry."",
    ""She is a teacher."",
    ""They are playing football.""
  ],
  ""vietnameseSentences"": [
    ""Cô ấy là giáo viên."",
    ""Họ đang chơi bóng đá."",
    ""Tôi đói.""
  ]
}


"
"Nhận câu hỏi từ server:
{{ ""type"": ""match-sentences"",
 ""questionId"": ""S001"",
 ""question"": ""Ghép các câu tiếng Anh với bản dịch tiếng Việt tương ứng."",
 ""englishSentences"": [
 ""I am hungry."", ""She is a teacher."", ""They are playing football.""
 ],
 ""vietnameseSentences"": [
 ""Cô ấy là giáo viên."",""Họ đang chơi bóng đá."",""Tôi đói.""
 ]}
Gửi câu trả lời về cho server:
{
""action"": ""play-match-sentences"",
""questionId"": ""G001"",
""question"": ""Ghép các câu tiếng Anh với bản dịch tiếng Việt tương ứng."",
""answer"": [""Tôi đói."",""Cô ấy là giáo viên."",""Họ đang chơi bóng đá.""]
}

"	"Server kiểm tra câu trả lời rồi gửi thông báo kết quả về cho client:
{""result"": %d, result}
"
Luồng bản tin (Ghép câu):
1) Client mở bài ghép câu → gửi match_sent_start với gameId/lessonId
2) Server tạo phiên (matchSentId) → trả status=1 + tổng số câu
3) Client yêu cầu câu tiếp theo → match_sent_next
4) Server trả câu hỏi kèm 2 danh sách (englishSentences, vietnameseSentences) đã xáo trộn; Client ghép và gửi match_sent_answer (mảng thứ tự đã ghép)
5) Lặp lại bước 3–4 đến hết; Client gửi match_sent_finish; Server trả điểm/tổng kết
Thiết kế bản tin (chuỗi JSON trong C):
Bắt đầu bài (Client → Server):
"{\"action\":\"match_sent_start\",\"gameId\":%d}"
Phản hồi bắt đầu (Server → Client):
"{\"action\":\"match_sent_start\",\"status\":1,\"matchSentId\":%d,\"total\":%d}"
"{\"action\":\"match_sent_start\",\"status\":2,\"message\":\"%s\"}"
Lấy câu hỏi kế (Client → Server):
"{\"action\":\"match_sent_next\",\"matchSentId\":%d}"
Phản hồi câu hỏi (Server → Client):
"{\"action\":\"match_sent_next\",\"status\":1,\"questionId\":\"%s\",\"question\":\"%s\",\"englishSentences\":[\"%s\",\"%s\",\"%s\"],\"vietnameseSentences\":[\"%s\",\"%s\",\"%s\"]}"
// Hết câu hỏi:
"{\"action\":\"match_sent_next\",\"status\":2}"
Gửi đáp án (mảng thứ tự đã ghép) (Client → Server):
"{\"action\":\"match_sent_answer\",\"matchSentId\":%d,\"questionId\":\"%s\",\"answer\":[\"%s\",\"%s\",\"%s\"]}"
Phản hồi ghi nhận (Server → Client):
"{\"action\":\"match_sent_answer\",\"status\":1}"
"{\"action\":\"match_sent_answer\",\"status\":2,\"message\":\"%s\"}"
Kết thúc/chấm điểm (Client → Server):
"{\"action\":\"match_sent_finish\",\"matchSentId\":%d}"
Phản hồi điểm (Server → Client):
"{\"action\":\"match_sent_finish\",\"status\":1,\"score\":%d,\"correct\":%d,\"total\":%d}"
"{\"action\":\"match_sent_finish\",\"status\":2,\"message\":\"%s\"}"
Ghi chú:
answer là mảng các câu tiếng Việt theo thứ tự đã ghép với englishSentences (ví dụ: ["Tôi đói.","Cô ấy là giáo viên.","Họ đang chơi bóng đá."] ứng với ["I am hungry.","She is a teacher.","They are playing football."]).
Server kiểm tra bằng cách so khớp thứ tự tương ứng.
# Ghép tranh:
Client	Server
"Chọn kiểm tra trắc nghiệm sẽ gửi yêu cầu tới server:
 \""action\"": \""send-match-picture\""
"	"Gửi bài kiểm tra cho client gồm danh sách các câu hỏi và đáp án để chọn:
{
  {
  ""type"": ""match-picture"",
  ""questionId"": ""S001"",
  ""question"": ""Ghép ảnh sau với từ tiếng Anh tương ứng."",
  ""englishSentences"": [
    ""rain"",
    ""sun"",
    ""cloud""
  ],
  ""pictureFile"": ""picture.png""
}


"
"Nhận câu hỏi từ server:
{
 {
 ""type"": ""match-picture"",
 ""questionId"": ""S001"",
 ""question"": ""Ghép ảnh sau với từ tiếng Anh tương ứng."",
 ""englishSentences"": [
 ""rain"",
 ""sun"",
 ""cloud""
 ],
 ""pictureFile"": ""picture.png""
}

Gửi câu trả lời về cho server:
{
""action"": ""play-match-picture"",
""questionId"": ""G001"",
""question"": ""Ghép ảnh sau với từ tiếng Anh tương ứng."",
""answer"": ""sun""
}

"	"Server kiểm tra câu trả lời rồi gửi thông báo kết quả về cho client:
{""result"": %d, result}
"
Luồng bản tin (Ghép tranh):
1) Client mở bài ghép tranh → gửi match_pic_start với gameId/lessonId
2) Server tạo phiên (matchPicId) → trả status=1 + tổng số câu
3) Client yêu cầu câu tiếp theo → match_pic_next
4) Server trả câu hỏi kèm ảnh (pictureFile/URL) và danh sách từ tiếng Anh (englishWords); Client chọn từ và gửi match_pic_answer
5) Lặp lại bước 3–4 đến hết; Client gửi match_pic_finish; Server trả điểm/tổng kết
Thiết kế bản tin (chuỗi JSON trong C):
Bắt đầu bài (Client → Server):
"{\"action\":\"match_pic_start\",\"gameId\":%d}"
Phản hồi bắt đầu (Server → Client):
"{\"action\":\"match_pic_start\",\"status\":1,\"matchPicId\":%d,\"total\":%d}"
"{\"action\":\"match_pic_start\",\"status\":2,\"message\":\"%s\"}"
Lấy câu hỏi kế (Client → Server):
"{\"action\":\"match_pic_next\",\"matchPicId\":%d}"
Phản hồi câu hỏi (Server → Client):
"{\"action\":\"match_pic_next\",\"status\":1,\"questionId\":\"%s\",\"question\":\"%s\",\"pictureFile\":\"%s\",\"englishWords\":[\"%s\",\"%s\",\"%s\"]}"
// Hết câu hỏi:
"{\"action\":\"match_pic_next\",\"status\":2}"
Gửi đáp án (từ tiếng Anh đã chọn) (Client → Server):
"{\"action\":\"match_pic_answer\",\"matchPicId\":%d,\"questionId\":\"%s\",\"answer\":\"%s\"}"
Phản hồi ghi nhận (Server → Client):
"{\"action\":\"match_pic_answer\",\"status\":1}"
"{\"action\":\"match_pic_answer\",\"status\":2,\"message\":\"%s\"}"
Kết thúc/chấm điểm (Client → Server):
"{\"action\":\"match_pic_finish\",\"matchPicId\":%d}"
Phản hồi điểm (Server → Client):
"{\"action\":\"match_pic_finish\",\"status\":1,\"score\":%d,\"correct\":%d,\"total\":%d}"
"{\"action\":\"match_pic_finish\",\"status\":2,\"message\":\"%s\"}"
Ghi chú:
pictureFile là URL hoặc đường dẫn ảnh (ví dụ: "picture.png" hoặc "https://example.com/pics/rain.png"). Client tự tải ảnh để hiển thị.
answer là từ tiếng Anh đã chọn (ví dụ: "sun", "rain", "cloud"). Server so sánh với đáp án đúng của câu hỏi.
# Thêm trò chơi (Admin-giáo viên):
Admin	Server
"Gửi yêu cầu thêm trò chơi mới:
{\""action\"": \""addGame\"", \""gameType\"": \""reorder\"", \""data\"": [{\""word\"": \""Cat\"", \""match\"": \""Con mèo\""}, {\""word\"": \""Dog\"", \""match\"": \""Con chó\""}]} 
"	"1. Kiểm tra action, nếu là addGame.
2. Phân tích data và lưu vào CSDL (bảng Games hoặc Game_Questions).
3. Trả về status = 1 (Thêm thành công).
4. Nếu lỗi (ví dụ data sai định dạng), trả về status = 0.

"
"Nhận response từ server:
Nếu là 1 thì thông báo ""Game added successfully"".
Nếu là 0 thì thông báo ""An error occurred."".

"	"

"
Luồng bản tin (Admin thêm trò chơi):
1) Admin chọn loại trò chơi và nhập dữ liệu → gửi add_game với gameType và data
2) Server kiểm tra quyền admin, validate gameType và cấu trúc data
3) Server lưu vào CSDL (bảng Games/Game_Questions)
4) Server trả status=1 (thành công) kèm gameId; nếu lỗi trả status=2 (hoặc 0 theo quy ước hiện tại)
5) Admin nhận phản hồi và hiển thị thông báo tương ứng

Thiết kế bản tin (chuỗi JSON trong C):
- Gửi yêu cầu thêm trò chơi (Admin → Server):
  "{\"action\":\"add_game\",\"gameType\":\"%s\",\"data\":[{\"word\":\"%s\",\"match\":\"%s\"},{\"word\":\"%s\",\"match\":\"%s\"}]}"
  // Ví dụ: gameType = "match-words", "match-sentences", "match-picture", "reorder"
- Phản hồi thêm trò chơi (Server → Admin):
  "{\"action\":\"add_game\",\"status\":1,\"gameId\":%d,\"message\":\"Game added successfully\"}"
  "{\"action\":\"add_game\",\"status\":2,\"message\":\"%s\"}"
  // Hoặc nếu giữ quy ước hiện tại: status=0 cho lỗi
  "{\"action\":\"add_game\",\"status\":0,\"message\":\"%s\"}"

Ghi chú:
- `gameType` có thể là: "match-words", "match-sentences", "match-picture", "reorder".
- `data` là mảng các cặp từ/câu cần ghép, định dạng tùy theo `gameType`.
- Nên thống nhất: dùng status=1 (thành công) và status=2 (lỗi) thay vì 0 để nhất quán với toàn bộ hệ thống.
# Chấm điểm (viết đoạn văn, phần nói của học viên)
Admin	Server
"Bước 1: Admin yêu cầu lấy danh sách bài chưa chấm:
{\""action\"": \""getPendingSubmissions\""}
Bước 2: Admin bấm vào một bài (ví dụ: submissionId 101). Gửi yêu cầu lấy chi tiết:
{\""action\"": \""getSubmissionDetail\"", \""submissionId\"": 101}
Bước 3: Admin chấm điểm và nhập phản hồi. Gửi yêu cầu lưu điểm:
{\""action\"": \""submitGrade\"", \""submissionId\"": 101, \""score\"": 8.0, \""feedback\"": \""Bài viết tốt, chú ý lỗi ngữ pháp...\""}



"	"Bước 1:Truy vấn CSDL, tìm các bài nộp (ví dụ: bài tập viết, nói) có trạng thái ""chờ chấm"". Trả về danh sách:
{\""status\"": 1, \""data\"": [{\""submissionId\"": 101, \""user\"": \""userA\"", \""lessonTitle\"": \""Bài 2: Gia đình\""},]}
Bước 2: Truy vấn CSDL lấy nội dung bài làm của submissionId 101.Trả về:
{\""status\"": 1, \""data\"": {\""question\"": \""Hãy viết về gia đình bạn...\"", \""answer\"": \""Bài làm của userA...\""}}
Bước 3: Kiểm tra action là submitGrade.Cập nhật điểm (score) và phản hồi (feedback) cho submissionId 101 trong CSDL.Cập nhật trạng thái bài nộp thành ""đã chấm"".
"
"Nhận response từ server:
Nếu là 1 thì thông báo ""Scored successfully"".

"	"

"
Luồng bản tin (Chấm điểm):
1) Admin yêu cầu danh sách bài chưa chấm → gửi get_pending_submissions
2) Server truy vấn CSDL → trả danh sách (submissionId, user, lessonTitle)
3) Admin chọn một bài → gửi get_submission_detail với submissionId
4) Server trả chi tiết (question, answer) → Admin chấm điểm và nhập phản hồi → gửi submit_grade với score và feedback
5) Server cập nhật CSDL và trả status; Admin nhận phản hồi và hiển thị thông báo
Thiết kế bản tin (chuỗi JSON trong C):
Lấy danh sách bài chưa chấm (Admin → Server):
"{\"action\":\"get_pending_submissions\"}"
Phản hồi danh sách (Server → Admin):
"{\"action\":\"get_pending_submissions\",\"status\":1,\"data\":[{\"submissionId\":%d,\"user\":\"%s\",\"lessonTitle\":\"%s\"}]}"
"{\"action\":\"get_pending_submissions\",\"status\":2,\"message\":\"%s\"}"
Lấy chi tiết bài (Admin → Server):
"{\"action\":\"get_submission_detail\",\"submissionId\":%d}"
Phản hồi chi tiết (Server → Admin):
"{\"action\":\"get_submission_detail\",\"status\":1,\"data\":{\"question\":\"%s\",\"answer\":\"%s\"}}"
"{\"action\":\"get_submission_detail\",\"status\":2,\"message\":\"%s\"}"
Nộp điểm (Admin → Server):
"{\"action\":\"submit_grade\",\"submissionId\":%d,\"score\":%f,\"feedback\":\"%s\"}"
Phản hồi chấm điểm (Server → Admin):
"{\"action\":\"submit_grade\",\"status\":1,\"message\":\"Scored successfully\"}"
"{\"action\":\"submit_grade\",\"status\":2,\"message\":\"%s\"}"
Ghi chú:
score là số thực (ví dụ: 8.0, 8.5).
feedback là nhận xét của giáo viên (có thể dài, cần escape đúng trong chuỗi JSON C).
Server cập nhật trạng thái bài nộp thành "đã chấm" sau khi submit_grade thành công