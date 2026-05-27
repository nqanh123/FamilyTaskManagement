# Các chức năng cá nhân
Các chức năng cá nhân gồm có:
-	Xem công việc được giao theo lịch
-	Chatbot AI
-	Xem báo cáo thống kê công việc cá nhân
-	Quản lý công việc

# Các file cá nhân
| File | Mô tả Chức năng |
|------|-----------------|
| [**MyTaskAdapter.java**](app/src/main/java/com/tngoc/familytaskapp/ui/task/MyTaskAdapter.java) | Hiển thị danh sách công việc cá nhân (My Tasks). Xử lý hiển thị tiêu đề, thời gian (deadline hoặc repeat), trạng thái (Done/Pending/Doing) với màu sắc khác nhau, icon repeat và click listener. |
| [**MyTasksFragment.java**](app/src/main/java/com/tngoc/familytaskapp/ui/task/MyTasksFragment.java) | Fragment hiển thị lịch cá nhân dạng calendar strip ngang (5 ngày) và danh sách task cá nhân. Lắng nghe realtime Firestore collectionGroup tasks của user hiện tại, lọc task theo ngày đã chọn trên lịch, hỗ trợ chuyển tuần và navigate sang TaskDetail/WorkReport. |
| [**TaskViewModel.java**](app/src/main/java/com/tngoc/familytaskapp/ui/task/TaskViewModel.java) | ViewModel quản lý toàn bộ logic nghiệp vụ Task (load, create, update, delete, update status). Chứa các MutableLiveData cho danh sách task, chi tiết task, repeat settings và callback OnTaskActionListener. |
| [**CalendarAdapter.java**](app/src/main/java/com/tngoc/familytaskapp/ui/task/CalendarAdapter.java) | Adapter RecyclerView ngang hiển thị calendar strip 5 ngày. Hỗ trợ chọn/bỏ chọn nhiều ngày, chuyển tuần trước/sau, highlight ngày được chọn, tính majority month/year để callback. |
| [**TaskDetailFragment.java**](app/src/main/java/com/tngoc/familytaskapp/ui/task/TaskDetailFragment.java) | Fragment xem chi tiết một task (title, description, status, dates, points, assignees, creator). Hỗ trợ edit, update status, điều chỉnh reward points, gửi notification. |
| [**CreateTaskFragment.java**](app/src/main/java/com/tngoc/familytaskapp/ui/task/CreateTaskFragment.java) | Fragment tạo mới hoặc chỉnh sửa task. Xử lý input name/desc, Material Date/Time Picker, repeat toggle, assignee AutoCompleteTextView, lưu repeat settings từ TaskViewModel. |
| [**WorkReportFragment.java**](app/src/main/java/com/tngoc/familytaskapp/ui/task/WorkReportFragment.java) | Fragment báo cáo thống kê công việc cá nhân (weekly/monthly tasks, total work time, Pie/Bar/Line charts). Lắng nghe realtime collectionGroup tasks và hiển thị bằng MPAndroidChart. |
| [**ChatHistoryAdapter.java**](app/src/main/java/com/tngoc/familytaskapp/ui/chatbot/ChatHistoryAdapter.java) | Adapter RecyclerView hiển thị lịch sử các đoạn chat với AI. Hỗ trợ click để load đoạn chat cũ. |
| [**ChatMessageAdapter.java**](app/src/main/java/com/tngoc/familytaskapp/ui/chatbot/ChatMessageAdapter.java) | Adapter RecyclerView hiển thị tin nhắn chat (phân biệt user và bot). |
| [**ChatBotFragment.java**](app/src/main/java/com/tngoc/familytaskapp/ui/chatbot/ChatBotFragment.java) | Fragment giao diện ChatBot hoàn chỉnh (tin nhắn, lịch sử ngang, input, progress bar). Kết nối ChatBotViewModel. |
| [**ChatBotViewModel.java**](app/src/main/java/com/tngoc/familytaskapp/ui/chatbot/ChatBotViewModel.java) | ViewModel quản lý toàn bộ logic ChatBot: load context data, gọi Gemini AI với system prompt chi tiết, quản lý history/message. |
| [**Task.java**](app/src/main/java/com/tngoc/familytaskapp/data/model/Task.java) | Model đại diện cho Task (Firestore). Chứa tất cả fields bao gồm repeat config, timestamps, assignedToIds… |
| [**ChatHistory.java**](app/src/main/java/com/tngoc/familytaskapp/data/model/ChatHistory.java) | Model cho lịch sử chat (historyId, header, timestamp). |
| [**ChatMessage.java**](app/src/main/java/com/tngoc/familytaskapp/data/model/ChatMessage.java) | Model cho tin nhắn chat (messageId, userId, content, time). |
| **Các file XML** | Các file layout XML định nghĩa giao diện (CardView, RecyclerView, Material components, charts). Không chứa logic Java. |
