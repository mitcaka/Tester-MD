# HƯỚNG DẪN TEST MOD: Project Faded Car

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | Project Faded Car |
| Mod ID | ProjectFadedCar |
| Workshop ID | Chưa xác định |
| Phiên bản kiểm tra | B42.19 (Hỗ trợ 42.18+) |
| Loại mod | vehicle / gameplay / UI / maintenance |
| Có dependency | Không (Có tích hợp CommonSenseReborn/CSR nếu có) |
| Có hỗ trợ multiplayer | Có (Kiến trúc Client-Server rõ ràng) |
| Có thể thêm giữa mùa | Có (Hệ thống tự động inject data cho xe cũ) |
| Cần wipe/map reset | Không cần (Loot sẽ tự spawn vào ô mới khám phá) |
| Mức rủi ro tổng thể | Trung bình (Sửa sâu vào cơ chế Vehicle) |
| Khuyến nghị | Cần test (Hệ thống bảo dưỡng rất chi tiết, phù hợp RP nhưng cần check economy) |

## 2. Mod này làm gì?
Mod thay đổi hoàn toàn cơ chế bảo dưỡng xe của game:
- Thay vì chỉ sửa "Engine", mod chia động cơ thành 18 bộ phận nhỏ (Radiator, Water Pump, Spark Plugs, Belt...).
- Thêm chức năng độ hao mòn ảo (Virtual Wear), hiệu ứng hỏng hóc, và nguy cơ tai nạn khi sửa chữa (cháy nổ/thương tích).
- Cho phép phục hồi xác xe cháy/hỏng nặng (Wreck Restoration) và thay đổi động cơ (Engine Swaps).
- Thêm giao diện Dashboard và Engine Bay panel riêng biệt, thân thiện với người chơi.
- Server-side sẽ kiểm soát phần lớn logic sửa chữa, đảm bảo an toàn cho Multiplayer.

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Mở UI Engine Bay | Cạnh mui xe (Engine) | Đứng đúng vị trí / Có nút nổi (nếu bật) | Hiện panel chi tiết 18 bộ phận xe | Cao |
| 2 | Service/Sửa chữa bộ phận | UI Engine Bay | Cần bộ Kit tương ứng + Wrench + Level Mechanics | Tiêu hao Kit, tăng condition bộ phận, nhận XP | Cao |
| 3 | Châm chất lỏng (Oil/Coolant) | UI Engine Bay | Có bình chất lỏng (FreshMotorOil...) | Chất lỏng trong bình giảm, xe đầy chất lỏng | Cao |
| 4 | Engine Swap (Thay động cơ) | Context Menu / UI | Mechanics Lv5 (mặc định) + 2 Engine Parts | Động cơ được thay mới thông số | Trung bình |
| 5 | Wreck Restoration | Context Menu xác xe | Mechanics Lv6, MetalWelding Lv4 + Nguyên liệu | Xác xe biến thành xe hoạt động được | Trung bình |
| 6 | Crafting qua UI Mod | UI Mod (Menu Craft Supply) | Đủ nguyên liệu (VD: ScrapMetal, Screws...) | Trả đúng item Kit/Parts, mất nguyên liệu | Cao |
| 7 | Hao mòn tự nhiên | Chạy xe bình thường | Lái xe thời gian dài | Condition các bộ phận từ từ giảm, Heat tăng | Cao |

## 4. Danh sách item mod thêm

| Item ID | Tên hiển thị | Loại item | Weight | Capacity/Damage/Protection nếu có | Spawn từ đâu | Có craft được không | Nhận xét balance |
|---|---|---|---|---|---|---|---|
| EngineServiceKit | Engine Service Kit | Normal | 1.2 | - | Garage, Mechanic, CarSupply | Có (Từ EngineParts) | Phổ biến, dùng để sửa hệ thống dầu. |
| RadiatorServiceKit | Radiator Service Kit | Normal | 1.5 | - | Garage, Mechanic, CarSupply | Có (Từ EngineParts) | Sửa két nước. |
| WaterPumpKit | Water Pump Kit | Normal | 0.9 | - | Garage, Mechanic, CarSupply | Có (Từ EngineParts) | Dùng nhiều, trọng lượng ổn định. |
| SparkPlugSet | Spark Plug Set | Normal | 0.3 | - | Garage, Mechanic, CarSupply | Có (Từ EngineParts) | Nhẹ, dễ tích trữ. |
| DriveBelt | Drive Belt | Normal | 0.3 | - | Garage, Mechanic, CarSupply | Có (Từ EngineParts) | Nhẹ, dễ tích trữ. |
| TransmissionServiceKit | Transmission Service Kit | Normal | 1.8 | - | Garage, Mechanic, CarSupply | Có (Từ EngineParts) | Nặng, dùng cho hộp số. |
| FreshMotorOil | Fresh Motor Oil | Drainable | 1.0 | UseDelta 0.01 | Garage, Gas Storage, Trunk | Không | Có thể châm nhiều lần. |
| CoolantMix | Coolant Mix | Drainable | 1.0 | UseDelta 0.01 | Garage, Gas Storage, Trunk | Có (Từ WaterBottle) | Thay thế nước lã cho két nước. |
| TransmissionFluid | Transmission Fluid | Drainable | 1.0 | UseDelta 0.01 | Garage, Gas Storage, Trunk | Không | Phục vụ hộp số. |
| SalvagedEngine | Salvaged Engine | Normal | 18.0 | - | - | - | Item rất nặng (18kg), cẩn thận khi cầm tay. |

*Lưu ý:* Mod thêm tổng cộng khoảng 25 item (gồm nhiều Kit cho các bộ phận khác nhau). Hầu hết các Kit có thể tự quy đổi từ `Base.EngineParts` bằng giao diện craft của mod.

## 5. Danh sách công thức crafting/recipe

Mod này đã **xóa công thức `FabricateEngineParts` của vanilla** và thay bằng hệ thống craft riêng trong UI của Mod.

| Recipe ID/Tên công thức | Input | Output | Skill yêu cầu | Nghề/Trait yêu cầu | Cần học sách/tạp chí | XP thưởng | Nhận xét rủi ro |
|---|---|---|---|---|---|---|---|
| EnginePartsFromMaterials | 2 ScrapMetal, 1 SmallSheetMetal, 4 Screws, 1 ElectronicsScrap | 1 EngineParts | Mechanics Lv2 | - | - | Có (Tùy logic code) | Đắt hơn vanilla một chút, phù hợp kinh tế RP, ngăn chặn tạo Engine Part quá dễ. |
| Các loại Service Kit | 1 EngineParts | 1 Service Kit tương ứng | - | - | - | - | Quy đổi 1-1 từ Engine Parts. An toàn. |
| CoolantMix | 1 WaterBottle | 1 CoolantMix | - | - | - | - | Quy đổi từ bình nước. |
| GloveBoxRepairKit | 1 SmallSheetMetal | 1 GloveBoxRepairKit | - | - | - | - | Tiêu thụ SmallSheetMetal, hợp lý. |

*Nhận xét rủi ro:* Việc mod xóa recipe vanilla và thay bằng code Lua `PFC.craftSupply` là tốt để quản lý. Tuy nhiên, tester cần test kĩ quá trình craft trong game xem nguyên liệu có thực sự bị trừ đúng số lượng không, và có bị dupe nếu spam click/đóng UI không.

## 6. Sandbox Options

| Option | Kiểu dữ liệu | Giá trị mặc định | Min/Max hoặc Enum | Tác dụng | Gợi ý cấu hình cho server RP |
|---|---|---|---|---|---|
| EnableProjectFadedCar | boolean | true | - | Bật tắt toàn bộ mod. | true |
| RequireEngineOff | boolean | true | - | Yêu cầu tắt máy mới được sửa xe. | true (Rất hợp lý cho RP) |
| WearRateMultiplier | double | 0.5 | 0.0 - 5.0 | Tốc độ hao mòn xe ảo. | 0.5 (Tăng lên 1.0 nếu muốn hardcore) |
| FailureEffectSeverity | integer | 1 | 1 - 3 | Độ nghiêm trọng khi hỏng xe. | 2 (Tạo thêm tính kịch tính) |
| ServiceHazardChance | integer | 8 | 0 - 100 | Tỉ lệ tai nạn/thương tích khi sửa xe. | 5-10% |
| ServiceFireChance | integer | 4 | 0 - 100 | Tỉ lệ bốc cháy khi tai nạn sửa xe. | 1-2% (Để tránh người chơi vô tình đốt nguyên bãi xe) |
| ServiceRestorePercent | integer | 85 | 35 - 100 | Sửa tối đa được bao nhiêu %. | 85-90% (Để xe cũ vẫn giữ tính cũ kỹ) |
| EngineSwapMechanicsLevel | integer | 5 | 0 - 10 | Level Mechanics cần để thay động cơ. | 6 hoặc 7 (Cho RP Hardcore) |
| WreckRestoreMechanicsLevel | integer | 6 | 0 - 10 | Level Mechanics cần để phục hồi xác xe. | 7 hoặc 8 |
| WreckRestoreMetalWeldingLevel| integer | 4 | 0 - 10 | Level MetalWelding cần để phục hồi xác xe. | 5 hoặc 6 |
| WreckRestoreRequireMaterials | boolean | true | - | Yêu cầu tốn tài nguyên để phục hồi xác xe. | true |

## 7. Loot / Distribution / Spawn
Mod sử dụng `ProceduralDistributions` B42 chuẩn để nhét item vào map.

| Item | Container/Room/Zone xuất hiện | Tỉ lệ/weight | Nhận xét | Cần test |
|---|---|---|---|---|
| Các Service Kit | Garage, MechanicShop, CrateTools, Shelves, Trunk | Đa dạng từ 0.3 - 2.0 | Mod inject rải rác vào hầu hết các thùng đồ liên quan đến xe cộ. | Kiểm tra các tiệm cơ khí xem có bị ngập ngụa quá nhiều Kit, làm mất slot của item vanilla (cờ lê, kích...) hay không. |
| Dầu nhớt, Coolant | TrunkStandard, GloveBox, Fossoil, GasStorage | Rất thấp (0.15 - 0.4) trong cốp xe, cao hơn ở trạm xăng (2.8) | Có thể xuất hiện ở cốp xe, trạm xăng. | Kiểm tra xem spawn ở trạm xăng có quá dày đặc không. |

## 8. Nghề / Trait / Skill / XP

| Nội dung | Thay đổi | Rủi ro balance | Cần test |
|---|---|---|---|
| Sửa chữa | Nhận XP (từ 1 đến 8) mỗi lần sửa bộ phận. | Trung bình | Test xem người chơi có thể cố tình sửa các bộ phận giá rẻ (như bugi) liên tục trên cùng một xe để farm Mechanics XP không. (Mod có `effectCooldown` nhưng cần test thực tế). |
| Nghề nghiệp | Không thêm nghề/trait mới. | An toàn | |

## 9. Vehicle / Map / UI nếu có

### Vehicle
Mod không thêm xe mới nhưng thêm:
- Virtual Wear (Hao mòn ẩn tính theo lúc động cơ đang chạy).
- Heat (Nhiệt độ động cơ, nếu cao quá sẽ báo lỗi).
- Tích hợp đâm xe rớt độ bền bộ phận (Physics Impact Wear).

### Map
Không phát hiện (Không can thiệp Map).

### UI
- Thêm UI `PFC_Dashboard`, `PFC_EngineBayPanel`.
- Cần test kĩ UI này trên độ phân giải khác nhau (1080p, 1440p) xem có bị lệch, mất chữ hay lỗi Nil khi mở cùng lúc với hộp đồ (Inventory) không.

## 10. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| Sửa xe | Server (`PFC_Server.lua` nhận command) | Có | Thấp. Server validate `canServiceEngine` (khoảng cách) và `serviceBlocked` (động cơ đang chạy). |
| Craft Supply | Server (`PFC_Server.lua`) | Có | Thấp. Server gọi `PFC.craftSupply` để trừ đồ và gửi kết quả về client. |
| Tune Vehicle | Server (`PFC_Server.lua`) | Có | Thấp. Server có check level Mechanics >= 5 và check Wrench trước khi Tune. |
| XP Award | Client & Server | Trung bình | `addXp` có vẻ chạy trên client/shared khi hoàn thành action. Cần test kĩ vụ spam XP. |

*Nhận xét:* Kiến trúc mod viết cho MP khá chuẩn, sử dụng `Events.OnClientCommand` và thực hiện validate server-side. Chống được hack khoảng cách sửa xe và độ xe (TuneVehicle) cho player không đủ skill.

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | Spam craft Kit không tốn đồ | Cao | Mở UI Craft Kit (từ Engine Parts), spam click nút craft liên tục thật nhanh. | Giao cho tester nội bộ | Đồ bị trừ đúng số lượng, không bị âm item. | Lượng Kit sinh ra nhiều hơn lượng Engine Parts bị mất. |
| EXP-02 | Farm XP Mechanics | Trung bình | Sửa một bộ phận tốn ít tài nguyên (châm nước mát, thay bugi), lặp đi lặp lại. | Giao cho tester nội bộ | Lượng XP nhận được giảm dần hoặc có cooldown không cho sửa tiếp nếu đầy. | Nhận full XP liên tục, lên Max Level trong vài phút. |
| EXP-03 | Sửa xe xuyên tường/từ xa | Cao | Đậu xe sát tường, player đứng bên kia tường bật UI để sửa. | Giao cho tester nội bộ | Server từ chối lệnh sửa, báo lỗi khoảng cách/tầm nhìn. | Sửa thành công xuyên vật cản. |
| EXP-04 | Dupe xe khi Wreck Restore | Cao | 2 người chơi cùng nhấn phục hồi xác xe (Wreck Restore) cùng một lúc. | Test nội bộ trên server Dev 2 người | Chỉ 1 người làm được, người kia bị hủy action hoặc server reject. | Xuất hiện 2 xe hoặc 1 xe nhưng cả 2 bị trừ nguyên liệu. |

## 12. Checklist test cho tester

### 12.1 Test cài đặt và vào server
- [ ] Boot dedicated server B42.19 với mod.
- [ ] Client join được server không bị luaChecksum/scriptChecksum mismatch.
- [ ] Mở game không bị spam lỗi đỏ (Redbox) liên tục ở console.

### 12.2 Test UI và Hiển thị
- [ ] Tiến lại gần phần mui xe (Engine), chuột phải bật "Engine Bay" hoặc bấm nút nổi.
- [ ] UI hiện đầy đủ 18 bộ phận, không bị lỗi text `IGUI_...`
- [ ] Mở Dashboard khi đang ngồi trong xe.

### 12.3 Test Item và Crafting
- [ ] Spawn 10 `EngineParts` (Vanilla).
- [ ] Dùng UI của mod craft thử ra `EngineServiceKit`, `SparkPlugSet`, `DriveBelt`.
- [ ] Chế tạo thành công, đồ bị trừ đúng.
- [ ] Chuẩn bị ScrapMetal, Screws... để craft thử EngineParts qua mod.
- [ ] Spam nút craft xem có bị dupe nguyên liệu hay không.

### 12.4 Test sửa xe và tai nạn (Hazard)
- [ ] Đứng cạnh xe đang *nổ máy*. Thử sửa xe -> Phải báo lỗi yêu cầu tắt máy.
- [ ] Tắt máy, cầm Cờ lê (Wrench) và Kit tương ứng. Sửa 1 bộ phận.
- [ ] Điều chỉnh Sandbox `ServiceFireChance` = 100, `ServiceHazardChance` = 100.
- [ ] Cố tình sửa xe -> Phải xảy ra tai nạn (có thể là thương tích cho player hoặc bốc cháy nhỏ). *Cẩn thận khi test mục này.*

### 12.5 Test Multiplayer 2 người
- [ ] Player A mở UI mui xe và tiến hành thay Két nước (Radiator).
- [ ] Cùng lúc, Player B bước vào trong xe và nổ máy.
- [ ] Hệ thống phải ngắt hành động của Player A hoặc không cho Player B nổ máy.
- [ ] Player A vừa thao tác sửa xong, Player B mở UI xem condition bộ phận có được đồng bộ theo thời gian thực không.

## 13. Log cần theo dõi
Khi test, admin/tester mở console server và theo dõi:
- `[ProjectFadedCar]` : Log do mod tự in ra.
- `missing tile` / `missing texture`: Có thể bị khi load các model `EngineParts` tĩnh của mod.
- `Exception` trong `PFC_Core.lua` hoặc `PFC_Server.lua` khi 2 player tranh nhau tương tác xe.
- Theo dõi log anticheat của server xem thao tác `sendClientCommand` của mod có bị kick do type 12 (lua execute) không.

## 14. Gợi ý chỉnh sửa cho admin

| Vấn đề | File/khu vực cần sửa | Mức ưu tiên | Hướng sửa |
|---|---|---|---|
| Loot Kit quá nhiều | `PFC_Distributions.lua` | Trung bình | Giảm chỉ số weight ở các mục `coreKits` từ `1.2`, `1.4` xuống `0.5`, `0.6`. |
| Farm XP quá dễ | `PFC_Core.lua` (dòng chứa `addXp`) | Cao | Giảm các số `addXp(player, Perks.Mechanics, 4/5/8)` xuống 1 hoặc 2. |
| Người chơi tự ý đốt xe bằng Hazard | Sandbox Options | Cao | Đặt `ServiceFireChance` = 0 hoặc tối đa 1% để tránh troll trong server PvE/RP. |

## 15. Kết luận cho tester
- **Trọng tâm test:** UI Engine Bay, quá trình hao mòn ảo khi lái xe đường dài, và khả năng gây cháy nổ khi sửa xe (tai nạn nghề nghiệp).
- **Rủi ro cao nhất:** Tính năng craft Kit từ EngineParts có thể bị spam click dẫn tới âm nguyên liệu (do giao diện có thể không ngắt kiệp). Khuyến nghị test kĩ.
- **Có cần test trên server thật không?** KHÔNG. Bắt buộc test trên Server Test trước, vì mod sửa sâu vào logic update vehicle (Patch `Vehicles.Update.Engine` trên server) có thể gây lag nếu 50+ người chơi cùng chạy xe một lúc.

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Kiến trúc code MP | Khá tốt, validate bằng Server Authority | Thấp | An tâm | Đảm bảo không thể hack khoảng cách. |
| Crafting/Recipe | Chuyển qua UI Mod riêng thay vì Vanilla | Trung bình | Cần test dupe | Spam craft UI xem có dupe đồ không. |
| Farm XP | Mod thưởng XP khi sửa | Trung bình | Cần test farm | Lặp đi lặp lại thao tác rẻ tiền xem có lên max level lẹ không. |
| Sandbox Hazard | Tính năng cháy nổ/thương tích khi sửa xe | Cao | Cần chỉnh cấu hình | Admin nên giảm cực thấp tính năng Fire Chance. |
| Hiệu năng Server | Hook vào vòng lặp OnEngineUpdate | Trung bình | Cần theo dõi TPS | Lái 4-5 xe liên tục trên server test và check mức ngốn CPU. |
