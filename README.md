# Session 14 - Bài 4: Bảng điều khiển động (Variables)

## 1. Tạo biến `instance` loại `Query` trong Dashboard
1. Mở Dashboard trên Grafana (`http://localhost:3000`), nhấn biểu tượng **Settings** (bánh răng) ở góc trên bên phải.
2. Chọn mục **Variables** ở menu bên trái và nhấn **Add variable** (hoặc **New**).
3. Cấu hình thông số chính:
   * **Type:** chọn `Query`
   * **Name:** nhập `instance`
   * **Label:** có thể nhập `Server / Instance` (tùy chọn)
   * **Data source:** chọn **Prometheus**
4. Nhấn **Run query** để kiểm tra danh sách server trả về bên dưới mục **Preview of values**, sau đó nhấn **Apply** và **Save dashboard**.

---

## 2. Câu truy vấn PromQL lấy danh sách máy chủ chạy Node Exporter
Trong ô **Query** của biến `instance`, sử dụng hàm `label_values()`:

```promql
label_values(node_uname_info, instance)