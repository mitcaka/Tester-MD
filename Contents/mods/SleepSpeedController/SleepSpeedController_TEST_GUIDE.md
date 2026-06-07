# HƯỚNG DẪN TEST MOD: Sleep Speed Controller

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | Sleep Speed Controller |
| Mod ID | SleepSpeedController |
| Workshop ID | Chưa xác định |
| Phiên bản kiểm tra | B42.19 |
| Loại mod | framework / bug-fix / admin tool |
| Có dependency | Không |
| Có hỗ trợ multiplayer | Cực kỳ tối ưu cho Multiplayer |
| Có thể thêm giữa mùa | Có |
| Cần wipe/map reset | Không cần |
| Mức rủi ro tổng thể | Thấp |
| Khuyến nghị | Rất nên thêm (Sửa lỗi kẹt tua nhanh thời gian trên server) |

## 2. Mod này làm gì?
Trong Project Zomboid Multiplayer (B41/B42), có một lỗi kinh điển gọi là "Kẹt tua thời gian" (Stuck Fast-Forward). Khi tất cả người chơi trên server cùng đi ngủ, server sẽ tua nhanh thời gian (Game Speed = 2, 3, 4). Nếu trong lúc tua nhanh mà có người thức dậy đột ngột, văng game, hoặc chết trên giường, server đôi khi **bị kẹt luôn ở tốc độ x40**, khiến thời gian trôi vun vút, đồ ăn hỏng, mọi người chết đói chỉ trong vài giây.

Mod "Sleep Speed Controller" chạy ngầm trên Server để sửa lỗi này:
- Nó liên tục giám sát (Monitor) xem có bao nhiêu người đang THỰC SỰ ngủ.
- Ngay khi người cuối cùng thức dậy, hoặc nếu ai đó văng game/chết lúc ngủ, Server sẽ cưỡng chế (Force) trả tốc độ game về mức bình thường (Normal x1).
- Xóa bỏ giao diện báo thức/đồng hồ ngủ bị kẹt trên màn hình của client.

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Đồng bộ trạng thái ngủ | Client nằm ngủ | Bật tính năng ngủ trên server | Game tua nhanh khi cả server ngủ. | Trung bình |
| 2 | Auto-Reset tốc độ game | Có một người vừa thức dậy/bị văng mạng | Khi đang tua nhanh | Ngay lập tức tốc độ server trả về bình thường, không bị kẹt tua nhanh. | Rất cao |
| 3 | Sửa lỗi chết trên giường | Người chơi cắn kính vỡ / chảy máu rồi lên giường ngủ | Đang ngủ thì chết | Tốc độ game trả về bình thường, UI ngủ trên màn hình biến mất. | Cao |

## 4. Danh sách item mod thêm
Không phát hiện. Đây là mod dạng script ngầm (Framework/Fix).

## 5. Danh sách công thức crafting/recipe
Không phát hiện.

## 6. Sandbox Options
Không phát hiện `sandbox-options.txt` trong source mod. Mod sử dụng bảng cấu hình cứng (Hardcoded Config) trong file `SleepSpeedController_Shared.lua` với các giá trị:
- `SafetyCheckEveryMinutes`: 1 (Kiểm tra kẹt thời gian mỗi 1 phút ingame)
- `ForceNormalMultiplier`: 1.0 (Trả tốc độ về x1)
- `ResetOnlyWhenNoSleepers`: true (Chỉ reset khi KHÔNG có ai đang ngủ)

*(Gợi ý: Cấu hình mặc định đã rất chuẩn, Admin không cần can thiệp).*

## 7. Loot / Distribution / Spawn
Không phát hiện.

## 8. Nghề / Trait / Skill / XP
Không phát hiện.

## 9. Vehicle / Map / UI nếu có
### UI
- Mod can thiệp để xóa bỏ (Clear) cái giao diện đồng hồ đếm ngược lúc ngủ (Sleeping UI) nếu nó bị kẹt trên màn hình lúc người chơi thức dậy.

## 10. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| Trạng thái ngủ | Server (`isPlayerActuallySleeping`) | Có | Rất an toàn. Server tự kiểm tra `player:isAsleep()`, `player:isDead()`, `player:isPlayerMoving()`. |
| Ép tốc độ game | Server (`forceNormalTime`) | Có | Rất an toàn. Không phụ thuộc vào lệnh của người chơi. |
| Reset UI ngủ | Server gửi lệnh (`TimeReset`) báo cho Client | Có | An toàn. |

Nhận xét: Client có gửi lệnh `PlayerSleepState` lên báo là "tôi đang ngủ/thức", NHƯNG Server không tin tưởng mù quáng. Server sẽ check lại bằng hàm `SSC.refreshPlayer` để xác nhận player đó có thực sự ngủ không, có bị chết hay đang di chuyển không. -> Chống hack 100%.

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | Phá tua nhanh thời gian liên tục | Thấp | Spam lệnh lên giường / thức dậy liên tục | Cho 2 tester ngủ, 1 người spam nút thức dậy. | Tốc độ game chớp tắt bình thường, không gây lag hay văng server. | Server bị treo / Crash do xử lý check sleep quá nhiều. |

## 12. Checklist test cho tester

### 12.1 Test cài đặt và vào server
- [ ] Boot dedicated server B42.19 với mod.
- [ ] Admin đảm bảo Server Properties/Sandbox đã bật tính năng Sleep (Cho phép ngủ).
- [ ] 2 Client join server.

### 12.2 Test tính năng sửa lỗi Kẹt Thời Gian (Multiplayer)
Cần ít nhất 2 Tester (A và B):
- [ ] Tester A và B cùng lên giường bấm Sleep.
- [ ] Xác nhận: Thời gian tua nhanh vùn vụt.
- [ ] Tester A bấm nút thức dậy (Wake Up).
- [ ] Xác nhận: Thời gian ngừng tua nhanh **ngay lập tức** và trở lại tốc độ bình thường (x1). Tester B vẫn đang ngủ bình thường nhưng thời gian trôi chậm.
- [ ] (Làm lại): A và B cùng ngủ. Đang tua nhanh, ngắt kết nối mạng của Tester A (Giả lập rớt mạng).
- [ ] Xác nhận: Ngay khi A mất kết nối, thời gian trả về bình thường, không bị kẹt tua nhanh ép Tester B đến chết đói.

### 12.3 Test tính năng tự sửa lỗi (Safety Check)
- [ ] Uống thuốc độc / ăn kính vỡ cho tụt máu.
- [ ] Leo lên giường ngủ.
- [ ] Chết trong lúc đang ngủ.
- [ ] Xác nhận màn hình báo chết (You are dead) hiện ra mà KHÔNG bị kẹt cái màn hình đen thui báo thức lúc ngủ (Stuck Sleep UI). Server trả thời gian về x1.

## 13. Log cần theo dõi
Nếu nghi ngờ mod gây lag, admin có thể tìm từ khóa `[SleepSpeedController]` trong console server.
Tuy nhiên, mặc định mod đã TẮT chế độ Debug, nên nó chạy cực kỳ tĩnh lặng (Không spam log).
Chỉ khi có lỗi văng game lúc đang tua thời gian, admin mới thấy:
`[SleepSpeedController] Reset time speed to normal`

## 14. Gợi ý chỉnh sửa cho admin
- Không cần sửa. Code tối ưu, sạch sẽ, bảo vệ Server rất tốt.

## 15. Kết luận cho tester
- Đây là một mod hệ thống "Cài và quên đi". Mod hoạt động âm thầm đằng sau.
- Tester chỉ cần **giả lập các trường hợp gây lỗi kẹt tua nhanh thời gian (như rớt mạng, chết lúc ngủ, thức dậy đột ngột)** để xem mod có can thiệp bắt Server dừng việc tua nhanh thời gian lại không.
- Nếu thời gian dừng lại đúng lúc, tester có thể tick xanh (Pass) cho mod này.

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Server Safety | Hệ thống chống treo Fast-Forward thiết kế chặt chẽ. | Không | Rất Thấp | Test giả lập rớt mạng lúc cả server đang ngủ. |
| Client UI | Fix được lỗi kẹt màn hình ngủ khi văng game / chết. | Lỗi UI | Thấp | Uống độc rồi đi ngủ cho chết trên giường. |
