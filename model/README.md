# Model chạy trong trình duyệt

- `yolo26s_ft.onnx` (đang dùng): YOLO26s fine-tune trên 4.750 ảnh BDD100K train, checkpoint `best.pt` epoch 33
  của Nguyễn Tấn Dũng (PR #18 repo A-032), xuất cùng lệnh bên dưới. Đầu ra `[1, 10, anchors]`, 6 class theo `model.names`:
  person, car, truck, bus, bike, motor. Kiểm tra: trên 5 ảnh val, box và class trùng khớp `data/preds_ft.json`.
- `yolo26s.onnx` (bản cũ, giữ để quay lại nhanh): YOLO26s pretrained trên COCO của Ultralytics (giấy phép AGPL-3.0), xuất bằng
  `YOLO("yolo26s.pt").export(format="onnx", imgsz=1280, dynamic=True, simplify=True, opset=17)`.
  Đầu ra thô `[1, 84, anchors]`; trang demo tự chạy NMS (conf 0,05, IoU 0,7, tối đa 300 box) giống `src/infer.py`.
- `model.json`: cấu hình trang demo đọc khi chạy. `classes` đổi chỉ số class của model sang 6 class BDD100K
  theo `class_map.yaml`.

Quay lại model pretrained: sửa `model.json` thành `"file": "yolo26s.onnx"`, `"name": "YOLO26s pretrained (COCO)"`,
`"classes": {"0": "person", "1": "bike", "2": "car", "3": "motor", "5": "bus", "7": "truck"}`.

Đổi sang model fine-tuned khác: xuất `best.pt` cùng lệnh trên, chép vào thư mục này, sửa `file`, `name` và `classes`
trong `model.json` (model fine-tuned 6 class: `{"0": "person", "1": "car", "2": "truck", "3": "bus", "4": "bike", "5": "motor"}`,
kiểm tra lại thứ tự trong `model.names`).
