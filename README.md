# AI-Week-7 — Giới thiệu Trí tuệ nhân tạo (UET - ĐHQGHN)

Dự án thực hành **Bài tập Week 7** môn *Giới thiệu Trí tuệ nhân tạo* (UET.AI2010), Trường Đại học Công nghệ – ĐHQGHN.

## 1. Cấu trúc thư mục

```text
AI-Week-7/
├── code/                    # 14 chương trình Python gốc của giảng viên
├── data/                    # 3 bộ dữ liệu gốc (iris.csv, diem_thi.csv, khach_hang.csv)
├── gen_data.py              # Script sinh lại dữ liệu gốc (seed cố định)
├── Week_7.ipynb             # Jupyter Notebook tổng hợp code, kết quả chạy và thảo luận
├── README.md                # Tài liệu giới thiệu dự án
├── requirements.txt         # Danh sách thư viện Python cần thiết
├── .gitignore               # Bỏ qua file tạm khi đẩy lên GitHub
└── Bao_cao_Week_7.pdf       # Báo cáo kết quả thực hành
```

## 2. Hướng dẫn cài đặt thư viện

```bash
pip install -r requirements.txt
```

## 3. Hướng dẫn chạy chương trình

Chạy từng file Python từ thư mục gốc `AI-Week-7/`:

```bash
python code/01_linreg.py
python code/02_gradient_descent.py
# ... tương tự đến 14_regularization.py
```

Hoặc mở trực tiếp file `Week_7.ipynb` bằng Jupyter Notebook / VS Code (đã lưu sẵn toàn bộ kết quả chạy).

## 4. Tóm tắt kết quả thực nghiệm chính

| STT | Tệp mã nguồn | Thuật toán / Nội dung | Kết quả nổi bật |
|---|---|---|---|
| 1 | `01_linreg.py` | Hồi quy tuyến tính | Hệ số `[0.88, -0.27]`, `RMSE = 0.71`, `R2 = 0.897` |
| 2 | `02_gradient_descent.py` | Hạ gradient (MSE) | `epoch 1500: MSE = 0.652`, `w = 0.873`, `b = 0.915` |
| 3 | `03_logistic.py` | Hồi quy logistic | `Accuracy = 0.867` |
| 4 | `04_knn_scratch.py` | k-NN tự cài đặt (`k=5`) | `Accuracy = 0.978` trên Iris |
| 5 | `05_tree.py` | Cây quyết định (`depth=3`) | `Accuracy = 0.933` trên Iris |
| 6 | `06_kmeans_scratch.py` | Phân cụm k-means (`k=3`) | Hội tụ sau 8 vòng lặp, kích thước `[50, 60, 40]` |
| 7 | `07_qlearning.py` | Học tăng cường Q-learning | Tìm đường tránh bẫy `(1,2)` về đích `(3,3)` |
| 8 | `08_perceptron.py` | Perceptron (cổng logic) | AND `1.00`, OR `1.00`, XOR `0.50` |
| 9 | `09_forward_backward.py` | Lan truyền tới & ngược | `h=[0.646, 0.668]`, `p=0.542`, `L=0.21` |
| 10 | `10_mlp_scratch.py` | MLP `2-4-1` giải XOR | `loss = 0.0006`, dự đoán `[0.02, 0.98, 0.98, 0.03]` |
| 11 | `11_moons.py` | So sánh trên `make_moons` | k-NN `0.950`, MLP `0.942`, Logistic & Cây `0.908` |
| 12 | `12_digits.py` | MLP nhận dạng chữ số `8×8` | Train `1.000`, Test `0.976` |
| 13 | `13_conv.py` | Tích chập Sobel `3×3` | Ảnh `(8,8)` → bản đồ đặc trưng `(6,6)` |
| 14 | `14_regularization.py` | Điều chuẩn mạng nơ-ron | Không ĐC `0.850`, Weight decay `0.858`, Early stopping `0.800` |
