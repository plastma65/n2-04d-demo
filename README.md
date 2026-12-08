# N2-04D: QC nhãn ảnh camera hành trình có model hỗ trợ

Trang demo của nhóm #032 PurpleLoop (AI20K Build Phase, Cohort 5A).

**Xem trang:** https://plastma65.github.io/n2-04d-demo/

Công cụ so nhãn người gán với dự đoán của model YOLO26s (fine-tune trên BDD100K), xếp ảnh đáng ngờ nhất lên đầu hàng đợi để reviewer soát ít ảnh mà bắt được nhiều lỗi. Vì lỗi thật trong bộ nhãn không ai biết trước, nhóm cố ý cài lỗi đã biết theo 4 kiểu (lỗi ngẫu nhiên, xoá người nhỏ và ban đêm, lỗi khó phát hiện, lệch box) để đo công cụ bắt lại được bao nhiêu khi soát 5%, 10%, 20%, 50% ảnh.

Trang là HTML tĩnh, dữ liệu tính sẵn trong các file `.js`; tiến độ review chỉ lưu trong trình duyệt của người xem. Mã nguồn công cụ nằm ở repo riêng của nhóm.

Dữ liệu: nhãn và ảnh lấy từ [BDD100K](https://bdd-data.berkeley.edu/) (Berkeley DeepDrive), dùng cho mục đích học tập, phi thương mại. Trang chỉ chứa tọa độ box và số liệu thống kê, không chứa ảnh.
