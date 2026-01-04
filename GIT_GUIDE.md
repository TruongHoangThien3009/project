# 🚀 Hướng dẫn Push lên Git

## 📋 Các bước

### Bước 1: Khởi tạo Git (nếu chưa có)

```bash
cd /home/thien/laproject
git init
```

---

### Bước 2: Kiểm tra file .gitignore

File `.gitignore` đã được tạo để loại trừ các file không cần commit:
- `__pycache__/` - Python cache
- `venv/` - Virtual environment
- `outputs/*.csv`, `outputs/*.png` - Output files
- `.vscode/`, `.idea/` - IDE settings

**Lưu ý:** Nếu muốn giữ `config.yaml` private, thêm vào `.gitignore`:
```
config.yaml
```

---

### Bước 3: Add files

```bash
# Add tất cả files
git add .

# Hoặc add từng file/folder
git add *.py
git add *.md
git add *.yaml
git add *.txt
git add src/
```

**Kiểm tra files sẽ được commit:**
```bash
git status
```

---

### Bước 4: Commit

```bash
git commit -m "Initial commit: Drowsiness Detection System"
```

**Hoặc commit với message chi tiết hơn:**
```bash
git commit -m "feat: Drowsiness detection system with EAR and PERCLOS

- Eye landmark detection using MediaPipe
- EAR (Eye Aspect Ratio) calculation
- PERCLOS (Percentage of Eyelid Closure) with 60s window
- Alert system: OK/WARN/DROWSY
- Calibration tool for EAR threshold
- Real-time video processing
- CSV logging and visualization"
```

---

### Bước 5: Tạo Repository trên GitHub/GitLab

1. Tạo repository mới trên GitHub/GitLab
2. Copy URL repository (ví dụ: `https://github.com/username/repo.git`)

---

### Bước 6: Add Remote và Push

```bash
# Add remote repository
git remote add origin https://github.com/username/repo.git

# Push lên main/master branch
git branch -M main
git push -u origin main
```

**Nếu đã có remote:**
```bash
# Kiểm tra remote hiện tại
git remote -v

# Push
git push -u origin main
```

---

## 🔍 Kiểm tra trước khi commit

### Xem files sẽ được commit:
```bash
git status
```

### Xem diff:
```bash
git diff
```

### Xem files trong staging:
```bash
git diff --cached
```

---

## 📝 Best Practices

### 1. Commit message tốt
```bash
# Good
git commit -m "feat: Add PERCLOS calculation with 60s window"
git commit -m "fix: Correct logic for WARN status when eyes open"
git commit -m "docs: Add detailed explanation of metrics"

# Bad
git commit -m "update"
git commit -m "fix"
```

### 2. Commit từng feature
```bash
# Commit config files
git add config.yaml requirements.txt
git commit -m "config: Add configuration files"

# Commit source code
git add src/
git commit -m "feat: Add core modules (landmarks, eye_metrics, utils)"

# Commit main scripts
git add "  run_eye_demo.py" run_eye_calibration.py
git commit -m "feat: Add main demo and calibration scripts"

# Commit documentation
git add *.md
git commit -m "docs: Add comprehensive documentation"
```

### 3. Không commit
- ❌ Virtual environment (`venv/`)
- ❌ Python cache (`__pycache__/`)
- ❌ Output files (`outputs/*.csv`, `outputs/*.png`)
- ❌ IDE settings (`.vscode/`, `.idea/`)
- ❌ Config cá nhân (nếu có thông tin nhạy cảm)

---

## 🔄 Cập nhật repository

### Sau khi thay đổi code:
```bash
# 1. Xem thay đổi
git status

# 2. Add files đã thay đổi
git add .

# 3. Commit
git commit -m "feat: Update alert logic"

# 4. Push
git push
```

---

## 🛠️ Troubleshooting

### Lỗi: remote origin already exists
```bash
# Xem remote hiện tại
git remote -v

# Xóa remote cũ
git remote remove origin

# Add remote mới
git remote add origin https://github.com/username/repo.git
```

### Lỗi: permission denied
```bash
# Kiểm tra SSH key hoặc sử dụng HTTPS với token
# Hoặc đảm bảo có quyền push vào repository
```

### Lỗi: files quá lớn
```bash
# Kiểm tra file size
git ls-files | xargs ls -lh

# Nếu có file quá lớn, thêm vào .gitignore
echo "large_file.zip" >> .gitignore
git rm --cached large_file.zip
```

---

## 📦 Files nên commit

### ✅ Nên commit:
- `*.py` - Source code
- `*.md` - Documentation
- `config.yaml` - Config (nếu không có thông tin nhạy cảm)
- `requirements.txt` - Dependencies
- `.gitignore` - Git ignore rules
- `README.md` - Project description

### ❌ Không nên commit:
- `__pycache__/` - Python cache
- `venv/` - Virtual environment
- `outputs/*.csv` - Output data
- `outputs/*.png` - Generated plots
- `.vscode/` - IDE settings
- `*.log` - Log files

---

## 🎯 Quick Commands

```bash
# Khởi tạo và push lần đầu
git init
git add .
git commit -m "Initial commit"
git remote add origin <repo-url>
git push -u origin main

# Cập nhật sau khi thay đổi
git add .
git commit -m "Your commit message"
git push
```

---

*Hướng dẫn này giúp bạn push code lên Git repository*

