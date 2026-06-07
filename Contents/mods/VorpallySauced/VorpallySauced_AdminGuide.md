# Hướng Dẫn VorpallySauced Dành Cho Admin

Tài liệu này bao gồm danh sách ý nghĩa các tùy chọn Sandbox và các câu lệnh để Admin chủ động kiểm tra/test mod trong game.

---

## 1. Cấu Hình Sandbox

Mod cung cấp 3 trang thiết lập trong Sandbox. Bạn có thể tinh chỉnh các thông số dưới đây:

### Trang 1: Gameplay (VorpallySauced)
Quản lý các cơ chế cơ bản và mốc kill để thăng cấp vũ khí.

| Tùy Chọn | Ý Nghĩa | Gợi Ý Cài Đặt |
| :--- | :--- | :--- |
| **EnableMod** | Bật/tắt toàn bộ tính năng của mod. | `True` |
| **EnableFirearmAffixes** | Cho phép súng cũng được nhận các dòng buff (chỉ áp dụng cho vũ khí cận chiến nếu tắt). | `True` |
| **PrefixKills Min/Max** | Số lượng kill tối thiểu và tối đa ngẫu nhiên để vũ khí đạt bậc 1 (Tiền tố). | *Tùy server (Mặc định: 10 - 29)* |
| **SuffixKills Min/Max** | Số lượng kill ngẫu nhiên để vũ khí đạt bậc 2 (Hậu tố). | *Tùy server (Mặc định: 30 - 70)* |
| **BondingKills Min/Max** | Số lượng kill ngẫu nhiên để vũ khí đạt bậc 3 (Huyết ấn). | *Tùy server (Mặc định: 200 - 400)* |
| **AutoRepairOnUpgrade** | Khi vũ khí thăng cấp (đạt bậc 1, 2, 3), nó sẽ tự động phục hồi 100% độ bền hiện tại mà không làm tăng số lần đã sửa. | `True` |
| **ShardOnFullBonding** | Rớt vật phẩm *Vorpal Shard* vào túi đồ người chơi khi vũ khí đạt bậc Bonding. | `True` |

### Trang 2: Affixes (VorpallySaucedAffixes)
Quản lý xác suất rơi ra các nhóm chỉ số. Trọng số (Weight) càng cao, tỉ lệ ra nhóm đó càng nhiều.

| Tùy Chọn | Ý Nghĩa |
| :--- | :--- |
| **Tier 1/2/3 Weight** | Tỉ lệ rơi các dòng buff rác (Tier 1), tầm trung (Tier 2), hoặc cực hiếm (Tier 3). |
| **Legendary Chance** | Xác suất ngẫu nhiên để thuộc tính nhảy thẳng lên bậc Huyền thoại (Legendary) bỏ qua Tier. |
| **Enable Damage/Crit/Range...** | Bật/tắt từng nhóm sức mạnh cụ thể (Ví dụ: Nếu không muốn súng bắn quá xa, bạn có thể tắt `EnableRangeAffixes`). |
| **Enable Fire/Stagger/Blooded** | Bật/tắt nhóm hiệu ứng đánh ra lửa, đánh giật lùi, hoặc nhóm thuộc tính Huyết ấn. |

### Trang 3: Advanced (VorpallySaucedAdvanced)
Quản lý các cơ chế chuyên sâu và thông báo.

| Tùy Chọn | Ý Nghĩa |
| :--- | :--- |
| **ShowKillProgress** | Hiển thị quá trình kill trên Tooltip (Người chơi biết họ còn thiếu bao nhiêu kill để lên cấp). Tắt đi nếu muốn giữ sự bí ẩn. |
| **NotifyOnUpgrade** | Hiển thị thông báo góc màn hình khi vũ khí thăng cấp. |
| **TraitEffectStrength** | Sức mạnh của các buff ẩn từ Tính cách vũ khí (Hồi thể lực, không tốn đạn, chí mạng...). (1: 50%, 2: 75%, 3: 100%). |
| **DisableMagazineSync** | Tắt đồng bộ hóa băng đạn. (Chỉ nên tắt nếu bị lỗi xung đột với mod súng quá lớn). |

---

## 2. Hướng Dẫn Test Mod Bằng Câu Lệnh Debug

Để test mod nhanh chóng, bạn cần kích hoạt quyền **Admin** hoặc chạy game ở chế độ `-debug`.
Cách thực hiện: Trang bị vũ khí muốn test lên tay chính, mở cửa sổ Lua Debugger và chạy các dòng lệnh (tương ứng với hành động bạn muốn) dưới đây:

### Tăng Kill Bất Kỳ
Lệnh này sẽ cộng ngay số kill cho vũ khí và tự động ép dòng nếu vượt qua các mốc Threshold.
```lua
-- Thay {kills = 100} bằng số lượng kill bạn muốn thêm
sendServerCommand(getPlayer(), "VorpallySauced", "debugAddKills", {kills = 100})
```

### Ép Từng Cấp Độ Thuộc Tính
```lua
-- Lấy ngẫu nhiên 1 dòng Prefix (Bậc 1)
sendServerCommand(getPlayer(), "VorpallySauced", "debugForcePrefix", {})

-- Lấy ngẫu nhiên 1 dòng Suffix (Bậc 2)
sendServerCommand(getPlayer(), "VorpallySauced", "debugForceSuffix", {})

-- Lấy ngẫu nhiên 1 dòng Bonding (Bậc 3)
sendServerCommand(getPlayer(), "VorpallySauced", "debugForceBonding", {})
```

### Test Mô Phỏng Nâng Cấp Nhanh
Lệnh này sẽ mô phỏng bước nâng cấp tiếp theo của vũ khí mà không cần thêm kill.
```lua
sendServerCommand(getPlayer(), "VorpallySauced", "debugSimulateUpgrade", {})
```

### Reset Vũ Khí
Nếu bạn muốn trả vũ khí về nguyên bản 0 kill, xóa sạch mọi thuộc tính.
```lua
sendServerCommand(getPlayer(), "VorpallySauced", "debugResetWeapon", {})
```

### Test Mở Compendium
Cấp ngay cuốn nhật ký (Compendium) ghi chép lại các thuộc tính cho người chơi.
```lua
sendServerCommand(getPlayer(), "VorpallySauced", "grantJournal", {})
```
