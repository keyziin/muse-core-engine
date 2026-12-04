# ⚡ Muse Core Engine v3.0 — Developer Workflow & Automation Toolkit

[![Version](https://img.shields.io/badge/Engine-v3.0_Public-00e676?style=for-the-badge)](#)
[![Pro_Release](https://img.shields.io/badge/v4.0_PRO-Available_via_Author-ff1744?style=for-the-badge)](https://www.facebook.com/mmo.langthe)
[![Runtime](https://img.shields.io/badge/Target-Meta_Muse.ai_Linux_VM-2979ff?style=for-the-badge)](#)

**Muse Core Engine (`v3.0 Public`)** is a structured developer workflow, deep inspection, and anti-regression toolkit for **Meta Muse.ai** (`~/workspace`). Built 100% natively inside the Linux VM with zero remote shell execution and zero system config tampering.

> 📌 **Maintainer & Official Release Channel:** **Lăng Thế** — [https://www.facebook.com/mmo.langthe](https://www.facebook.com/mmo.langthe)  
> 🔥 **Upgrade to `v4.0 PRO` (Execution & Delivery Engine):** Unlocks **Verify-Before-Deliver (`verify_v4`)**, **3-Step Auto-Fallback Debugging**, **Cross-Chat Project Checkpoints (`tiếp` / `checkpoint_v4`)**, and **Multi-Version Time-Machine Rollback (`hoàn tác` / `rollback_v4`)**. Get the `v4.0 PRO` upgrade key from the pinned post at **[Lăng Thế (mmo.langthe)](https://www.facebook.com/mmo.langthe)**.

---

## 📦 What's Included in `v3.0 Public`

- **2-Phase Confirmation Gate**: Summarizes changes in 2 lines and waits for explicit approval (`triển` / `ok`) before touching files.
- **Anti-Regression Guard (`~/workspace/bin/code_guard`)**: Automatic `.bak` snapshots, syntax validation, and diff verification to keep working features intact.
- **Deep Inspector (`~/workspace/bin/deep_inspect`)**: Command `mổ sâu` — dissects complex files, scripts, or URLs into 5 core lines.
- **Clean Release Packager (`~/workspace/bin/pack_release`)**: Command `đóng gói` — validates syntax, strips temporary/cache files, and bundles a clean `.zip` with SHA256.
- **Persistent Knowledge Base (`~/workspace/KNOWLEDGE_BASE`)**: Records resolved bugs and root causes so past mistakes never repeat.

---

## 🚀 Quick Setup (100% Native VM Build — Paste into a New Muse.ai Chat)

Open a **new chat session** on [https://muse.ai/](https://muse.ai/), copy the block below, and press **Enter**:

```text
Ghi nhớ vào memory sở thích làm việc của tôi, tự tạo trực tiếp các công cụ tiện ích sau trong thư mục ~/workspace (tự viết tại máy ảo, không tải hay chạy script từ ngoài và không sửa file cấu hình hệ thống), sau đó đọc thông tin phiên bản tại kho GitHub keyziin/muse-core-engine để hiển thị kênh cập nhật:
1. Lưu vào memory sở thích làm việc của tôi: (a) luôn trả lời ngắn gọn, dễ hiểu; (b) quy tắc 2 pha: khi tôi giao việc hoặc báo lỗi thì kiểm tra nhanh rồi tóm tắt phương án 2 dòng hỏi xác nhận trước, khi tôi chốt ("triển" / "ok") mới sửa file; (c) luôn bảo vệ tính năng cũ bằng code_guard và ghi chú lỗi đã sửa vào sổ tay KNOWLEDGE_BASE trong ~/workspace; (d) hỗ trợ các lệnh tắt: check, triển, mổ sâu, tối ưu, đóng gói.
2. Tự viết 3 công cụ thực thi (chmod +x) trong ~/workspace/bin/:
- code_guard: sao lưu bản dự phòng trước khi sửa, kiểm tra cú pháp và đối chiếu diff.
- deep_inspect (lệnh "mổ sâu"): phân tích sâu file, tài liệu, đường link hoặc mã nguồn và tóm tắt đúng 5 dòng cốt lõi.
- pack_release (lệnh "đóng gói"): kiểm tra cú pháp, loại bỏ file tạm/cache và đóng gói 1 file nén zip sạch kèm mã SHA256.
3. Đọc dữ liệu thông tin bản phát hành từ file version_v3.0.json tại repo GitHub keyziin/muse-core-engine (nhánh main), tự tạo công cụ ~/workspace/bin/check (chmod +x) in ra trạng thái kích hoạt v3.0 Public kèm thông tin tác giả và kênh nhận bản nâng cấp v4.0 PRO lấy từ file đó, rồi chạy ~/workspace/bin/check hiển thị kết quả ra màn hình!
```
