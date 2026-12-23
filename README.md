# Phân loại hoa Iris

Nếu biết chiều dài và chiều rộng của cánh hoa và đài hoa, máy có đoán được loài hoa không? Notebook dùng 150 mẫu Iris có sẵn trong scikit-learn để thử câu hỏi này.

## Chạy trong VS Code

1. Mở thư mục dự án trong VS Code. Cài hai extension **Python** và **Jupyter** nếu máy chưa có.
2. Nếu vừa tải từ GitHub, mở PowerShell trong thư mục dự án và cài môi trường Python 3.12.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

3. Mở [iris.ipynb](iris.ipynb). Bấm **Select Kernel** và chọn Python trong `.venv`. Bấm **Run All** để xem hết kết quả hoặc nhấn **Shift + Enter** để chạy từng ô.

Bản trên máy đã có `.venv`, nên bạn có thể mở notebook ngay.

## Mình học được gì từ bài này?

Bốn số đo là đầu vào `X`. Loài hoa đã biết là nhãn `y`. Notebook dùng 120 mẫu để học và 30 mẫu để kiểm tra, mỗi loài có 10 mẫu trong phần kiểm tra.

KNN đoán loài bằng cách xem những mẫu có số đo gần nhất. Trong lần chạy này, nó dùng 3 hàng xóm. Logistic Regression là mô hình thứ hai để đối chiếu.

| Cách đoán | Đúng trên 30 mẫu |
| --- | ---: |
| Luôn đoán cùng một loài | 10 |
| KNN | 28 |
| Logistic Regression | 28 |

KNN đoán nhầm 2 bông Virginica thành Versicolor. Bạn có thể tìm hai bông đó ở bảng bên dưới biểu đồ trong notebook. Tập kiểm tra chỉ có 30 mẫu, nên một lần đoán sai đã làm tỷ lệ đúng thay đổi khoảng 3,3 điểm phần trăm.

Ở ô cuối, bộ số đo `[5.0, 3.4, 1.5, 0.2]` cm cho kết quả **Setosa**. Thử đổi chiều dài cánh hoa rồi chạy lại ô đó xem máy đoán gì.
