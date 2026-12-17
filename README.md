# UAS Machine Learning: K-Means, PCA, & Q-Learning

- **Nama:** Syarip Muhamad Kautsar
- **NIM:** 241011400494
- **Kelas:** Reg B
- **random_state:** 94

## Ringkasan Hasil

| Bagian | Hasil |
|---|---|
| A. K-Means (Kopi) | K = 4, silhouette 0,633, inertia 23,69 |
| B. PCA (Smartphone) | PC1 44,52% + PC2 34,43% = 78,95% |
| B. K-Means pada PCA | K = 4, silhouette 0,709, berbeda 3 data dari model 7 fitur |
| C. Q-Learning | 10 langkah, total reward 11, menghindari lumpur |
| Bonus | Hasil hampir sama dengan scikit-learn |

Jalur Q-Learning: (0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0)

## Cara Menjalankan

Buka `tugas_UAS.ipynb`, lalu pilih *Run All*. Library: `numpy`, `pandas`, `matplotlib`, dan `scikit-learn` (hanya untuk bonus).
