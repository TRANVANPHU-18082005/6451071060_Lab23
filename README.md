# 6451071060_Lab23 — Khai phá dữ liệu (Bài thực hành Buổi 3)

- **Sinh viên thực hiện:** Trần Văn Phú
- **MSSV:** 6451071060
- **GVHD:** Ths. Nguyễn Thiện Dương
- **Repository:** https://github.com/TRANVANPHU-18082005/6451071060_Lab23

## Cấu trúc thư mục

```text
6451071060_Lab23/
├── 6451071060_LAB3_Bai1.ipynb              # Bài 1 (Trang 1-4): Iris (DT, NB, KNN, Neural Network)
├── 6451071060_LAB3_Bai2.ipynb              # Bài 2 (Trang 5-7): MNIST Neural Network (train/val/test)
├── 6451071060_LAB3_Bai3.ipynb              # Bài 3 (Trang 7-8): MNIST Neural Network (10-Fold CV)
├── 6451071060_LAB3_Bai4.ipynb              # Bài 4 (Trang 9): Iris Neural Network (10-Fold CV)
├── 6451071060_LAB3_Bai2_Trang18_19.ipynb   # Bài 2 (Trang 18-19): Mall Customers (k-Means 2D & 3D)
├── 6451071060_LAB3_Bai5_Trang26.ipynb      # Bài 5 (Trang 26): MNIST/Digits k-Means
├── 6451071060_LAB3_Bai6.ipynb              # Bài 6 (Trang 26-28): Nén màu ảnh 32 màu bằng k-Means
├── 6451071060_LAB3_Bai5_Trang29.ipynb      # Bài 5 (Trang 29): Breast Cancer Wisconsin k-Means
├── 6451071060_BaoCao_LAB3.docx             # Báo cáo Word hoàn chỉnh theo Template Buổi 3
├── compressed_img2.png                     # Ảnh kết quả sau khi giảm còn 32 màu
├── dataset/                                # Mall_Customers.csv, breast_cancer/wdbc.data, dog.png
└── README.md
```

## Tóm tắt kết quả thực nghiệm

| Bài | Nội dung | Kết quả chính |
| --- | --- | --- |
| **Bài 1 (Trang 1–4)** | Iris (`DT`, `NB`, `KNN`, `NN`) | DT: `93.33%`, NB: `96.67%`, KNN: `93.33%`, **NN (Keras 100 epochs): `96.67%`** |
| **Bài 2 (Trang 5–7)** | MNIST NN (train/val 8:2) | Test Accuracy: **`97.46%`** |
| **Bài 3 (Trang 7–8)** | MNIST NN (10-Fold CV) | Mean Val Acc: **`97.40%`** (Std `0.0026`), Best Fold 1 (`97.85%`), Test Acc: **`97.60%`** |
| **Bài 4 (Trang 9)** | Iris NN (10-Fold CV) | Mean Acc: **`96.00%`**, Prec: `96.52%`, Rec: `96.00%`, F1: `95.51%`, dự đoán đúng 3 mẫu mới |
| **Bài 2 (Trang 18–19)** | Mall Customers (`k-Means`) | Silhouette: `(Age, Score) k=4`=`0.4997`, `(Income, Score) k=5`=`0.5539`, 3D `k=6`=`0.4523` |
| **Bài 5 (Trang 26)** | MNIST/Digits (`k-Means`) | Accuracy (sau ánh xạ Hungary): **`79.35%`**, ARI: `0.6669` |
| **Bài 6 (Trang 26–28)** | Giảm màu ảnh (`k=32`) | Dung lượng giảm **`356.5 KB → 82.9 KB`** (-76.7%) |
| **Bài 5 (Trang 29)** | Breast Cancer Wisconsin (`k-Means`) | Accuracy: **`90.51%`**, Silhouette: `0.3434` |
