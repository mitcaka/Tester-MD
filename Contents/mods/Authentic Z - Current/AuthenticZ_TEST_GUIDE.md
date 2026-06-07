# HƯỚNG DẪN TEST MOD: Authentic Z - Current

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | Authentic Z |
| Mod ID | Authentic Z - Current |
| Workshop ID | Chưa xác định |
| Phiên bản kiểm tra | B42.19 |
| Loại mod | Trang phục (Clothing) / Zombie (Outfit) / Gameplay / Item |
| Có dependency | Không |
| Có hỗ trợ multiplayer | Có (Có code đồng bộ Inventory riêng cho B42 `AZB42InventorySync`). |
| Có thể thêm giữa mùa | Có (An toàn theo giới thiệu mod). |
| Cần wipe/map reset | Không cần. Tuy nhiên các khu vực đã đi qua sẽ không tự động spawn lại Zombie Outfit hoặc item dưới đất. |
| Mức rủi ro tổng thể | Trung bình (Mod rất lớn, nhiều item, nguy cơ lag và lỗi đồng bộ Inventory). |
| Khuyến nghị | Rất đáng thêm cho server RP (Nhiều trang phục nhập vai). Cần test kỹ phần nâng cấp Balo (Attach). |

## 2. Mod này làm gì?
Authentic Z là một mod cực kỳ nổi tiếng về thời trang sinh tồn. Mod này mang lại 3 trải nghiệm chính:
- **Zombies đặc biệt:** Thêm hơn 140 mẫu Outfit cho Zombie (Ví dụ: Maid, Cheerleader, G-Man, Bác sĩ...). Các Zombie này mang theo các vật phẩm đặc trưng.
- **Trang phục (Clothing):** Thêm hàng trăm mẫu trang phục siêu chi tiết. Rất phù hợp cho Roleplay.
- **Tính năng nâng cấp Balo:** Cho phép người chơi gắn các vật dụng lặt vặt (Bình nước, vũ khí phụ, đèn pin...) lên bên ngoài Balo để truy cập nhanh hoặc chiếu sáng.

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Nâng cấp Balo (Attach) | Chuột phải vào balo -> Crafting | Balo + Kéo/Kim chỉ/Vải... | Balo lên cấp (Tier 1, 2, 3), đổi model và giữ nguyên đồ bên trong (Không bị mất đồ sau khi craft). | Rất cao |
| 2 | Gắn đồ lên Balo (Hotbar) | Kéo thả vũ khí/đèn pin vào slot Hotbar mới | Có balo đã nâng cấp | Đồ hiển thị đúng trên lưng/cạnh sườn nhân vật. | Rất cao |
| 3 | Mở gói đồ hộp (Medkit, Glowstick) | Chuột phải vào gói đồ -> Mở | Có item Sealed Medkit / Glowstick Pack | Sinh ra ngẫu nhiên các món đồ y tế, glowstick nhiều màu. | Trung bình |
| 4 | Mặc Áo tâm thần (Straight Jacket) | Mặc cái áo Straight Jacket (tìm thấy hoặc admin cấp) | - | Áo này có chức năng tự động làm rớt vũ khí. Bạn KHÔNG THỂ cầm đồ trên tay khi mặc nó. | Trung bình |
| 5 | Gắn phin/rút phin (Battery) đèn pin | Crafting rút pin | Có đèn pin của AuthenticZ | Chỉ số điện được rút ra hoặc sạc vào đúng số dư, không bị đầy lại pin một cách ma thuật. | Trung bình |

## 4. Danh sách item mod thêm
*(Do mod có đến hàng trăm item, dưới đây là danh sách phân loại chính)*

| Item ID | Tên hiển thị | Loại item | Weight | Capacity/Damage/Protection nếu có | Spawn từ đâu | Có craft được không | Nhận xét balance |
|---|---|---|---|---|---|---|---|
| `AuthenticZClothing.*` | Hàng trăm bộ đồ (Maid, Killa, Cảnh sát, Chú hề...) | Quần áo | Bình thường | Tương tự Vanilla | Zombie Outfit, Tủ đồ | Có thể chế tạo biến thể màu. | Rất cân bằng và đẹp cho RP. |
| `*.Authentic_Headphones*` | Tai nghe | Phụ kiện | Nhẹ | Có thể đội nghe Radio | Zombie | Không | Tốt, tương thích mod Radio. |
| `*.SealedMedkit` | Hộp y tế niêm phong | Mở ra item y tế | Trung bình | N/A | Bệnh viện/Zombie bác sĩ | Không | Giúp loot y tế tập trung. |
| Balo các loại Tier 1-3 | Balo nâng cấp | Container | Nặng dần | Sức chứa tăng thêm chút ít | Crafting | Có | Giúp mang thêm chai nước, vũ khí phụ. Không phá game. |

## 5. Danh sách công thức crafting/recipe

| Recipe ID/Tên công thức | Input | Output | Skill yêu cầu | Nghề/Trait yêu cầu | Cần học sách/tạp chí | XP thưởng | Nhận xét rủi ro |
|---|---|---|---|---|---|---|---|
| Nâng cấp Balo (Tier 1,2,3) | Balo Vanilla + Kim chỉ/Phụ kiện | Balo AuthenticZ (Cùng loại, xịn hơn) | Tailoring | Không | Không | 15 XP (Với một số công thức) | **Nguy hiểm tiềm tàng:** Khi đập balo cũ chế balo mới, code sử dụng `PleaseKeepColor` (lua) để chuyển đồ từ balo cũ sang balo mới. Code này trên B42 có rủi ro bị lỗi mất sạch đồ hoặc Dupe đồ. |
| Chuyển màu quần áo | Quần áo + thuốc nhuộm | Quần áo màu mới | Không | Không | Không | Không | Tương tự, nếu làm rớt đồ trong túi quần áo thì nguy hiểm. |
| Mở Sealed Medkit | Sealed Medkit | 8 vật phẩm y tế ngẫu nhiên | Không | Không | Không | Không | An toàn (Chỉ chạy `AZB42_AddItemSynced`). |

## 6. Sandbox Options
Không phát hiện sandbox option trong source mod (Các thiết lập cấu hình của mod này thường được hardcode).

## 7. Loot / Distribution / Spawn

| Item | Container/Room/Zone xuất hiện | Tỉ lệ/weight | Nhận xét | Cần test |
|---|---|---|---|---|
| Zombie Outfits | Hàng chục Zone (Airfield, Campgrounds, Crackhouse...) | Phân bổ theo Zone | Mod có file `AuthenticZ_Zones.lua` chia bản đồ ra nhiều khu vực. Ví dụ ở Trại Cắm Trại sẽ ra Zombie mặc đồ Cắm trại. Ở bến tàu sẽ ra Zombie cầm cần câu. | Đi tới các khu cắm trại (Campgrounds) hoặc trường học xem có spawn Zombie đặc thù không. |
| Ground Spawners | Nằm sẵn dưới đất ở tọa độ cố định | 100% khi đi qua ô đó | Sử dụng `AuthenticZ_GroundItemSpawner.lua` để đẻ item tĩnh vào world 1 lần duy nhất lúc map load. | An toàn. |

## 8. Nghề / Trait / Skill / XP

| Nội dung | Thay đổi | Rủi ro balance | Cần test |
|---|---|---|---|
| XP Tailoring | Được thưởng thêm khi nâng cấp Balo. | Không đáng kể. | Test nâng cấp balo để xem XP lên có đúng không (Không spam để farm XP). |
| Nghề/Trait mới | Không phát hiện. | N/A | Không cần test. |

## 9. Vehicle / Map / UI nếu có
- **Vehicle/Map:** Không phát hiện. Mod chỉ khai báo các "Vùng Mật (Zones)" để phân bố Zombie lên Map Vanilla. Không vẽ thêm Map đè lên.
- **UI:** Thêm tính năng Hotbar (Các ô đính kèm vũ khí ở dưới cùng màn hình). Test xem khi đeo Balo nâng cấp, có hiện thêm slot gắn Đèn pin/Bình nước không.

## 10. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| Chuyển đồ khi Upgrade Balo | Client chạy Script -> Gửi lệnh cập nhật lên Server (`sendAddItemToContainer` / `AZB42_RefreshPlayerInventory`) | Tương đối an toàn ở B42 | **Trung bình.** Rất nhiều Mod túi đồ từng bị exploit Dupe khi 2 người cùng kéo đồ ra vào lúc Balo đang được Craft nâng cấp. |
| Sinh item dưới đất (Ground Spawner) | Khi GridSquare load (Client/Server) | Có thể lag nhẹ | Server sẽ tính toán để đẻ đồ. Các item này được đánh dấu `spawnedItems` trên IsoObject để tránh đẻ lần 2. |
| Đồng bộ hình ảnh | Code gọi `syncVisuals(character)` để cập nhật màu quần áo / trạng thái tóc. | An toàn | Tóc Mohark có thể ép khi đội một số loại mũ đặc biệt. |

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | **Dupe đồ khi Craft Balo** | Cao | Balo chứa đầy đồ (Súng, đạn). 2 người cùng test. | Người A bắt đầu Craft Nâng Cấp Balo. Trong thời gian thanh Craft chạy, Người B (Hoặc chính người A) cố tình kéo 1 cây súng từ trong Balo đó vứt ra đất. | Balo nâng cấp xong, đồ bên trong không bị nhân bản, cây súng rớt dưới đất không bị xuất hiện lại trong balo mới. | Balo mới vẫn có cây súng đó -> Thành 2 cây súng. |
| EXP-02 | **Mất đồ khi Craft Balo** | Trung bình | Balo chứa đồ. | Đang craft nâng cấp balo -> Bấm phím di chuyển để Hủy (Cancel) craft. | Balo cũ không bị biến mất, đồ đạc bên trong giữ nguyên. | Balo hoặc đồ biến mất. |
| EXP-03 | Bug Hotbar | Thấp | Balo nâng cấp 3 (Gắn được bình nước, vũ khí). | Gắn 1 cây súng lên balo. Đeo balo trên lưng. Sau đó cầm Balo vứt ra đất. | Cây súng đi theo balo xuống đất (Biến mất khỏi thanh Hotbar số 1 2 3). | Vũ khí vẫn kẹt trên thanh Hotbar dù đã vứt Balo. |

## 12. Checklist test cho tester

### 12.1 Test Balo và Nâng cấp
- [ ] Lấy 1 cái Schoolbag (Hoặc Duffel Bag). Bỏ vào đó 1 chai nước, 1 cây rìu.
- [ ] Craft nâng cấp nó lên Cấp độ 1 (Yêu cầu kim, chỉ, carabiner...).
- [ ] Xác nhận balo đổi model/tên, và chai nước + cây rìu vẫn nằm gọn bên trong.
- [ ] Gắn 1 bình nước (Water Bottle) lên Slot bên hông của balo mới cấp. Kiểm tra bình nước có hiện trên Model 3D không.
- [ ] Vứt Balo đó xuống đất, nhặt lên lại. Slot bình nước vẫn hiển thị đúng.

### 12.2 Test Trang phục đặc biệt
- [ ] Spawn thử `AuthenticZClothing.StraightJacket` (Áo khoác tâm thần). Mặc vào.
- [ ] Cầm súng/rìu lên tay. Xác nhận nhân vật bị "Tuột" vũ khí tự động, không cho cầm đồ trên tay.
- [ ] Cởi áo ra, cầm lại bình thường.

### 12.3 Test Recipe đặc biệt
- [ ] Lấy `Sealed Medkit` (Túi y tế niêm phong) -> Mở ra xem có ra ngẫu nhiên Băng gạc, Bông, Nước sát trùng không.
- [ ] Mở gói `Glowstick Package` -> Xem có ra các que sáng đủ màu không. Cầm que sáng xem có phát sáng không.

### 12.4 Test Zombie Zones
- [ ] Bay đến khu Cắm Trại (Campgrounds) bằng admin, ví dụ ở Westpoint.
- [ ] Spawn một bầy Zombie Vanilla. Kiểm tra xem có xuất hiện lác đác vài con Zombie mặc đồ cắm trại (Balo to, rìu, la bàn) do mod điều hướng hay không.

## 13. Log cần theo dõi
Nếu quá trình Craft Balo bị lỗi hoặc kẹt đồ, theo dõi Console:
- Lỗi `AZB42_GetInventory` hoặc `sendAddItemToContainer` (Liên quan đến việc chuyển đồ B42).
- Lỗi `syncVisuals` (Lỗi đồng bộ màu quần áo, nếu console báo đỏ, quần áo có thể thành màu trắng toát).

## 14. Gợi ý chỉnh sửa cho admin

| Vấn đề | File/khu vực cần sửa | Mức ưu tiên | Hướng sửa |
|---|---|---|---|
| Chống Exploit Balo | `AuthenticZ_RecipeCode.lua` (hàm PleaseKeepColor) | Trung bình | Ở bản đồ đông người, thao tác truyền Item Container vào Recipe rất nhạy cảm. Hãy dặn người chơi **Bỏ hết đồ ra ngoài trước khi Upgrade Balo** để đảm bảo an toàn tuyệt đối. |

## 15. Kết luận cho tester
Authentic Z là một mod Thời trang & Nhập vai tuyệt vời, gần như bắt buộc phải có cho các Server Roleplay. 
Trọng tâm kiểm tra 90% rơi vào hệ thống **Upgrade Balo (Chuyển đồ từ Balo cũ sang Balo mới)** và **Hệ thống Hotbar (Gắn vũ khí/đèn pin lên Balo)**. Hãy đập phá balo bằng mọi cách (đang craft thì chạy, đang craft thì vứt balo, cho người khác cướp balo khi đang craft...) để xem có lỗi Dupe đồ nào không. Nếu an toàn, Mod hoàn toàn sẵn sàng lên mâm Server.

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Nâng cấp Container | Tính năng chuyển đồ (PleaseKeepColor) dễ phát sinh lỗi logic trong MP nếu người chơi cố tình spam thao tác. | Dupe / Mất đồ | Trung bình | Test cố tình ngắt Timed Action Craft. |
| Trang phục / RP | Đẹp, mượt mà, hòa nhập với hệ thống quần áo B42. Có tích hợp bùn/máu. | Không đáng kể | Thấp | Mặc thử các bộ đồ to xem có kẹt cửa/lỗi xuyên thấu không. |
| Zombie Spawn | Chèn zone hợp lý, không spam rác. | Lag | Thấp | Không cần can thiệp. |
