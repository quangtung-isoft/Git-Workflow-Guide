# 📘 Git Workflow Guide for Team

Tài liệu này hướng dẫn **cách sử dụng Git & GitHub thống nhất trong team**, giúp code dễ quản lý, giảm xung đột và làm việc hiệu quả hơn.

---

## 1️⃣ Quy ước chung

* ❌ **Không commit trực tiếp vào `main`**
* ✅ Mỗi tính năng / bug → **1 nhánh riêng**
* ✅ Code phải thông qua **Pull Request (PR)** trước khi merge
* ✅ Commit message rõ ràng, có ý nghĩa

---

## 2️⃣ Cấu trúc nhánh (Branch Structure)

```
main        → Production (stable)
develop     → Development (tích hợp tính năng)
feature/*   → Phát triển tính năng mới
bugfix/*    → Sửa lỗi
hotfix/*    → Sửa lỗi gấp trên production
```

---

## 3️⃣ Quy ước đặt tên nhánh

### ✅ Đúng chuẩn

```
feature/login-page
feature/payment-api
bugfix/fix-null-pointer
hotfix/fix-prod-crash
```

### ❌ Tránh

```
test
new-feature
abc123
```

---

## 4️⃣ Luồng làm việc chuẩn (Workflow)

### 🔹 4.1. Tạo nhánh làm việc mới

Luôn tạo nhánh từ `develop`:

```bash
git checkout develop
git pull
git checkout -b feature/ten-tinh-nang
```

---

### 🔹 4.2. Commit code

```bash
git add .
git commit -m "feat: add login API"
```

👉 **Không commit quá nhiều thay đổi trong 1 commit**

---

### 🔹 4.3. Push nhánh lên GitHub

```bash
git push -u origin feature/ten-tinh-nang
```

---

### 🔹 4.4. Tạo Pull Request (PR)

* Source: `feature/*`
* Target: `develop`
* Mô tả rõ:

  * Chức năng làm gì
  * Ảnh / video (nếu có)
  * Lưu ý khi review

---

### 🔹 4.5. Review & Merge

* Ít nhất **1 người review**
* Fix comment (nếu có)
* Sau khi merge → **xóa nhánh**

---

## 5️⃣ Commit Message Convention

Sử dụng chuẩn **Conventional Commits**:

```
feat: thêm chức năng đăng nhập
fix: sửa lỗi crash khi user null
refactor: tối ưu auth service
docs: cập nhật README
chore: update dependencies
```

---

## 6️⃣ Xử lý bug

### 🐞 Bug thông thường

```bash
git checkout -b bugfix/fix-login-error
```

PR:

```
bugfix/* → develop
```

---

### 🚑 Hotfix (lỗi production)

```bash
git checkout main
git pull
git checkout -b hotfix/fix-payment-crash
```

PR:

```
hotfix/* → main
hotfix/* → develop
```

---

## 7️⃣ Dọn nhánh sau khi merge

### 🔹 Xóa nhánh local

```bash
git branch -d feature/ten-tinh-nang
```

### 🔹 Xóa nhánh trên GitHub

```bash
git push origin --delete feature/ten-tinh-nang
```

---

## 8️⃣ Checklist trước khi tạo PR

* [ ] Code chạy OK
* [ ] Không commit file rác (`.env`, `.log`, `__pycache__`, ...)
* [ ] Đã pull branch mới nhất
* [ ] Commit message rõ ràng

---

## 9️⃣  Liên hệ

Nếu có vấn đề về Git:

* Ping team lead
* Hoặc tạo issue trên GitHub repo

---

🚀 *Follow đúng workflow giúp team giảm bug, dễ review và scale dự án tốt hơn!*
