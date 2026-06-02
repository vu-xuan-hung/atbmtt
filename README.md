# 🔐 Ứng dụng Chữ ký số RSA (Giao diện 2 cột)

> **Môn học:** An toàn và Bảo mật Thông tin  
> **Chủ đề:** Ứng dụng demo thuật toán Chữ ký số RSA  
> **Công nghệ:** Python 3.10+ · PyQt6 · hashlib · python-docx

Ứng dụng được thiết kế theo giao diện 2 cột đơn giản (Người gửi - Người nhận), mô phỏng trực quan quá trình trao đổi khóa, ký số và xác thực chữ ký.

---

## 📁 Cấu trúc dự án

```text
rsa_app/
├── main.py                  # Điểm khởi động ứng dụng
├── requirements.txt         # Danh sách thư viện cần cài
├── core/
│   └── rsa_engine.py        # Lõi thuật toán RSA (tự implement)
├── utils/
│   └── file_manager.py      # Lưu/đọc file .txt và .docx
└── ui/
    └── main_window.py       # Cửa sổ chính chứa giao diện 2 cột
```

---

## ⚙️ Cài đặt & Chạy ứng dụng

Trên các hệ điều hành Linux (như Ubuntu), Python yêu cầu sử dụng môi trường ảo (virtual environment) để cài đặt thư viện. Hãy làm theo các bước sau:

### 1. Tạo môi trường ảo (Virtual Environment)
Mở terminal và di chuyển vào thư mục dự án (thư mục chứa `rsa_app`), sau đó chạy lệnh:

```bash
cd rsa_app
python3 -m venv .venv
```

### 2. Kích hoạt môi trường ảo và cài thư viện
```bash
# Kích hoạt môi trường ảo
source .venv/bin/activate

# Cài đặt các thư viện cần thiết
pip install -r requirements.txt
```
*(Nếu bạn muốn lưu file định dạng `.docx`, thư viện `python-docx` đã được bao gồm trong file requirements)*

### 3. Khởi động ứng dụng
Sau khi đã kích hoạt môi trường ảo (có chữ `(.venv)` ở đầu dòng lệnh), chạy file `main.py`:

```bash
python3 main.py
```

---

## 🔧 Hướng dẫn sử dụng

Giao diện được chia làm 2 phần mô phỏng quá trình truyền tin:

### 👤 Cột Trái: Người gửi (Khóa bí mật)
1. **Sinh khóa:** 
   - Bạn có thể tự nhập số nguyên tố `P`, `Q` và số `E` rồi bấm **"Xác nhận"**.
   - Hoặc bấm **"Sinh khóa tự động"** để ứng dụng tự tạo bộ khóa an toàn (512-bit). Lúc này Số `N`, `Phi(N)` và `dₐ` (Khóa bí mật) sẽ được tính toán tự động.
2. **Ký số văn bản:**
   - Nhập nội dung vào ô **"Văn bản gốc cần gửi"**.
   - Chọn thuật toán băm (SHA-256, MD5...).
   - Bấm **"Ký số (Mã hóa)"**. Ứng dụng sẽ hiển thị **Mã Băm H(M)** và **Chữ ký S**.
3. **Truyền tin:**
   - Bấm **"Chuyển tiếp ➔"** để gửi văn bản, chữ ký và khóa công khai sang cột Người nhận.
   - Bạn cũng có thể chọn **"Lưu file"** để lưu chữ ký ra định dạng `.txt` hoặc `.docx`.

### 👥 Cột Phải: Người nhận (Khóa công khai)
1. Bấm **"Nhận khóa"** nếu bạn tự nhập thủ công `N` và `E`. (Nếu dùng nút Chuyển tiếp, bước này đã tự động hoàn tất).
2. **Xác thực chữ ký:**
   - Bấm **"Kiểm tra chữ ký"**. 
   - Ứng dụng sẽ tính toán lại mã băm từ văn bản nhận được và so sánh với mã băm giải mã từ chữ ký số. 
   - Kết quả sẽ báo **Hợp lệ (Màu xanh)** hoặc **Không hợp lệ (Màu đỏ)**.
3. **Giả lập tấn công:**
   - Bấm nút **"⚠️ Giả lập sửa đổi"**, ứng dụng sẽ cố tình thay đổi 1 ký tự trong văn bản nhận được. 
   - Bấm kiểm tra lại, bạn sẽ thấy mã băm lệch nhau hoàn toàn, mô phỏng việc kẻ tấn công sửa đổi nội dung trên đường truyền.

---

## 📐 Thuật toán RSA – Tóm tắt cơ bản

```text
SINH KHÓA:
  1. Chọn 2 số nguyên tố: p, q
  2. Tính: N = p × q
  3. Tính: φ(N) = (p−1) × (q−1)
  4. Chọn: E sao cho gcd(E, φ(N)) = 1
  5. Tính: d = E⁻¹ mod φ(N)
  → Khóa công khai: (E, N)
  → Khóa bí mật:    (d, N)

KÝ SỐ (Người gửi):
  1. H = Hash(M)          ← Băm thông điệp gốc M
  2. S = H^d mod N        ← Dùng khóa bí mật d để ký

XÁC MINH (Người nhận):
  1. H' = S^E mod N       ← Dùng khóa công khai E để giải mã chữ ký S
  2. H  = Hash(M')        ← Băm lại thông điệp nhận được M'
  3. Nếu H' == H  → Văn bản nguyên vẹn (Hợp lệ)
```
# atbmtt
