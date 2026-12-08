# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Không có (làm một mình, không tham gia thảo luận theo bàn)
- Thành viên và ngành: Đỗ Minh Hiếu — HR / tuyển dụng (làm một mình)

> **Làm một mình.** Theo RUBRIC, phần A chỉ có dòng ngành của tôi, phần B rút ra từ hai case của tôi; kết luận chỉ so sánh **trong** ngành HR, không so được giữa các ngành.

## A · Tổng hợp theo ngành

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Đỗ Minh Hiếu) | Cao: AI lọc CV thường quyết định ai đi tiếp, chạm thẳng tới cơ hội việc làm; ứng viên không biết hồ sơ do máy chấm nên khó phản đối | Opportunity loss · Dignity loss (cả 2 case); Financial loss (case 1) | Case 1: System message / luật nghiệp vụ (giả thuyết). Case 2: Model / dữ liệu huấn luyện (giả thuyết) | Recruiter đọc lại mọi hồ sơ bị AI loại trước khi gửi thư từ chối, có quyền gạt; HR / pháp chế kiểm tỷ lệ đậu theo tuổi, giới tính trước khi bật công cụ và mỗi quý |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Chỉ có một ngành nên không so được giữa các ngành. Trong HR, high stakes **Cao** vì cả hai case đều là phần mềm loại hoặc không gợi ý hồ sơ trước khi có người xem, chạm tới cơ hội việc làm | iTutorGroup loại tự động ứng viên lớn tuổi (Hiếu — HR); Mobley v. Workday (Hiếu — HR) |
| Harm nào hay lặp lại? | **Opportunity loss** và **dignity loss** lặp lại ở cả hai case: ứng viên lớn tuổi mất cơ hội vì tuổi, không phải vì năng lực | iTutorGroup: 200 ứng viên bị từ chối vì tuổi (Hiếu — HR); Mobley v. Workday: tòa mô tả thiệt hại là mất quyền cạnh tranh bình đẳng (Hiếu — HR) |
| Layer nào hay bắt đầu lỗi? | **Chưa kết luận được, cả hai đều là giả thuyết** và khác nhau: case 1 nghiêng về luật do người cấu hình, case 2 nghiêng về model / dữ liệu huấn luyện. Điểm chung: cả hai thiếu lớp kiểm tra (safety system) phát hiện việc loại theo tuổi | iTutorGroup (Hiếu — HR); Mobley v. Workday (Hiếu — HR) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | HR cần human review **trước** khi từ chối, và kiểm tỷ lệ loại theo nhóm tuổi, vì lỗi lặp lại trên mọi hồ sơ: case 1 bị kiện sau khi đã loại 200 người, case 2 có tới 1,1 tỷ đơn bị từ chối qua công cụ. Sai một lần là cả loạt ứng viên mất cơ hội và khó sửa lại | iTutorGroup (Hiếu — HR); Mobley v. Workday (Hiếu — HR) |
