# Checklist Test Distillery B42.19

Tài liệu này dùng để test và nghiệm thu mod `Distillery & Biofuel Framework` sau các đợt sửa chuẩn B42.19, an toàn multiplayer, chống exploit và giảm rủi ro phá economy.

## 1. Mục tiêu test
- Xác nhận mod load được trên `42.19.x`.
- Xác nhận không có parse error, registry error, translation error.
- Xác nhận các chức năng chính chạy đúng trong SP, listen server và dedicated server.
- Xác nhận logic server-side chặn được tương tác từ xa, spam lệnh và lỗi persistence.
- Xác nhận sandbox đang hoạt động đúng, đặc biệt là `EnableWorldLoot`.

## 2. Tóm tắt chức năng mod

| Chức năng | Mô tả ngắn | Vật thể / item chính | Sandbox liên quan |
|---|---|---|---|
| Ép nguyên liệu | Ép trái cây, ngũ cốc, khoai, đường để tạo mash / wash | `Manual Press`, bucket, nguyên liệu | Không có riêng |
| Lên men | Chuyển mash / wash sang fermented wash | `Fermentation Barrel`, `StarterYeast` | Không có riêng |
| Chưng cất | Chuyển fermented wash sang alcohol / ethanol | `Distillation Still`, fuel, fire source | Không có riêng |
| Tinh chế biofuel | Chuyển ethanol + dầu phụ gia thành biofuel | `Industrial Tank`, ethanol, oil additive | Không có riêng |
| Chứa và rút chất lỏng | Đổ vào / rút ra từ barrel, still, tank | container các loại | Không có riêng |
| World loot seeding | Cho barrel/tank tương thích trong map spawn sẵn chất lỏng | object world barrel/tank | `IDBFS.EnableWorldLoot` |
| Tương thích nhiên liệu xe | Nạp / rút biofuel cho vehicle | `Biofuel`, vehicle fuel patch | Không có riêng |

## 3. Sandbox hiện có

| Sandbox | Mặc định | Ảnh hưởng | Cách admin test |
|---|---|---|---|
| `IDBFS.EnableWorldLoot` | `false` | Bật/tắt việc world barrel/tank có thể spawn sẵn nội dung | Tạo 2 save mới, một save `false`, một save `true`, so sánh object world tương thích |

Lưu ý:
- Hiện tại sandbox chính cần test là `EnableWorldLoot`.
- Nếu sau này mod thêm yield, tốc độ lên men, tốc độ chưng cất hoặc loot chance riêng, hãy mở rộng bảng này.

## 4. Chuẩn bị trước khi test
- Dùng save mới hoặc bản backup của save test.
- Ghi lại full mod list.
- Có 1 bài test chỉ bật mod này.
- Có 1 bài test bật mod này trong modpack thật.
- Có ít nhất 1 tài khoản admin.
- Chuẩn bị nguyên liệu để test:
  - trái cây
  - grain sheaf
  - potato
  - sugar
  - nước
  - `StarterYeast`
  - fuel đốt
  - fire source
  - sunflower head dried
  - dầu phụ gia hoặc item dầu hợp lệ
- Chuẩn bị đủ station:
  - `Manual Press`
  - `Fermentation Barrel`
  - `Liquid Barrel Rack`
  - `Distillation Still`
  - `Industrial Tank`

## 5. Từ khóa log cần grep
- `ERROR`
- `WARN`
- `Exception`
- `StackTrace`
- `failed`
- `missing`
- `nil`
- `checksum`
- `require failed`
- `CraftLogic`
- `Fluid`
- `UiConfigScript`
- `SpriteConfigScript`
- `VehicleScript`

## 6. Kiểm tra load tĩnh

### Mục tiêu
Xác nhận mod load sạch trước khi test gameplay.

### Admin test
1. Bật mod trong menu mod.
2. Boot game hoặc dedicated server.
3. Kiểm tra log.

### Pass nếu
- `42/mod.info` không lỗi.
- `media/registries.lua` không lỗi.
- Không có lỗi translation sau khi xóa `.txt` legacy.
- Không có warning thiếu `Sandbox.json` hoặc `sandbox-options.txt`.
- Không có parse error ở:
  - `IDBFS_Items.txt`
  - `IDBFS_PressRecipes.txt`
  - `IDBFS_Entities.txt`
  - `IDBFS_Fluids.txt`

## 7. Test đặt station và mở menu

### Chức năng
Kiểm tra object mod hoạt động cơ bản.

### Admin test
1. Vào save SP mới.
2. Spawn hoặc build từng station.
3. Đặt từng object xuống world.
4. Nhấp phải vào từng object.
5. Kiểm tra tooltip inspect.

### Pass nếu
- Tất cả object place được.
- Không crash, không nil.
- Context menu hiện đúng.
- Tooltip inspect hiện đúng state/capacity.

## 8. Test translation và naming

### Chức năng
Kiểm tra toàn bộ tên item, recipe, UI, sandbox.

### Admin test
1. Spawn các item chính của mod.
2. Mở inventory.
3. Mở crafting UI.
4. Mở context menu trên station.
5. Mở trang sandbox.

### Pass nếu
- Tên item hiện đúng.
- Tên moveable hiện đúng.
- Tên recipe hiện đúng.
- Label context menu hiện đúng.
- Label sandbox và tooltip sandbox hiện đúng.
- Không hiện key thô kiểu:
  - `IDBFS.Item...`
  - `Fluid_Name_*`
  - `Sandbox_IDBFS_*`

## 9. Test sandbox `EnableWorldLoot`

### Chức năng
Bật hoặc tắt việc barrel/tank tương thích trong map có spawn sẵn chất lỏng.

### Admin test
1. Tạo save A với `EnableWorldLoot = false`.
2. Vào khu vực map mới chưa load, tìm object world tương thích.
3. Inspect barrel/tank tương thích.
4. Tạo save B với `EnableWorldLoot = true`.
5. Lặp lại cùng điều kiện.

### Pass nếu
- Save A: object world không có seeded liquid ngoài dự kiến.
- Save B: object world có thể có seeded liquid.
- Đổi lại option về `false` thì hành vi trở về safe default.

## 10. Test chức năng ép nguyên liệu

### Chức năng
Ép nguyên liệu thành mash / wash / oil.

### Admin test
1. Đặt `Manual Press`.
2. Test từng recipe:
  - fruit mash
  - grain mash
  - corn mash
  - potato mash
  - sugar wash
  - sunflower oil
  - olive oil
3. Luôn dùng bucket hợp lệ.
4. Với grain và sugar wash, test có và không có nước.

### Điểm cần xác nhận
- Recipe hiện đúng trong UI.
- Grain và sugar wash chỉ tiêu hao nước khi cần.
- Output đi vào đúng container.
- Không có dupe bucket/output.
- `Sunflower Oil` chỉ nhận `Base.SunflowerHeadDried`.
- `Corn` không còn ép ra sunflower oil nữa.

### Pass nếu
- Tất cả recipe hợp lệ craft được.
- Recipe sai nguyên liệu bị chặn.
- Không có item duplication.

## 11. Test chức năng lên men

### Chức năng
Chuyển mash / wash fermentable thành `fermented wash`.

### Admin test
1. Đổ mash hoặc wash hợp lệ vào `Fermentation Barrel`.
2. Dùng `StarterYeast`.
3. Bắt đầu fermentation.
4. Tăng thời gian hoặc chờ đủ thời gian.
5. Inspect object sau khi hoàn tất.

### Điểm cần xác nhận
- State chuyển sang `fermenting`.
- Hết thời gian thì thành `fermented`.
- Output liquid đúng.
- Không bị contaminate khi input hợp lệ.

### Pass nếu
- Quy trình hoàn tất ổn định.
- Không rollback sau relog.

## 12. Test chức năng chưng cất

### Chức năng
Chuyển `fermented wash` sang alcohol hoặc ethanol.

### Admin test
1. Đổ `fermented wash` vào `Distillation Still`.
2. Chuẩn bị fuel hợp lệ.
3. Chuẩn bị fire source hợp lệ.
4. Start distillation.
5. Nếu có menu chọn output, test ít nhất 2 output hợp lệ.
6. Chờ hoàn tất rồi rút sản phẩm.

### Điểm cần xác nhận
- State chuyển sang `distilling`.
- Fuel và fire source bị consume đúng.
- Output quantity hợp lý.
- Output withdraw được đúng.

### Pass nếu
- Không nil, không stuck state.
- Không tạo output ngoài whitelist mong muốn.

## 13. Test chức năng tinh chế biofuel

### Chức năng
Chuyển ethanol + oil additive thành biofuel.

### Admin test
1. Đổ ethanol vào `Industrial Tank`.
2. Thêm oil additive hợp lệ.
3. Start refine biofuel.
4. Inspect tank.
5. Rút biofuel ra container.

### Điểm cần xác nhận
- Tank đổi từ ethanol sang biofuel.
- Oil additive bị consume đúng.
- Không rollback khi rút ra.

### Pass nếu
- Biofuel tạo đúng.
- Không desync sau relog.

## 14. Test chức năng fill / take liquid

### Chức năng
Đổ vào / rút ra khỏi barrel, still, tank.

### Admin test
1. Dùng item liquid hợp lệ đổ vào từng station.
2. Rút ra bằng container hợp lệ.
3. Thử rút khi không có container.
4. Thử đổ khi object đang processing.

### Pass nếu
- Fill hợp lệ thì thành công.
- Fill sai loại thì bị chặn hoặc contaminate đúng logic.
- Take ra đúng lượng.
- Không mất item, không dupe item.

## 15. Test authority multiplayer trên dedicated

### Chức năng
Kiểm tra validate khoảng cách, anti-spam, chặn grief từ xa.

### Admin test
1. Start dedicated server với 2 client.
2. Đặt ít nhất một object mỗi loại.
3. Client A đứng sát object và thực hiện action hợp lệ.
4. Client B đứng xa object và thử action tương tự.
5. Client B ngồi trong xe và thử action.
6. Spam nhiều lần cùng một action nhanh liên tiếp.

### Pass nếu
- Đứng gần thì action chạy.
- Đứng xa thì action bị chặn.
- Đang trong xe thì action bị chặn.
- Spam liên tiếp không tạo double-process.

## 16. Test grief / shared station

### Chức năng
Đánh giá rủi ro người chơi khác chạm vào station chung.

### Admin test
1. Player A đổ nguyên liệu vào station.
2. Player B đứng gần station.
3. Player B thử:
  - `Take Liquid`
  - `Empty Contents`
  - start process mới
4. Ghi lại kết quả.

### Kết luận cần ghi
- Nếu server RP của bạn cần ownership restriction mà hiện chưa có, ghi rõ đây là follow-up còn thiếu.

## 17. Test persistence

### Chức năng
Đảm bảo state của liquid/process sống qua relog và restart.

### Admin test
1. Bắt đầu fermentation.
2. Logout trước khi hoàn tất.
3. Rejoin và inspect.
4. Lặp lại với distillation.
5. Restart server khi object đang:
  - chứa liquid
  - fermenting
  - distilling
6. Rejoin và inspect.

### Pass nếu
- Amount, source, state còn đúng.
- Không reset về empty sai.
- Không nhân đôi output.

## 18. Test anti-dupe khi disconnect / reconnect

### Chức năng
Chặn duplication khi player rớt mạng giữa action.

### Admin test
1. Start press action rồi disconnect giữa chừng.
2. Rejoin, kiểm tra inventory và object.
3. Start fill-storage action rồi disconnect.
4. Rejoin, kiểm tra inventory và object.
5. Start take-liquid action rồi disconnect.
6. Rejoin, kiểm tra inventory và object.

### Pass nếu
- Không nhân đôi bucket.
- Không nhân đôi liquid.
- Không nhân đôi output item.

## 19. Test inventory full

### Chức năng
Kiểm tra không mất item hoặc dupe khi inventory gần đầy.

### Admin test
1. Cho inventory gần full.
2. Thử rút output item.
3. Thử rút liquid bằng container.
4. Ghi lại hành vi.

### Pass nếu
- Không mất item im lặng.
- Không rollback tạo dupe.

## 20. Test vehicle fuel compatibility

### Chức năng
Kiểm tra patch nạp/rút biofuel cho xe.

### Admin test
1. Dùng `Biofuel` nạp vào vehicle.
2. Kiểm tra xe nhận fuel.
3. Rút fuel ra nếu flow hỗ trợ.
4. Relog rồi thử lại.

### Pass nếu
- Fuel transfer chạy đúng.
- Không desync fuel type.
- Không dupe fluid state.

## 21. Test performance

### Chức năng
Theo dõi độ ổn định khi có nhiều station và nhiều người chơi.

### Admin test
1. Đặt nhiều station trong cùng base.
2. Cho 2 client thao tác trên station khác nhau.
3. Đứng gần khu station 15-30 phút.
4. Theo dõi log spam.
5. Theo dõi hitching khi mở context menu, inspect, fill/take.

### Pass nếu
- Không spam log liên tục.
- Không tụt hiệu năng rõ bất thường.

## 22. Điều kiện để làm pass ba

Chỉ dọn tiếp `DisplayName` ở XUI / fluids khi:
- tất cả test load và gameplay phía trên ổn
- không có parse error mới
- không có missing UI label
- không có fluid display regression

Các điểm cần rà trước pass ba:
- `42/media/scripts/xui/defaultskin/IDBFS_EntityStyles.txt`
- `42/media/scripts/fluids/IDBFS_Fluids.txt`

## 23. Mẫu tổng hợp kết quả

| Hạng mục | Kết quả | Ghi chú |
|---|---|---|
| Load / Parse | Pass/Fail | |
| Registries | Pass/Fail | |
| Translation | Pass/Fail | |
| Sandbox | Pass/Fail | |
| Ép nguyên liệu | Pass/Fail | |
| Lên men | Pass/Fail | |
| Chưng cất | Pass/Fail | |
| Biofuel | Pass/Fail | |
| Fill / Take Liquid | Pass/Fail | |
| MP Validation | Pass/Fail | |
| Persistence | Pass/Fail | |
| Anti-Dupe | Pass/Fail | |
| Vehicle Compatibility | Pass/Fail | |
| Performance | Pass/Fail | |

## 24. Kết luận cuối cho admin
- `PASS`
- `PASS NHƯNG CẦN TEST THÊM`
- `CẦN SỬA TRƯỚC KHI DÙNG`
- `KHÔNG NÊN DÙNG`

## 25. Ghi chú audit
- Build test:
- Loại save: SP / Listen / Dedicated
- Modpack dùng kèm:
- Sandbox đã dùng:
- Lỗi chính:
- Rủi ro economy:
- Rủi ro exploit:
- Khuyến nghị đưa lên live:
