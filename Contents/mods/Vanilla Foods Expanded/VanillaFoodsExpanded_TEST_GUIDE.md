# HƯỚNG DẪN TEST MOD: Vanilla Foods Expanded

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | Vanilla Foods Expanded |
| Mod ID | VanillaFoodsExpanded |
| Workshop ID | Chưa xác định |
| Phiên bản kiểm tra | B42.19 (Hỗ trợ 42.18+) |
| Loại mod | item / recipe / framework / gameplay |
| Có dependency | Có thể (Phụ thuộc vào base game b42 động vật) |
| Có hỗ trợ multiplayer | Có (Kiến trúc Client-Server rõ ràng) |
| Có thể thêm giữa mùa | Có |
| Cần wipe/map reset | Không cần (Nhưng loot mới chỉ ra ở khu vực chưa khám phá) |
| Mức rủi ro tổng thể | Trung bình (Mod thay đổi cơ chế tính toán Nutrition và Aging) |
| Khuyến nghị | Nên thêm / Cần test (Rất phù hợp cho server RP nông nghiệp, nội trợ) |

## 2. Mod này làm gì?
Mod "Vanilla Foods Expanded" là một bản cập nhật khổng lồ về ẩm thực và nông nghiệp cho B42.
- Thêm hơn 2300 item đồ ăn, nguyên liệu, gia vị, hộp đựng thức ăn mới.
- Bổ sung hàng loạt công thức nấu ăn (recipes) và món ăn tùy biến (evolved recipes).
- Tích hợp thêm các bộ phận thịt (Brisket, Ribs, Cutlet, Belly...) khi xẻ thịt động vật (Bò, Heo, Cừu).
- Ghi đè cơ chế phân bổ dinh dưỡng (Nutrition) khi nấu ăn: món ăn mới sẽ nhận lượng Calo, Protein, Fat, Carbs chính xác từ nguyên liệu đầu vào.
- Thêm cơ chế "Lên men / Ủ" (Aging) cho phô mai, rượu, bia, giấm, sourdough. Độ chín của phô mai sẽ ảnh hưởng đến chỉ số Unhappy/Boredom/Stress.
- Thêm UI cho phép người chơi dán giấy ghi chú (Note) lên các hộp đựng thức ăn.

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Add Note (Ghi chú) | Chuột phải vào hộp đựng đồ ăn (FoodStorageContainer...) | Cần có hộp đựng đồ ăn | Mở ra cửa sổ UI nhập text. Text lưu lại vào tên Item (VD: Soup - Thịt bò). | Cao |
| 2 | Lên men / Ủ (Aging) | Tự động theo thời gian | Bỏ phô mai, men starter, rượu vào thùng/inventory | Sau vài giờ/ngày, item tự biến thành loại khác hoặc thay đổi chỉ số. | Cao |
| 3 | Xẻ thịt (Butchering) | Xác động vật (Bò, Heo, Cừu) | Dao / Cleaver | Rớt ra các loại thịt mới thay vì thịt chung chung. | Trung bình |
| 4 | Tính toán dinh dưỡng | Nấu ăn (Crafting/Evolved Recipe) | Nấu món ăn có mix nguyên liệu | Món ăn tạo ra có thông số Calo/Protein đúng bằng tổng nguyên liệu chia đều. | Cao |

## 4. Danh sách item mod thêm

Do mod thêm hơn 2300 item, danh sách dưới đây chỉ tóm tắt các nhóm item chính:

| Nhóm Item | Tên hiển thị ví dụ | Loại item | Spawn từ đâu | Có craft được không | Nhận xét balance |
|---|---|---|---|---|---|
| Thịt động vật | Beef Brisket, Pork Belly, Veal Cutlet, Lamb Leg | Food | Xẻ thịt động vật | Không | Cân bằng, thay thế thịt vanilla. |
| Phô mai (Cheese) | Brie, Swiss, Feta, Parmesan, Blue Cheese | Food | Tủ lạnh / Nhà bếp | Có (Tự ủ từ sữa) | Rất tốt cho RP. |
| Men (Starter) | Thermophilic, Mesophilic, Rennet, Yeast | Normal/Food | Nhà bếp, Tiệm bánh | Một số tự tạo được | Nguyên liệu trung gian quan trọng. |
| Đồ khô/Gia vị | AnyFlour, Rice, Pasta, Bouillion Cube | Food | Tủ bếp, Siêu thị | Có | Hữu ích, đa dạng hóa bếp núc. |
| Hộp đựng (Container) | Food Storage Container (Soup, Stew, Rice...) | Normal | Bếp, Cửa hàng | Không rõ | Đa dạng, có chức năng ghi chú rất tiện cho RP chia khẩu phần. |

## 5. Danh sách công thức crafting/recipe

Mod có vô số recipe (vfx_modifiedrecipes, vfx_assignedevolved...). Nhận xét chung:
- Rủi ro craft sinh lời/dupe item: Thấp, vì hầu hết là công thức nấu ăn tiêu hao nguyên liệu.
- Cơ chế chia dinh dưỡng (`vfx_transfernutrition.lua`): Mod sử dụng script Lua để chia đều dinh dưỡng từ input ra output (kể cả chất lỏng fluid). Điều này ngăn chặn việc "nhân bản" Calo khi chia nhỏ thức ăn.
- Có hỗ trợ Evolved Recipes (như nồi súp, salad) cho phép cho các item mới (Meatball, Patty, Sausage, Frosting) vào món ăn.

## 6. Sandbox Options

Không phát hiện sandbox option trong source mod (Không có file `sandbox-options.txt`). Tất cả tính năng chạy mặc định.

## 7. Loot / Distribution / Spawn

Mod chèn item vào hệ thống `ProceduralDistributions` thông qua file `vfx_distribution.lua` khổng lồ.
- Các item đồ ăn, hộp đựng, nguyên liệu sẽ xuất hiện tự nhiên trong các nhà bếp, siêu thị, tiệm bánh, nhà hàng.
- Rủi ro: Việc thêm 2300 item vào loot table có thể làm loãng loot pool của vanilla. Các vật phẩm sinh tồn quan trọng (vũ khí, y tế) trong một số khu vực hỗn hợp có thể bị giảm tỉ lệ ra.
- **Cần test:** Đi loot thử một vài siêu thị và nhà dân xem thức ăn vanilla còn xuất hiện không, hay toàn bộ bị thay bằng đồ của VFX.

## 8. Nghề / Trait / Skill / XP

| Nội dung | Thay đổi | Rủi ro balance | Cần test |
|---|---|---|---|
| Nấu ăn (Cooking) | Hàng loạt công thức mới cung cấp XP Cooking | Thấp | Test xem có công thức nào yêu cầu tài nguyên quá ít mà cho XP quá cao không (hiếm xảy ra ở mod thức ăn). |
| Nghề nghiệp | Đăng ký các Profession/Trait liên quan (Chef, Burger Flipper) để dùng công thức. | Thấp | |

## 9. Vehicle / Map / UI nếu có

### UI
- **Add Note To Food Container:** Một cửa sổ UI hiện lên khi chuột phải vào hộp thức ăn. Cho phép nhập tối đa 30 ký tự.
- **Rủi ro nil:** Cần test mở UI, nhập ký tự đặc biệt, hoặc không nhập gì rồi bấm OK xem có bị lỗi không.

## 10. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| Add Note (Đổi tên item) | Server (`vfx_addnote_server.lua`) | Có | Rất an toàn. Client gửi text lên, server validate độ dài (max 30), sau đó set CustomName và sync ngược về mọi client bằng `syncItemFields`. |
| Lên men / Aging | Server (`vfx_aging_persistence.lua`) | Có | Cao (xem giải thích dưới). |
| Tính Nutrition | Client/Shared lúc nấu ăn | Có | Thấp. |

**Rủi ro nghiêm trọng về Aging trong Multiplayer:**
Script `serverAgingHeartbeat` chạy mỗi giờ trong game trên Server. Tuy nhiên, nó **chỉ quét inventory của các player đang online và các container nằm trong bán kính 3x3 ô (3x3 squares) xung quanh player đó**.
Điều này có nghĩa là: Nếu bạn để phô mai ủ trong một ngôi nhà, rồi đi loot xa hoặc offline, món phô mai đó **sẽ không bao giờ lên men hay hỏng** cho đến khi có một người chơi nào đó bước vào bán kính 3x3 quanh cái thùng đó vào đúng lúc chu kỳ 1 giờ (in-game) tick.
-> **Lưu ý cho Admin/Tester:** Đây là cơ chế tiết kiệm hiệu năng của mod, nhưng sẽ gây khó hiểu cho người chơi RP ("Ủ phô mai 3 ngày không chín vì không ai đứng canh").

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | Aging không hoạt động khi đi xa | Cao | Bỏ men/phô mai vào rương. Player đi xa khỏi khu vực đó vài ngày. Quay lại. | Giao cho tester | Phô mai không lên men khi đi vắng. | Phải giải thích cơ chế này cho player hiểu, không phải lỗi mà là tính năng tối ưu. |
| EXP-02 | Exploit Add Note Text | Trung bình | Nhập mã HTML/Rich text vào khung Note. | Test nội bộ | Chỉ hiện text thường, không làm hỏng UI inventory. | Tên item bị đổi màu, nhảy dòng hoặc lỗi hiển thị UI của game. |
| EXP-03 | Lỗi nhân bản dinh dưỡng | Cao | Nấu 1 món phức tạp dùng chất lỏng, xem chỉ số Calo đầu ra. | Test nội bộ | Calo tổng của món ăn = tổng Calo của chất lỏng/nguyên liệu thành phần. | Calo cao bất thường (x10, x100) hoặc bị âm. |

## 12. Checklist test cho tester

### 12.1 Test cài đặt và vào server
- [ ] Boot server B42.19 với mod.
- [ ] Client join không bị checksum lỗi.

### 12.2 Test Item và UI Ghi chú (Add Note)
- [ ] Lấy/Spawn một `FoodStorageContainerSoup`.
- [ ] Bỏ súp vào hộp (nếu cần), chuột phải chọn "Add Note to Food Container".
- [ ] Nhập chữ "Súp của Nam", bấm OK. Tên item phải đổi thành "Súp của Nam".
- [ ] Đưa item cho người chơi B, người chơi B cũng phải thấy tên "Súp của Nam" (Test đồng bộ Multiplayer).
- [ ] Cố tình nhập quá 30 ký tự, hệ thống phải tự cắt ngắn.

### 12.3 Test Nấu ăn và Dinh dưỡng (Nutrition)
- [ ] Lấy các nguyên liệu mới (Bột, Men, Sữa...) và nấu một món phức tạp (VD: Pizza, Bánh mì).
- [ ] Kiểm tra chỉ số dinh dưỡng (Calories, Carbohydrates, Lipids, Proteins) của món ăn đầu ra.
- [ ] So sánh với chỉ số nguyên liệu đầu vào. Tổng phải xấp xỉ bằng nhau (mod chia đều).
- [ ] Thử chế biến bằng công thức có Fluid (Chất lỏng) xem có bị lỗi mất item không.

### 12.4 Test Lên men / Aging (Quan trọng)
- [ ] Spawn một item có tính chất lên men (VD: Sourdough Starter, hoặc Phô mai tươi).
- [ ] Bỏ vào trong túi quần (Inventory). Bật tăng tốc thời gian (Admin).
- [ ] Xem sau vài giờ in-game item có tự biến đổi thành giai đoạn tiếp theo hoặc thay đổi tên/chỉ số (Unhappy/Boredom) không.
- [ ] Thử bỏ item vào thùng, đứng canh cạnh thùng xem nó có biến đổi không.

### 12.5 Test Xẻ thịt (Butchering)
- [ ] Giết một con bò, heo hoặc cừu (B42 Animals).
- [ ] Dùng dao/cleaver xẻ thịt xác động vật.
- [ ] Phải nhận được các loại thịt mới của VFX (Beef Brisket, Pork Belly...) thay vì thịt cũ.

### 12.6 Test Loot
- [ ] Chạy đến vùng chưa khám phá (Siêu thị, nhà dân).
- [ ] Kiểm tra thùng đồ xem có spawn item của mod không (hộp đồ ăn, nguyên liệu).
- [ ] Chắc chắn rằng loot vanilla (búa, đinh, vũ khí) không bị "tuyệt chủng" do mod chèn quá nhiều đồ ăn.

## 13. Log cần theo dõi
Tìm các từ khóa sau trong Console server:
- `[VFX.TransferNutrition]`: Xem mod in ra quá trình chia dinh dưỡng (Nếu Admin bật chế độ Debug).
- `Exception` hoặc `Error` trong `vfx_aging_persistence.lua` (Khi quét thùng đồ).
- `Exception` trong `vfx_addnote_server.lua` (Khi gửi tên Note quá dài hoặc chứa ký tự độc hại).

## 14. Gợi ý chỉnh sửa cho admin

| Vấn đề | File/khu vực cần sửa | Mức ưu tiên | Hướng sửa |
|---|---|---|---|
| Ủ phô mai không hoạt động khi offline | `vfx_aging_persistence.lua` | Thấp | Khó sửa vì sửa sẽ gây lag server. Giải pháp: Thông báo cho người chơi biết luật "Muốn ủ phô mai/rượu thì phải có người lảng vảng ở khu vực đó". |
| Quá nhiều đồ ăn rác | `vfx_distribution.lua` | Trung bình | Giảm tỉ lệ xuất hiện (weight) của một số loại bột/phô mai làm sẵn nếu muốn server hardcore hơn. |
| Người chơi lợi dụng Note để đặt tên bậy bạ | Luật Server | Trung bình | Yêu cầu Report hoặc thêm hàm filter từ ngữ vào `vfx_addnote_server.lua`. |

## 15. Kết luận cho tester
- Mod cực kỳ hoành tráng, làm sống động hệ thống ẩm thực và chăn nuôi của B42.
- **Trọng tâm test:** Tính năng chia sẻ dinh dưỡng khi nấu món lớn, chức năng xẻ thịt động vật, và ghi chú thức ăn.
- Lỗi phổ biến nhất có thể gặp: Thức ăn lên men không hoạt động do người chơi bỏ đi quá xa (quá bán kính 3x3 ô), tester cần xác nhận rõ behavior này để báo cho player.
- **Rất khuyến khích cho Server RP dài hạn**, giúp đẩy mạnh nghề Nông dân, Đầu bếp và Quán ăn.

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Nấu ăn & Dinh dưỡng | Được làm lại rất kỹ, chia đều Calo chống dupe | Thấp | Rất an toàn | Test nấu món súp lớn xem Calo có đúng không. |
| Aging / Ủ men | Chạy script 1 giờ/lần quét 3x3 quanh player | Trung bình | Cần chú ý behavior | Bỏ phô mai vào thùng và đứng canh xem có lên men không. |
| UI Add Note | Client gửi server validate, an toàn | Thấp | Rất an toàn | Thử điền Note dài hoặc để trống xem có bị văng game không. |
| Loot Table | Rất nhiều item được thêm vào | Trung bình | Loãng loot pool | Đi siêu thị xem có còn loot cơ bản (nước, đồ nghề) không. |
| Xẻ thịt | Override bảng drop của động vật | Thấp | An toàn | Giết và xẻ thịt Heo/Bò xem rớt đúng thịt VFX không. |
