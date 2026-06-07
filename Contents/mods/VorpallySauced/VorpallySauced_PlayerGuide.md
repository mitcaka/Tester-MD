# Hướng Dẫn VorpallySauced Dành Cho Người Chơi

Hệ thống **VorpallySauced** biến vũ khí của bạn từ những công cụ vô hồn thành những người bạn đồng hành thực thụ. Vũ khí của bạn sẽ phát triển sức mạnh và hình thành tính cách riêng dựa vào cách bạn sử dụng chúng.

---

## 1. Cơ Chế Tiến Cấp (Upgrades)

Tiêu diệt zombie để tích lũy điểm thưởng. Khi đạt các mốc do Server quy định, vũ khí sẽ tự động "thức tỉnh" và nhận thêm thuộc tính.

| Bậc Nâng Cấp | Ý Nghĩa | Hiệu Ứng Nổi Bật |
| :--- | :--- | :--- |
| **Prefix** (Tiền tố) | Bậc 1 | Tăng mạnh các chỉ số tấn công (Sát thương, Tỉ lệ chí mạng, Tốc độ vung...). |
| **Suffix** (Hậu tố) | Bậc 2 | Bổ sung các chỉ số tiện ích (Tốc độ ngắm, Tỉ lệ xuyên, Độ bền...). |
| **Bonding** (Huyết ấn) | Bậc 3 | Đạt cấp tối thượng (Tên vũ khí chuyển màu đỏ sẫm). Kết hợp nhiều loại buff cùng lúc. |

> [!TIP]
> Khi vũ khí đạt bậc Bonding, bạn có tỉ lệ nhận được **Vorpal Shard**. Sử dụng vật phẩm này kết hợp với vũ khí để đúc lại (Reroll) toàn bộ các dòng thuộc tính nếu bạn chưa ưng ý.

---

## 2. Tính Cách Vũ Khí (Weapon Traits)

Vũ khí được gán 3 lớp tính cách khác nhau, thể hiện ở ngay phía dưới tên vũ khí.

### A. Độ Tuổi (Primary Traits)
Đại diện cho số lượng zombie đã bị tiêu diệt bằng vũ khí này. Độ tuổi càng lớn, các "Buff Tính Cách" càng mạnh.

| Độ Tuổi | Mô Tả |
| :--- | :--- |
| **Dormant** | Ngủ yên (Chưa có kill nào) |
| **Stirring** | Cựa mình (Bắt đầu thức tỉnh) |
| **Waking** | Thức tỉnh (Đã đạt mốc nâng cấp đầu tiên) |
| **Tempered** | Được tôi luyện (Đã gắn Huyết ấn) |
| **Proven** | Đã chứng minh thực lực (300+ Kills) |
| **Seasoned** | Dày dạn (600+ Kills) |
| **Storied** | Trứ danh (1500+ Kills) |
| **Ancient** | Cổ xưa (3000+ Kills) |
| **Undying** | Bất diệt (6000+ Kills - Apex) |

---

### B. Phong Cách Sử Dụng (Modifiers)
Hệ thống sẽ tự động theo dõi thói quen chiến đấu của bạn và gán cho vũ khí 1 trong các Phong cách dưới đây.

| Nhóm | Phong Cách | Điều Kiện Đạt Được | Hiệu Ứng Ẩn (Buff) |
| :--- | :--- | :--- | :--- |
| **Tốc Độ Diệt** | `Ravenous` / `Voracious` | Tàn sát đàn zombie liên tục, vung vũ khí không ngừng nghỉ. | **Cận chiến:** Hồi thể lực mỗi kill. <br>**Súng:** Tỉ lệ bắn không tốn đạn. |
| | `Patient` / `Deliberate` | Đánh cẩn thận, nhử từng con và thỉnh thoảng mới vung vũ khí. | Tăng mạnh tỉ lệ chí mạng. |
| **Thời Gian** | `Nocturnal` | Hơn 55% lượng zombie bị diệt vào ban đêm. | Giảm hoảng loạn ban đêm. Đạt *Proven* sẽ cấp Night Vision (Mắt mèo). |
| | `Daywalker` | Hầu như chỉ dùng vào ban ngày. | Giảm tụt mỏi mệt (Fatigue) khi trời sáng. |
| **Số Đông** | `HordeBreaker` / `HordeTested` | Sống sót qua các đợt bị quây bởi quá đông zombie (Đạt peak kill streak cao). | Giảm hoảng loạn dựa trên số zombie đứng quanh bạn. Càng đông càng bình tĩnh. |
| **Bảo Trì** | `Enduring` / `Weathered` / `Maintained` | Chăm chỉ sửa chữa vũ khí ngay khi bị hỏng. | Cực kì ăn keo. Mỗi lần sửa thành công sẽ thưởng thêm độ bền tối đa. |
| | `Scarred` / `Battered` / `Worn` | Dùng nát tươm mới sửa, hoặc để độ bền ở mức cực thấp. | *(Không có buff)* |
| | `Pristine` / `FactoryFresh` | Giết hàng trăm zombie mà vũ khí chưa từng sứt mẻ/phải sửa chữa. | Rất khó bị giảm độ bền, súng khó bị kẹt đạn. |
| **Khác** | `Reforged` | Đã dùng Vorpal Shard để đúc lại. | *(Đánh dấu vũ khí đã Reroll)* |
| | `Keen` | Tính cách mặc định. | *(Không có buff)* |

---

### C. Tâm Trạng (Moods)
Dòng này phản ánh cảm xúc hiện tại của vũ khí (thường hiện ở dòng cuối tooltip). Không có buff ẩn nhưng sẽ đổi màu tooltip.

| Nhóm Tâm Trạng | Màu Sắc | Các Trạng Thái | Khi Nào Xuất Hiện? |
| :--- | :--- | :--- | :--- |
| **Hưng Phấn** | Đỏ / Cam | *Singing, Gorged, Feral, Dripping, Hunting, Thirsting...* | Khi vũ khí dính đầy máu, ngoài trời tối, hoặc bạn đang trong chuỗi chém giết liên tục. |
| **Bất An** | Nhạt | *Anxious, Straining, Trembling, Flickering...* | Vũ khí đang cảm nhận sự hoảng loạn và kiệt sức của chính bạn. |
| **Bình Tĩnh** | Xanh / Xám | *Rinsing, Drowsing, Remembering, Settling, Quiet...* | Đang đi dưới mưa rửa vết máu, hoặc đang trong nhà an toàn và nghỉ ngơi. |
