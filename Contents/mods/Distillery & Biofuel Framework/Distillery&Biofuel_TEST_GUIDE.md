# HƯỚNG DẪN TEST MOD: Distillery & Biofuel Framework

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | Distillery & Biofuel Framework |
| Mod ID | Distillery&Biofuel |
| Workshop ID | Chưa xác định (N/A) |
| Phiên bản kiểm tra | B42.19 |
| Loại mod | item / recipe / gameplay / fluid |
| Có dependency | Không |
| Có hỗ trợ multiplayer | Có |
| Có thể thêm giữa mùa | Có |
| Cần wipe/map reset | Không |
| Mức rủi ro tổng thể | Thấp |
| Khuyến nghị | Nên thêm / Cần test nội bộ |

## 2. Mod này làm gì?
Mod thêm một hệ thống công nghiệp sản xuất chất lỏng, cụ thể là chưng cất rượu và nhiên liệu sinh học (Biofuel). Người chơi sử dụng trái cây, ngũ cốc, ngô, khoai hoặc đường để ép lấy nước cốt. Nước cốt này được ủ trong thùng lên men (Fermentation Barrel) để tạo ra các loại rượu hoặc giấm. Rượu lên men có thể tiếp tục được đun trong nồi chưng cất (Still) để chiết xuất cồn/Ethanol tinh khiết. Sau cùng, người chơi pha cồn với phụ gia dầu (Oil Additive) trong bể chứa công nghiệp (Industrial Tank) để tạo Biofuel thay thế xăng cho các phương tiện giao thông. Mod sử dụng chuẩn vật lý chất lỏng (Fluid) mới của Project Zomboid B42.

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Ép nguyên liệu (Press) | Menu chuột phải hoặc bảng Crafting | Có nguyên liệu, thùng rỗng (Bucket) | Xuất hiện thanh chạy (Timed Action), bucket chứa dịch ép (mash/wash) | Cao |
| 2 | Đổ chất lỏng vào thùng (Fill Storage) | Menu chuột phải vào Barrel/Still/Tank | Cầm bình chứa/xô có chất lỏng phù hợp | Thùng tăng dung lượng, bình chứa trên tay vơi đi | Cao |
| 3 | Lấy chất lỏng ra (Take Liquid) | Menu chuột phải vào Barrel/Still/Tank | Cầm bình chứa rỗng/có chỗ trống | Thùng vơi đi, bình chứa trên tay được đổ đầy | Cao |
| 4 | Bắt đầu lên men (Start Fermentation) | Menu chuột phải vào Barrel | Có Starter Yeast (men) và thùng có dung dịch thô (raw mash) | Thùng chuyển trạng thái "Fermenting", hiện thời gian đếm ngược | Trung bình |
| 5 | Bắt đầu chưng cất (Start Distillation) | Menu chuột phải vào Still | Nồi có rượu lên men, cầm bật lửa/diêm và nguyên liệu đốt (củi, than) | Tiêu hao nhiên liệu đốt, nồi chuyển sang "Distilling" đếm ngược | Cao |
| 6 | Lọc Biofuel (Refine Biofuel) | Menu chuột phải vào Industrial Tank | Bể chứa đang có Ethanol, người chơi có phụ gia dầu (Sunflower/Olive Oil) | Trạng thái chuyển thành "Biofuel" có thể dùng nạp cho xe | Cao |
| 7 | Làm rỗng thùng (Empty Storage) | Menu chuột phải vào thiết bị | Thùng đang chứa chất lỏng | Toàn bộ chất lỏng biến mất, thùng trở về "Empty" | Thấp |
| 8 | Lệnh nạp nhanh (Debug Fill) | Menu chuột phải | Chỉ tài khoản quyền Admin | Thùng lập tức đầy hóa chất được chọn mà không cần nguyên liệu | Thấp |
| 9 | Làm giấm (Start Vinegar) | Menu chuột phải vào Barrel | Thùng chứa Wine/Cider đủ số lượng | Thùng đếm ngược chuyển thành Vinegar (Giấm) | Trung bình |

## 4. Danh sách item mod thêm

| Item ID | Tên hiển thị | Loại item | Weight | Capacity/Damage/Protection | Spawn từ đâu | Có craft được không | Nhận xét balance |
|---|---|---|---|---|---|---|---|
| `LiquidContainerEmpty` / `EmptyJug` / `EmptyCanister` / `TransferContainer` | Bình chứa rỗng, can rỗng | Container | 0.5 - 1.0 | Capacity 1.0 đến 10.0 | Craft / Loot | Có thể lấy qua tiêu thụ đồ uống | Dùng chuẩn B42 FluidContainer, an toàn |
| `MashContainer` (các loại) | Xô chứa Mash (ngũ cốc, trái cây...) | Food | 1.0 | Dung tích 10.0 | Đổi từ Bucket khi ép | Có (Press) | An toàn, chứa chất lỏng |
| `FermentedLiquid` / `Ethanol` / `Biofuel` | Dung dịch thành phẩm | Food/Maint. | 1.0 | Dung tích 10.0 | Bơm từ thiết bị | Có (Qua chưng cất) | Ethanol độc chết người, Biofuel thay xăng |
| `StarterYeast` | Men khởi động | Item | 0.1 | Dùng 4 lần (0.25 delta) | Loot (Bếp, siêu thị) | Không | Balance tốt, cần đi loot để duy trì chưng cất |
| `FuelAdditive` | Phụ gia xăng | Item | 0.2 | Item cũ (Obsolete) | Không spawn | Không | Mod giữ lại để tương thích ngược |
| `MoveableFermentationBarrel` | Thùng lên men | Furniture | 15.0 | Đặt xuống đất thành thiết bị | Loot ở nhà máy | Không/Chưa rõ | An toàn, B42 Moveable |
| `MoveableDistillationStill` | Nồi chưng cất | Furniture | 25.0 | Đặt xuống đất thành thiết bị | Loot ở nhà máy | Không/Chưa rõ | An toàn, B42 Moveable |
| `MoveableIndustrialTank` | Bể chứa công nghiệp | Furniture | 25.0 | Đặt xuống đất thành thiết bị | Loot ở nhà máy | Không/Chưa rõ | An toàn, B42 Moveable |

*Ghi chú: Mod chủ yếu định nghĩa Fluid (chất lỏng) mới thay vì Item truyền thống, tương thích hoàn toàn với B42.*

## 5. Danh sách công thức crafting/recipe

| Recipe ID/Tên công thức | Input | Output | Skill yêu cầu | Nghề/Trait yêu cầu | Cần học sách | XP thưởng | Nhận xét rủi ro |
|---|---|---|---|---|---|---|---|
| `PressFruitMash` | 5 Trái cây + 1 Bucket | 1 PressOutput_FruitMash (proxy) | Không | Không | Không | Không | Script sẽ tự xóa item Proxy và thay bằng Bucket chứa Fluid |
| `PressGrainMash` | 1 Ngũ cốc + 1 Bucket + Nước | 1 PressOutput_GrainMash | Không | Không | Không | Không | Tương tự trên |
| `PressCornMash` | 4 Ngô + 1 Bucket | 1 PressOutput_CornMash | Không | Không | Không | Không | Tương tự trên |
| `PressPotatoMash` | 4 Khoai tây + 1 Bucket | 1 PressOutput_PotatoMash | Không | Không | Không | Không | Tương tự trên |
| `PressSugarWash` | 1 Đường + 1 Bucket + Nước | 1 PressOutput_SugarWash | Không | Không | Không | Không | Tương tự trên |
| `PressVegetableOil` | 4 Hoa hướng dương + 1 Bucket | 1 PressOutput_SunflowerOil | Không | Không | Không | Không | Thời gian ép lâu (480) |
| `PressOliveOil` | 2 Olives + 1 Bucket | 1 PressOutput_OliveOil | Không | Không | Không | Không | Thời gian ép lâu (480) |

*Ghi chú: Các công thức ép trên đều dùng `mode:keep` với Bucket và gán hàm `OnCreate` để bơm chất lỏng B42 (Fluid) vào thùng thay vì trả item cố định. Hoàn toàn chuẩn B42.*

## 6. Sandbox Options

| Option | Kiểu dữ liệu | Giá trị mặc định | Min/Max hoặc Enum | Tác dụng | Gợi ý cấu hình cho server RP |
|---|---|---|---|---|---|
| `IDBFS.EnableWorldLoot` | Boolean | false | true/false | Tự động tạo sẵn một lượng ngẫu nhiên chất lỏng bên trong các Thùng (Barrel/Tank) có sẵn trên map. | Để **false**. Tránh người chơi vừa vào game đã tìm thấy rượu hoặc Biofuel đầy trong các nhà máy. |

## 7. Loot / Distribution / Spawn

| Item | Container/Room/Zone xuất hiện | Tỉ lệ/weight | Nhận xét | Cần test |
|---|---|---|---|---|
| `StarterYeast` | KitchenBaking, Bakery, Store, Gigamart | 1.0 - 3.0 | Tỉ lệ khá ổn định. | Test xem men có ra đủ xài không. |
| `Base.Olives` | KitchenRandom, Gigamart, CrateFood | 0.3 - 2.0 | Tăng cường loot quả olive gốc của game. | An toàn. |

## 8. Nghề / Trait / Skill / XP
Không phát hiện mod chỉnh sửa nghề nghiệp, trait hay thêm cơ chế cày XP. Việc ép và chưng cất không cộng XP trực tiếp qua code Lua của mod.

## 9. Vehicle / Map / UI nếu có

### Vehicle
- **Tương thích:** Mod cung cấp patch (`IDBFS_BiofuelVehiclePatches.lua`) ép xe cộ trong game cho phép nạp nhiên liệu `biofuel` và `ethanol` (tuỳ thông số động cơ).
- **Cần test:** Nạp Biofuel vào xe có chạy bình thường không, có báo lỗi khi đổ từ can không.

### UI
- Các tương tác thao tác máy móc (chưng cất, đổ chất lỏng, lấy chất lỏng) được xử lý thông qua menu chuột phải tuỳ biến. 
- Tooltip hiển thị trạng thái máy (Đầy bao nhiêu, thời gian còn lại, bị nhiễm bẩn hay không) hỗ trợ Translation khá tốt.

## 10. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| Ép nguyên liệu, Đổ/Lấy chất lỏng, Bắt đầu ủ | **Server** xử lý toàn bộ (thông qua `OnClientCommand`) | Có | Rất an toàn. Có check khoảng cách và cooldown 1 giây để chống spam. |
| Sync thông số thùng | **Server** đếm ngược thời gian và báo cho client update. | Có | Code quét grid xung quanh người chơi để load máy móc, tránh hao tài nguyên. |
| Cheat/Spawn bằng lệnh | **Server** check quyền `Admin` rõ ràng trong hàm `debugFill`. | Có | Player thường không thể dùng chức năng debug để lấy dung dịch miễn phí. |

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | Bypass weight limit khi `Take Liquid` | Thấp | Cầm bình chứa nặng, hòm đồ đầy | Khi túi đồ đầy (trên 50kg), dùng lệnh Lấy chất lỏng từ máy. | Nếu túi đầy, không cho lấy thêm. | Item/chất lỏng vẫn chui vào inventory làm người chơi quá tải vô hạn. |
| EXP-02 | Hủy Timed Action khi crafting ép (Press) | Trung bình | Ép trái cây dở dang rồi ấn ESC hủy | Chọn công thức ép ngũ cốc, khi thanh màu xanh đang chạy thì hủy. | Nguyên liệu không mất, không có xô chất lỏng ảo được tạo ra. | Hiện xô nước ép (Proxy Item) nhưng nguyên liệu gốc vẫn còn nguyên (Dupe item). |
| EXP-03 | Rút/Đổ chất lỏng 2 người cùng lúc | Thấp | 2 Client mở sẵn menu của 1 thùng chứa | 2 người cùng click "Take Liquid" cùng một sát na. | Chỉ 1 người lấy được nếu thùng còn ít, không bị âm số lượng. | Số lượng thùng bị âm hoặc 2 người đều lấy được nước dẫu thùng cạn. (Do Lua chạy luồng đơn nên khả năng này rất khó xảy ra, nhưng cứ test). |

## 12. Checklist test cho tester

### 12.1 Test cài đặt và vào server
- [ ] Boot dedicated server B42.19 với mod.
- [ ] Không lỗi đỏ hay lỗi nil value liên quan đến IDBFS_Distributions.

### 12.2 Test item và chất lỏng (Fluid)
- [ ] Lấy các trái cây/ngũ cốc và ấn chế tạo (Craft) để ép vào xô nước.
- [ ] Hủy thao tác chế tạo giữa chừng, kiểm tra xem có bị lỗi mất xô hay dupe nguyên liệu không.
- [ ] Trộn lẫn 2 loại nước (ví dụ Wine với Corn Mash) xem thùng có báo "Contaminated" (Nhiễm bẩn) không. 

### 12.3 Test hệ thống máy móc
- [ ] Spawn 3 thiết bị: Barrel, Still, Industrial Tank.
- [ ] Chuẩn bị đủ nước ép, chọn "Fill Storage" để đổ vào Barrel.
- [ ] Cho Starter Yeast vào người, nhấn "Start Fermentation" ở Barrel. 
- [ ] Kiểm tra thanh Tooltip đếm ngược giờ hoạt động chuẩn xác không.
- [ ] Cho than/củi và bật lửa vào người, rút rượu từ Barrel đổ sang Still, nhấn "Start Distillation".
- [ ] Khi chưng cất xong, lấy Ethanol đổ sang Tank, thêm dầu hướng dương và "Refine Biofuel".

### 12.4 Test phương tiện (Vehicle)
- [ ] Bơm Biofuel thành phẩm vào một chiếc xe bị cạn xăng.
- [ ] Khởi động và chạy xe, đảm bảo không gặp lỗi động cơ.

### 12.5 Test multiplayer 2 người
- [ ] Player A đang bấm "Start Distillation", Player B đứng cạnh xem trạng thái Tooltip có đồng bộ chạy giờ không.
- [ ] Player A đổ nước vào thùng, Player B bấm "Take Liquid" để lấy nước đó ra.
- [ ] Relog server sau khi máy đang ủ để đảm bảo tiến trình không bị reset.

## 13. Log cần theo dõi
- `Exception` hoặc `failed` liên quan đến `FluidContainer`, `OnCreatePress`, `IDBFS.Server.takeLiquid`.
- Theo dõi log server nếu thùng bị lỗi không cập nhật tiến trình chưng cất.

## 14. Gợi ý chỉnh sửa cho admin

| Vấn đề | File/khu vực cần sửa | Mức ưu tiên | Hướng sửa |
|---|---|---|---|
| Rượu ép ra quá nhanh | `IDBFS_Core.lua` (phần config) | Thấp | Có thể tăng thời gian ủ (mặc định 48h lên 72h) ở biến `fermentationHours`. |
| Spawn chất lỏng rác | Sandbox Options | Cao | Đảm bảo `IDBFS.EnableWorldLoot` bị tắt trong server dài hạn. |

## 15. Kết luận cho tester
Mod này là một framework chuyên nghiệp được thiết kế theo quy chuẩn B42 (sử dụng ItemType, Fluid, Server Commands chuẩn mực). Mod này rất tốt cho server Roleplay vì nó tạo ra chuỗi chu trình sản xuất phức tạp, yêu cầu thời gian chờ đợi và nguyên liệu thô đa dạng. Rủi ro crash hay dupe item cực kì thấp do cơ chế được code chặt chẽ. Cần tập trung test độ tương thích khi đổ Biofuel vào các mod xe cộ bên thứ 3.

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Chức năng chính | Ủ men, chưng cất, ép trái cây B42 Fluid. | Rất tốt | Thấp | Test toàn bộ quy trình từ khâu Ép đến khâu lấy Biofuel. |
| Multiplayer | Xử lý hoàn toàn tại server, có cooldown, check distance. | An toàn | Thấp | Test ngắt kết nối giữa chừng lúc đang fill/take chất lỏng. |
| Economy | Tốn 48h-96h in-game để ra thành phẩm, cân bằng tự nhiên. | Ổn định | Thấp | Tắt `EnableWorldLoot` trong Sandbox. |
