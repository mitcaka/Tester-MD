# HƯỚNG DẪN TEST MOD: Water Faded

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | Water Faded |
| Mod ID | WaterFaded |
| Workshop ID | Chưa xác định |
| Phiên bản kiểm tra | B42.19.0 |
| Loại mod | gameplay / survival |
| Có dependency | Không |
| Có hỗ trợ multiplayer | Có (Kiến trúc Server-Authoritative rất chuẩn) |
| Có thể thêm giữa mùa | Có (Hỗ trợ migrate data từ mod cũ WaterGoesBad) |
| Cần wipe/map reset | Không cần |
| Mức rủi ro tổng thể | Thấp |
| Khuyến nghị | Nên thêm (Rất tốt cho RP sinh tồn dài hạn) |

## 2. Mod này làm gì?
Mod "Water Faded" làm lại cơ chế cúp nước của vanilla Project Zomboid B42:
- **Nước cũ đi và cạn dần:** Sau ngày cúp nước (Water Shutoff), nước đọng lại trong các vòi nước, bồn rửa, bồn cầu sẽ bị nhiễm khuẩn (Tainted) chứ không sạch mãi mãi. Đồng thời, lượng nước đọng này sẽ từ từ bốc hơi/cạn dần theo thời gian.
- **Hệ thống lọc nước (Tap Filter):** Mod cho phép người chơi chế tạo "Tap Filter" (Bộ lọc nước gắn vòi) từ chai nhựa và than củi. Bạn có thể dùng Cờ lê (Pipe Wrench) để gắn bộ lọc này vào các vòi nước/bồn rửa đã được nối ống với thùng hứng nước mưa (Plumbed). 
- Khi hứng nước từ vòi có gắn lọc, nước mưa nhiễm khuẩn sẽ tự động trở thành nước sạch, và bộ lọc sẽ bị trừ dần độ bền (đơn vị lọc). Khi hết hạn, bộ lọc hỏng và vòi lại chảy ra nước bẩn.

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Lọc nước tự động | Lấy nước từ bồn rửa đã nối ống (Plumbed) với thùng nước mưa | Bồn rửa có gắn Tap Filter và thùng chứa nước bẩn | Lấy được nước sạch. Filter bị trừ độ bền. Nước trong thùng mưa giảm đi. | Rất cao |
| 2 | Gắn Tap Filter | Chuột phải vào bồn rửa/vòi nước -> Chọn "Add Filter" (Thêm bộ lọc) | Bồn rửa phải được Plumbed. Cần cầm Cờ lê (Pipe Wrench) và có Tap Filter trong túi. | Nhân vật thực hiện hành động gắn. Vòi nước cập nhật trạng thái có lọc, Tap Filter biến mất khỏi túi. | Cao |
| 3 | Tháo Tap Filter | Chuột phải vào bồn rửa đã có lọc -> Chọn "Remove Filter" (Tháo bộ lọc) | Cần cầm Cờ lê (Pipe Wrench). Có chỗ trống trong inventory. | Bộ lọc được tháo ra, trả lại vào túi người chơi. Độ bền (số lần lọc còn lại) của bộ lọc được giữ nguyên. | Cao (Dễ sinh dupe đồ) |
| 4 | Nước bẩn sau ngày cúp nước | Hứng nước/uống nước từ vòi bình thường (Không nối thùng mưa) | Sau ngày cúp nước (Expiration Date do mod tính toán) | Nước lấy ra phải là nước bẩn (Tainted). Tooltip cảnh báo đỏ "Tainted Water". | Cao |
| 5 | Nước bốc hơi | Theo dõi lượng nước trong 1 bồn cầu/vòi nước không dùng | Để qua nhiều ngày ingame (Sau ngày cúp nước) | Lượng nước giảm dần mỗi ngày cho đến mức tối thiểu (MinimumWaterLeft). | Trung bình |

## 4. Danh sách item mod thêm

| Item ID | Tên hiển thị | Loại item | Weight | Capacity/Damage/Protection nếu có | Spawn từ đâu | Có craft được không | Nhận xét balance |
|---|---|---|---|---|---|---|---|
| WaterFaded.TapFilter | Tap Filter | base:normal | 0.1 | 200 lần lọc mặc định (FilterMaxUnits) | Không có spawn tự nhiên | Có | Rất cân bằng. Yêu cầu nguyên liệu tái chế hợp lý. Cần dùng Cờ lê để lắp đặt. |

## 5. Danh sách công thức crafting/recipe

| Recipe ID/Tên công thức | Input | Output | Skill yêu cầu | Nghề/Trait yêu cầu | Cần học sách/tạp chí | XP thưởng | Nhận xét rủi ro |
|---|---|---|---|---|---|---|---|
| MakeTapFilter | 1 Kéo/Dao (giữ lại), 1 Chai nhựa rỗng, 2 Than củi (charcoal), 2 Vải rách, 2 Băng dính (tape) | 1 TapFilter | Không | Không | Không | Không | Cân bằng tốt, nguyên liệu thân thiện với giai đoạn sau của game. Không có rủi ro tạo tài nguyên ảo. |

## 6. Sandbox Options

| Option | Kiểu dữ liệu | Giá trị mặc định | Min/Max hoặc Enum | Tác dụng | Gợi ý cấu hình cho server RP |
|---|---|---|---|---|---|
| WaterFaded.ExpirationMin | integer | 2 | 0 - 365 | Số ngày tối thiểu sau Water Shutoff thì nước đọng bị hỏng | Để mặc định (2) |
| WaterFaded.ExpirationMax | integer | 7 | 0 - 365 | Số ngày tối đa sau Water Shutoff thì nước đọng bị hỏng | Để mặc định (7) |
| WaterFaded.NeedFilterWater | boolean | true | - | Bật/Tắt cơ chế cần bộ lọc. | `true` |
| WaterFaded.WaterReductionRate| double | 0.15 | 0.0 - 1.0 | Tốc độ nước đọng bốc hơi (1.0 = bay hơi cực nhanh) | `0.10` hoặc `0.15` (Chậm lại chút cho sinh tồn) |
| WaterFaded.MinimumWaterLeft | double | 0.1 | 0.0 - 1.0 | Tỉ lệ nước tối thiểu luôn còn lại (Không bao giờ cạn 100%) | `0.1` |
| WaterFaded.TapSizeScalar | double | 0.2 | 0.05 - 100.0| Hệ số nhân lượng nước tối đa trữ trong vòi/bồn cầu | `0.2` |
| WaterFaded.FilterMaxUnits | integer | 200 | 1 - 2000 | Số đơn vị nước lọc được của 1 bộ Tap Filter trước khi hỏng | `200` (Rất hợp lý) |

## 7. Loot / Distribution / Spawn
Không phát hiện. Item "Tap Filter" chỉ có thể thu thập qua việc craft (Chế tạo) hoặc Admin cấp.

## 8. Nghề / Trait / Skill / XP
Không phát hiện mod can thiệp vào nghề nghiệp hay XP.

## 9. Vehicle / Map / UI nếu có
### UI
- Mod thêm Tooltip đỏ cảnh báo "Tainted Water" khi người chơi định uống nước đọng đã hết hạn.
- Mod thêm Context Menu "Add Filter" / "Remove Filter" khi chuột phải vào bồn rửa. Context menu được xử lý an toàn (Không lỗi nil nếu thiếu dụng cụ, chỉ bôi đỏ/khóa nút và báo thiếu gì).

## 10. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| Tính ngày hỏng nước | Server (`Server.initGlobalData`) | Có | Rất an toàn. Dùng `ModData` global. |
| Tính lượng nước cạn | Server (`Server.drainObjectFluid`) | Có | Rất an toàn. Quản lý qua `Events.EveryOneMinute`. |
| Trừ độ bền Filter | Server (`Server.installTakeWaterHook`) | Có | Rất an toàn. Gắn đè hàm `ISTakeWaterAction:transferFluid`. Khi client thao tác lấy nước, Server sẽ tự động kiểm tra và trừ lượng filter units tương ứng. |
| Gắn / Tháo Filter | Server (Từ Client gửi lệnh `RequestChangeTapFilter`) | Có | An toàn. Client gửi lệnh, Server sẽ chạy hàm `Shared.validateFilterChange` để check lại khoảng cách từ người chơi đến vòi, check túi đồ có Cờ lê không, check khoảng trống túi. Tránh việc dùng tool cheat gửi lệnh giả. |

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | Dupe Tap Filter | Cao | Cần 1 bồn rửa, 1 Tap Filter, 1 Cờ lê. Lắp vào và tháo ra nhiều lần, kết hợp lúc lag hoặc cancel action. | Tester A đứng lắp filter. Vừa chạy action xong, Tester B phá bồn rửa hoặc Tester A bấm ESC cancel. | Lắp vào và tháo ra chỉ có tối đa 1 Tap Filter. Tháo ra giữ nguyên độ bền cũ. | Bị nhân bản thành nhiều Tap Filter trong túi. |
| EXP-02 | Lỗi nước vô hạn | Trung bình | Có 1 bồn rửa cạn nước do bay hơi. | Chờ qua ngày cúp nước vài tuần. Thử hứng bình nước từ bồn rửa. | Nước trong vòi cạn dần và không cho hứng tiếp nếu lượng nước đọng < lượng cần thiết. | Nước đọng không bao giờ cạn, hứng được mãi mãi. |
| EXP-03 | Lọc nước nhưng không trừ độ bền | Cao | Bồn rửa Plumbed nối với thùng nước mưa đầy. Có gắn Tap Filter. | Bơm nước ra 50 chai nhựa đầy. | Bộ lọc hỏng sau khi lọc đủ `FilterMaxUnits` (mặc định 200). Lọc tiếp sẽ ra nước Tainted. | Bơm mãi ra nước sạch, filter không bao giờ hỏng. |

## 12. Checklist test cho tester

### 12.1 Test cài đặt và vào server
- [ ] Boot dedicated server B42.19 với mod.
- [ ] Mở Sandbox Options -> Đặt `Months After The Apocalypse` cao lên (để đảm bảo nước đã cúp và đọng lại lâu).
- [ ] Client join được server, không bị đỏ lỗi.

### 12.2 Test tương tác bộ lọc (Tap Filter)
- [ ] Craft một "Tap Filter".
- [ ] Xây một bồn rửa tay, đặt trên lầu một thùng nước mưa (Water Barrel). Nối ống (Plumb) chúng với nhau bằng Cờ lê.
- [ ] Cho nước bẩn (Tainted) vào thùng nước mưa.
- [ ] Chuột phải bồn rửa: Nút "Add Filter" phải có. Bấm gắn.
- [ ] Lấy bình nước rỗng, hứng nước từ bồn rửa. Nước lấy ra PHẢI sạch.
- [ ] Chuột phải bồn rửa: Chọn "Remove Filter" để tháo ra. Sau đó hứng lại. Nước lấy ra lúc này PHẢI là nước bẩn.

### 12.3 Test nước đọng (Water Expiration)
- [ ] Bật debug mode, chỉnh thời gian (Fast Forward) qua vài ngày sau thời điểm Water Shutoff (Cúp nước).
- [ ] Đi đến một nhà dân ngẫu nhiên.
- [ ] Chuột phải vào bồn cầu hoặc bồn rửa trong nhà.
- [ ] Check tooltip chữ Drink (Uống), phải có dòng đỏ báo "Tainted Water" (Do nước đọng đã hỏng).

### 12.4 Test Multiplayer
- [ ] Tester A gắn Tap Filter vào bồn rửa.
- [ ] Tester B (client khác) nhìn thấy bồn rửa có chữ "Remove Filter" (Biết là bồn đã có lọc).
- [ ] Tester B lấy nước, hệ thống vẫn cấp nước sạch.
- [ ] Disconnect và Reconnect, trạng thái bộ lọc của bồn rửa không bị biến mất.

## 13. Log cần theo dõi
Nếu xảy ra lỗi không gắn được lọc hoặc lỗi server, hãy tìm các từ khóa này trong file log server (do mod in ra):
- `[WaterFaded] fixture water has expired` (Báo hiệu nước toàn bản đồ bắt đầu bị nhiễm khuẩn)
- `[WaterFaded] tap filter expired on object` (Báo hiệu bộ lọc đã cạn và hỏng)
- `[WaterFaded] rejected filter change from` (Báo hiệu một player gửi lệnh gắn/tháo lọc không hợp lệ, có thể do hack/lag)
- `[WaterFaded] could not add fluid container` (Lỗi can thiệp vào vật thể nước)

## 14. Gợi ý chỉnh sửa cho admin
Mod làm cực kỳ chuẩn và tối ưu. Không cần sửa gì ở file code. Admin chỉ cần tinh chỉnh Sandbox Options (như `FilterMaxUnits` hoặc `WaterReductionRate`) sao cho phù hợp với độ hardcore của server.

## 15. Kết luận cho tester
- Đây là một mod rất thú vị, an toàn và tối ưu cho Server RP sinh tồn. Code xử lý Server-Authoritative rất chặt chẽ.
- Tester chỉ cần **test kỹ việc Tháo / Lắp Tap Filter** (EXP-01) xem có thể bị Dupe (nhân bản item) hoặc kẹt hành động khi 2 người cùng thao tác một lúc hay không.
- Test chắc chắn rằng thùng nước mưa chứa nước bẩn, qua bồn rửa có lọc thì ra nước sạch, nhưng khi bộ lọc hỏng hoặc tháo ra thì nước lại bẩn.

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Water Expiration | Hệ thống đếm giờ làm hỏng nước đọng và cạn dần rất ổn định. | Bug cạn nước | Thấp | Test skip thời gian xem nước trong bồn cầu có báo Tainted không. |
| Tap Filter (Lọc) | Tính năng gắn lọc trừ độ bền khi hứng nước viết hook rất tốt vào hệ thống action B42. | Dupe Filter | Trung bình | Test tháo lắp liên tục xem có dupe không. Test lọc cho tới lúc hỏng xem game có văng/lỗi không. |
| Multiplayer | Chuẩn Server-Authoritative. Giao tiếp Client-Server an toàn có validate đầy đủ. | Hack/Exploit | Thấp | Chỉ theo dõi console log nếu có ai bị báo "rejected filter change". |
