# HƯỚNG DẪN TEST MOD: Dynamic Horde Events B42

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | Dynamic Horde Events B42 |
| Mod ID | DynamicHordeEventsB42 |
| Workshop ID | Chưa rõ |
| Phiên bản kiểm tra | B42.19 |
| Loại mod | Gameplay / Framework (Horde Event) |
| Có dependency | Không |
| Có hỗ trợ multiplayer | Có (Code Server Authority hoàn chỉnh) |
| Có thể thêm giữa mùa | Có |
| Cần wipe/map reset | Không |
| Mức rủi ro tổng thể | Thấp |
| Khuyến nghị | Rất khuyến khích (Nên test kỹ số lượng zombie để tránh lag server) |

## 2. Mod này làm gì?
Mod này thêm vào hệ thống sự kiện Zombie xuất hiện theo bầy đàn (Horde Events) hoạt động ngầm. Gồm 3 loại chính:
1. **Normal Horde:** Một bầy zombie ngẫu nhiên sẽ nhắm vào vị trí người chơi và kéo tới.
2. **Cataclysm Horde:** Sự kiện lớn cực hiếm (sau vài chục ngày), tạo ra sương mù, mưa gió, tối trời và một bầy zombie khổng lồ (vài trăm con) vây ráp người chơi.
3. **Wandering Horde:** Bầy zombie đi ngang qua khu vực của người chơi, chúng sẽ di chuyển theo một điểm kết thúc mà không nhất thiết nhắm trực tiếp vào người chơi.

Tất cả đều được thông báo trước qua âm thanh (Tiếng cảnh báo, tiếng Zombie hét) và lời thoại của nhân vật (Ví dụ: "Fuck... I hear a horde nearby. I think they're coming here.") và mũi tên UI chỉ hướng.
Mod được thiết kế rất tỉ mỉ cho Multiplayer, tự động tính toán Server Authority để zombie spawn.

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Báo hiệu Horde | Bất ngờ khi đến giờ Horde | - | Nghe tiếng cảnh báo, nhân vật nói chuyện, và có UI (mũi tên đỏ) chỉ hướng zombie. | Cao |
| 2 | Normal Horde spawn | Chờ event xảy ra (hoặc dùng Debug ép spawn) | - | Nhóm zombie xuất hiện ở rìa màn hình và bắt đầu đi về phía người chơi. | Rất cao |
| 3 | Cataclysm Horde spawn | Chờ event xảy ra (hoặc dùng Debug) | - | Thời tiết đổi cực đoan (Sương mù, xám xịt), zombie xuất hiện cực đông, lao thẳng vào người chơi. | Rất cao |
| 4 | Wandering Horde spawn | Chờ event xảy ra (hoặc dùng Debug) | - | Bầy zombie đi ngang qua màn hình về hướng khác, nếu tạo tiếng động sẽ bị thu hút. | Cao |
| 5 | Menu Debug | Chuột phải vào đất (khi bật Debug) | Bật tuỳ chọn Debug trong Sandbox | Xuất hiện "DHE: Force normal horde event", bấm vào sẽ ép spawn Horde. | Trung bình |
| 6 | MP active spawn clamp | Server MP | - | Ở MP, radius spawn sẽ bị giới hạn ở mức 30-70 ô (MPActiveSpawnMaxRadius) để tránh rơi vào chunk chưa load. | Trung bình |

## 4. Danh sách item mod thêm
Không phát hiện item nào trong source mod. Mod thuần túy bằng code Lua.

## 5. Danh sách công thức crafting/recipe
Không phát hiện công thức crafting nào trong source mod.

## 6. Sandbox Options
Mod có rất nhiều Sandbox Options, chia theo nhiều trang. Dưới đây là các lựa chọn quan trọng nhất:

| Option | Kiểu dữ liệu | Giá trị mặc định | Min/Max hoặc Enum | Tác dụng | Gợi ý cấu hình cho server RP |
|---|---|---|---|---|---|
| `DynamicHordeEvents.Enabled` | boolean | true | - | Bật/tắt toàn bộ mod. | `true` |
| `DynamicHordeEvents.ScalingMode` | integer | 2 | 1/2/3 | Tăng số lượng Zombie theo thời gian sinh tồn. 1: Không tăng, 2: Tăng theo ngày, 3: Tăng theo tháng. | Tùy server, nhưng nên đặt `2` với % nhỏ để game khó dần. |
| `DynamicHordeEvents.ScalingMaxMultiplierPercent` | integer | 150 | 100 - 2000 | Giới hạn số lượng nhân bản của Zombie (VD: 150%). | Để `150` đến `300` tùy cấu hình server (coi chừng lag). |
| `DynamicHordeEvents.MaxZombies` (Normal) | integer | 30 | 1 - 500 | Số lượng zombie tối đa của Normal Horde. | `20 - 50` (Tùy số lượng mem online). |
| `DynamicHordeEvents.AvoidIndoorSpawn` | boolean | true | - | Ngăn chặn việc zombie spawn bên trong nhà người chơi. | **Bắt buộc `true`** |
| `DynamicHordeEvents.EnableCataclysmHorde` | boolean | true | - | Bật sự kiện Đại Nạn (Cataclysm). | `true` |
| `DynamicHordeEvents.CataclysmMinDays` / `MaxDays` | integer | 90 - 120 | 1 - 3650 | Số ngày tối thiểu/tối đa xảy ra Cataclysm. | `30 - 60` cho server dài hạn. |
| `DynamicHordeEvents.CataclysmMaxZombies` | integer | 500 | 1 - 1000 | Số zombie Cataclysm. | **CHÚ Ý:** Nên giảm xuống `150 - 200` ở MP, spawn 500 con có thể sập server. |
| `DynamicHordeEvents.Debug` / `EnableDebugContextMenu` | boolean | false | - | Bật menu Admin ép gọi event. | `true` cho Tester/Admin, `false` khi Public. |

## 7. Loot / Distribution / Spawn
Mod không can thiệp vào loot/distribution của map hay item.
**Lưu ý về Zombie Spawn:** Zombie của Horde được sinh ra trực tiếp (Virtual/Real zombie creation) quanh vị trí người chơi theo một bán kính (Radius) định trước. Các Sandbox Option như `AvoidIndoorSpawn` và `MPActiveSpawnClamp` giúp Zombie không bị sinh ra quá xa hoặc sinh lỗi trong nhà an toàn (Safehouse).

## 8. Nghề / Trait / Skill / XP
Không phát hiện mod chỉnh sửa hay thêm bất cứ thay đổi nào về Nghề/Trait/XP.

## 9. Vehicle / Map / UI nếu có

### Vehicle / Map
Không phát hiện.

### UI
- **Horde Indicator:** Sẽ hiện một UI mũi tên (hoặc tương tự) chỉ hướng từ nơi bầy Zombie đang tiến đến. Thời gian hiển thị phụ thuộc Sandbox `IndicatorSeconds` (Mặc định 20s).
- **Horde Text:** Nhân vật tự động nói lên một câu để cảnh báo ("Shit... sounds like the whole city is coming..."). Tắt mở được trong Sandbox `EnableNormalHordeSpeech`, v.v.

## 10. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| Lên lịch Horde | `DHE_Server.lua` | Có (Server quản lý `worldAgeHours` và lưu biến). | Rất an toàn, tính toán đều là Server. |
| Tạo Zombie | `DHE_Server.lua` (Hàm random spawn) | Có | Đã có cơ chế `MPActiveSpawnClamp` để giới hạn tầm nhìn tải map (Chunk load) để không bị sinh vào chunk trống. Rất tối ưu. |
| Báo động tới Client | `DHE_Server.lua` gọi lệnh gửi Command về `DHE_Client.lua` | Có | Client nhận gói tin (Event type, toạ độ, số lượng) và bật UI/Âm thanh. Client không tự ép Server sinh Horde. |

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | **Safehouse bypass** | Trung bình | Có claim safehouse | Gọi debug force horde khi đang ở trong Safehouse. | Zombie spawn ngoài safehouse và đập cửa vào, không tự nhiên xuất hiện trong phòng ngủ. | Zombie nhảy dù vào trong nhà. |
| EXP-02 | **Server Lag do Cataclysm** | Nghiêm trọng | Bật Sandbox `CataclysmMaxZombies` lên 500, ép gọi Cataclysm | Admin gọi Force Cataclysm. | Server giật nhẹ rồi bình thường, zombie vây kín map. | Server Ping tăng vọt, người chơi kẹt hoạt động, Crash server. |
| EXP-03 | **Lỗi Desync AI Zombie** | Trung bình | Đi vào Horde, dùng súng hoặc la hét | Thử đi vòng vèo, leo lầu để cắt đuôi zombie Horde. | Zombie vẫn tiếp tục dò đường/đánh hơi về điểm Target. | Zombie đứng đơ, không phản hồi. |

## 12. Checklist test cho tester

### 12.1 Test Admin Setup (Vai trò Admin)
- [ ] Bật `DynamicHordeEvents.Debug` và `EnableDebugContextMenu` trong Sandbox.
- [ ] Boot Dedicated server với mod.

### 12.2 Test Ingame
- [ ] Đứng ở một bãi đất tương đối thoáng. Chuột phải -> `DHE: Force normal horde event`.
- [ ] Kiểm tra có tiếng động cảnh báo không. Nhân vật có hiện chữ lẩm bẩm (Text speech) không.
- [ ] Kiểm tra UI định hướng có xuất hiện không.
- [ ] Chờ một lát xem Zombie có chạy tới không (Nên đứng yên để chúng tìm tới).
- [ ] Chuột phải -> `DHE: Force cataclysm horde event`. Quan sát màn hình có tối lại, sương mù, mưa gió và bầy khổng lồ kéo tới không.
- [ ] Chuột phải -> `DHE: Force wandering horde event`. Quan sát bầy zombie chỉ đi ngang qua hay rẽ thẳng vào đánh người chơi ngay tắp lự. (Wandering nên đi ngang qua, trừ phi tạo tiếng ồn lớn).

### 12.3 Test Safehouse / Indoor
- [ ] Đi vào giữa một căn nhà (hoặc claim safehouse).
- [ ] Bấm `Force normal horde event`.
- [ ] Quan sát xem zombie có spawn lọt vào trong nhà hay xuất hiện từ ngoài vườn/ngoài đường. (Cần đảm bảo Sandbox `AvoidIndoorSpawn` hoạt động tốt).

## 13. Log cần theo dõi
Nếu console báo đỏ, cần tìm các chữ:
- `DHE: cataclysm pursuit update failed`
- `DHE: horde attraction failed`
- Bất cứ lỗi gì ở `DHE_Server.lua` hàm `findSpawnSquareCustom`. Đặc biệt quan tâm nếu radius chỉ vào khoảng không gian map chưa load.

## 14. Gợi ý chỉnh sửa cho admin
- **Về Cataclysm Horde:** Mặc định có thể set tới 500 con. Ở Server Multiplayer, việc sinh ra cùng lúc 300-500 con zombie tập trung ở 1 chunk sẽ gây rớt FPS, desync và dội Ping (Mặc dù mod đã có chia Batching nhưng vẫn nặng). Admin nên test nội bộ trước, có thể set giảm lượng Cataclysm Zombie xuống 150-200, và tăng máu tụi nó bằng mod khác thay vì lấy số lượng đè chất lượng.
- **Về Scaling Mode:** Mặc định chế độ tăng trưởng zombie theo ngày/tháng đang bật. Đối với một server dài hạn sống hàng tháng trời, việc x2, x3 số lượng zombie Horde có thể là thảm họa lag. Hãy giới hạn `ScalingMaxMultiplierPercent` cẩn thận (khoảng 150% - 200%).

## 15. Kết luận cho tester
Mod Dynamic Horde Events là một framework xịn xò, code cực trong và đã được làm chuẩn hóa B42 dành cho Server Multiplayer. Code được bao quanh bằng `pcall` để chống sập server, rất an toàn.
Tuy nhiên, RỦI RO DUY NHẤT LÀ LAG SERVER nếu Admin tham lam set số lượng Horde quá lớn. Tester cần ép gọi Cataclysm Horde để Test hiệu năng của máy chủ, sau đó đưa ra thông số Sandbox an toàn cho Admin sử dụng thực tế.

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Server logic | `DHE_Server.lua` thiết kế MPClamp và Safehouse check. Rất tốt. | Không | Thấp | Không. |
| AI / Pathfinding | Command zombie đi thẳng tới người chơi, có tính toán Margin, Z-level (tầng). | Desync kẹt tường | Trung bình | Test trốn vào tòa nhà nhiều tầng xem Horde xử lý sao. |
| Performance | Spawn một số lượng cực lớn zombie cho Cataclysm. | Lag dội Ping | Cao | Ép gọi sự kiện bầy đàn lớn nhất (Cataclysm) để test chịu tải của Server (RAM/CPU/Ping). |
