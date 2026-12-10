# Model chạy trong trình duyệt

- `yolo26s.onnx`: YOLO26s pretrained trên COCO của Ultralytics (giấy phép AGPL-3.0), xuất bằng
  `YOLO("yolo26s.pt").export(format="onnx", imgsz=1280, dynamic=True, simplify=True, opset=17)`.
  Đầu ra thô `[1, 84, anchors]`; trang demo tự chạy NMS (conf 0,05, IoU 0,7, tối đa 300 box) giống `src/infer.py`.
- `model.json`: cấu hình trang demo đọc khi chạy. `classes` đổi chỉ số class của model sang 6 class BDD100K
  theo `class_map.yaml`.

Đổi sang model fine-tuned: xuất `best.pt` cùng lệnh trên, chép vào thư mục này, sửa `file`, `name` và `classes`
trong `model.json` (model fine-tuned 6 class: `{"0": "person", "1": "car", "2": "truck", "3": "bus", "4": "bike", "5": "motor"}`,
kiểm tra lại thứ tự trong `model.names`).
