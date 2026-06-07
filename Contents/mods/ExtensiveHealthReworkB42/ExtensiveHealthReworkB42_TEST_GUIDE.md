# HƯỚNG DẪN TEST MOD: Extensive Health Rework (B42)

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | Extensive Health Rework Evolved B42 |
| Mod ID | ExtensiveHealthReworkEvolved |
| Workshop ID | Chưa xác định |
| Phiên bản kiểm tra | B42.19 |
| Loại mod | gameplay / framework / UI / item / recipe |
| Có dependency | Không |
| Có hỗ trợ multiplayer | Có, Server-Authoritative đồng bộ rất chặt chẽ |
| Có thể thêm giữa mùa | Có thể, nhưng những người chơi cũ sẽ được tạo máu (Blood Type) ngẫu nhiên khi vào game |
| Cần wipe/map reset | Không cần, đồ y tế sẽ tự động spawn vào loot pool thông qua script |
| Mức rủi ro tổng thể | Trung bình (do can thiệp rất sâu vào Core Body Damage) |
| Khuyến nghị | Cần test cực kỳ kỹ lưỡng trên Server Test trước khi public cho server RP. |

## 2. Mod này làm gì?
Mod này đại tu hoàn toàn hệ thống y tế (Health/Medical) của game để mang lại trải nghiệm Roleplay thực tế (Realistic).
- **Hệ thống Máu (Blood System):** Mỗi người chơi sẽ có nhóm máu riêng (A, B, AB, O, +/-), lượng máu riêng. Mất máu nhiều có thể bị ngất (Blackout). Có thể truyền máu, hiến máu.
- **Hệ thống Bệnh lý (Disease System):** Thêm hàng chục loại bệnh khác nhau như Cảm lạnh, Sốt, Ngộ độc thực phẩm, Nhiễm trùng máu (Sepsis), Uốn ván (Tetanus), Viêm phổi, Sốc nhiệt (Heat Stroke), và cả bệnh do xác chết (Corpse Sickness).
- **Thuốc men đa dạng:** Thêm hàng chục loại thuốc Tây y (Kháng sinh, thuốc giảm đau, thuốc kích thích) dạng vỉ, tuýp, và cả thuốc Đông Y (Thảo dược tự chế).
- **Giao diện mới:** Thay đổi bảng Health Panel của game. Thêm giao diện theo dõi sức khỏe cho bác sĩ (Medical Monitor, MP Examination). Thêm mini-game khâu vết thương.
- **Nghề nghiệp:** Có nghề Bác Sĩ (EHR Doctor), Bác sĩ Phẫu thuật (EHR Surgeon) và trait Patient Zero, Scalpel Master.

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Mở bảng Health UI | Bấm phím H | Bất cứ lúc nào | Bảng Health hiển thị đầy đủ thông tin Máu, Nhịp tim, Bệnh lý (nếu có). Không báo lỗi đỏ. | Rất cao |
| 2 | Lấy máu / Hiến máu | Chuột phải vào Túi máu rỗng (Empty Blood Bag) | Có kim tiêm/dụng cụ | Lượng máu của người chơi tụt xuống, túi máu chuyển thành túi có nhóm máu của người đó. | Rất cao |
| 3 | Truyền máu MP | Bác sĩ dùng túi máu/IV kit lên bệnh nhân (Medical Monitor UI) | Đứng gần bệnh nhân | Lượng máu của bệnh nhân phục hồi. Nếu truyền sai nhóm máu -> Bệnh nhân bị sốc (AHTR). | Rất cao |
| 4 | Dùng thuốc Tây Y | Chuột phải vào các vỉ thuốc / tuýp thuốc -> Uống/Bôi | Có thuốc trong người | Thuốc tiêu hao (giảm Delta), bệnh/triệu chứng thuyên giảm dần theo thời gian. | Cao |
| 5 | Chế tạo thuốc Nam (Đông Y) | Menu Crafting hoặc Chày & Cối | Tìm đủ thảo dược (tỏi, nha đam, chanh, hoa cúc...) | Ra được thuốc mỡ tự chế, trà giải cảm tự chế. | Trung bình |
| 6 | Mini-game khâu vết thương | Bị thương sâu -> Khâu | Đã bật chế độ Minigame trong Sandbox | Hiện UI khâu, làm đúng thì vết thương tốt lên, làm sai sẽ bị đau/chảy máu thêm. | Cao |
| 7 | Kiểm tra thi thể / Khám bệnh | Chuột phải vào player khác -> Examine | Có chức năng Bác sĩ / Y tá | Xem được chỉ số sức khỏe của người khác qua UI MP Examination. | Rất cao |

## 4. Danh sách item mod thêm

*(Đây là danh sách trích lược các item chính, vì mod thêm tới hàng trăm loại thuốc/thảo dược)*

| Item ID | Tên hiển thị | Loại item | Spawn từ đâu | Có craft được không | Nhận xét balance |
|---|---|---|---|---|---|
| `EmptyBloodBag` | Túi máu rỗng | Y tế | Bệnh viện, Nhà thuốc | Không | Cần kiểm soát chặt, tránh người chơi lạm dụng hiến máu tự do để giảm cân/farm XP. |
| `BloodBagOPos` | Túi máu O+ (Các loại máu khác tương tự) | Y tế, Perishable (Hỏng sau 2h) | Tủ lạnh bệnh viện, Bệnh nhân tự hiến | Có (bơm từ người ra) | Sẽ thiu/hỏng nếu không trữ đông. Cực kỳ RP. |
| `IVKit` | Bộ truyền dịch IV | Y tế | Bệnh viện | Không | Vật phẩm thiết yếu cho bác sĩ RP. |
| `Syringe` | Kim tiêm vô trùng | Y tế | Bệnh viện | Không | Item cơ bản. |
| `AntibioticOintment` | Tuýp thuốc mỡ kháng sinh | Y tế dạng bôi | Nhà thuốc | Không | Cân bằng tốt, chia làm nhiều lần dùng (multi-dose). |
| `ColdFluTablets` | Thuốc cảm cúm | Y tế dạng uống | Nhà thuốc, nhà dân | Không | Cần thiết để chữa bệnh cảm cúm khi đi mưa/lạnh. |
| `Epinephrine` | Bút tiêm Adrenaline | Y tế (Kích thích) | Trạm xá quân sự, bệnh viện | Không | Cực mạnh, cứu sống người ngất xỉu. Không nên cho spawn nhiều. |
| `HomemadeCoughSyrup` | Siro ho tự chế | Thảo dược | Không | Có (Craft) | Bù đắp khi thiếu thuốc Tây. |
| `SpiderwebBandage` | Băng gạc mạng nhện | Y tế / Vật liệu | Không | Có (Từ mạng nhện) | Dành cho sinh tồn nơi hoang dã. |

**Nhận xét:** Hầu hết thuốc Tây đều có dạng UseDelta (dùng được nhiều lần / chia liều). Chúng sẽ hỏng/hết nếu dùng quá đà. 

## 5. Danh sách công thức crafting/recipe

| Recipe ID/Tên công thức | Input | Output | Skill/Nghề yêu cầu | Cần học tạp chí | Nhận xét rủi ro |
|---|---|---|---|---|---|
| `MakePlantBasedAntibiotics` | Cối chày, Tỏi, Oregano, Xạ hương, Oải hương, Gừng | `PlantBasedAntibiotics` | Doctor: 6 hoặc PlantScavenging: 4 | Cần học (Có thể bị khóa sau trait) | Cân bằng. Yêu cầu nguyên liệu tươi (`EHRFreshMedicinalIngredients`). |
| `MakeHomemadeAntibioticOintment` | Mỡ động vật (Tallow/Lard), Mật ong, Tỏi, Thảo dược... | `HomemadeAntibioticOintment` | NT | Cần học | Rất RP, yêu cầu nhiều bước (đun mỡ). |
| `MakeHomemadeSleepingPills` | Cối chày, Hoa cúc, Xô thơm, Mật ong | `HomemadeSleepingPills` | NT | Cần học | Không OP, tạo ra thuốc ngủ tự nhiên. |
| `MakeSpiderwebBandage` | 15 Mạng nhện | `SpiderwebBandage` | NT | Cần học | Mạng nhện khó kiếm số lượng lớn, không sợ farm. |
| `StrainRenderedTallow` | Mỡ động vật đun sôi, Giẻ rách, Hộp rỗng | `Tallow` (Mỡ tinh chế) | NT | Cần học | Tiền đề để chế thuốc mỡ. |

**Nhận xét:** Mod quản lý Recipe khá tốt bằng cách yêu cầu thảo dược tươi (qua hàm `OnTest`).

## 6. Sandbox Options
Mod có tới **>100 Sandbox Options** nằm trong thẻ `ExtensiveHealthRework`. Dưới đây là các option quan trọng nhất cho Admin Server RP:

| Option | Tác dụng | Gợi ý cấu hình cho server RP |
|---|---|---|
| `BloodLossMultiplier` | Hệ số mất máu (Mặc định 2.0). | Để nguyên hoặc giảm xuống 1.5 nếu player than phiền mất máu quá nhanh khi bị thương hở. |
| `BloodRegenEnabled` | Bật tự hồi máu theo thời gian. | **True**. |
| `BlackoutEnabled` | Ngất xỉu khi thiếu máu / sốc. | **True** (Rất tốt cho RP cứu thương). |
| `DiseaseEnabled` | Bật toàn bộ hệ thống bệnh tật (Cảm, sốt, ngộ độc...). | **True**. |
| `SepsisEnabled` | Bật Nhiễm trùng máu (Dễ chết nếu không trị vết thương). | **True**. |
| `HealingRequiresFed` | Muốn vết thương lành thì phải ăn no. | **True**. |
| `HealingRequiresHydrated` | Muốn vết thương lành thì phải uống đủ nước. | **True**. |
| `HealingRequiresRested` | Muốn vết thương lành thì phải ngủ đủ giấc. | **True**. |
| `MedicalWatchRequired` | Phải đeo đồng hồ y tế mới đo được nhịp tim chi tiết. | **True** (Thúc đẩy RP bác sĩ). |
| `FirstAidXPEnabled` | Nhận thêm XP khi chữa bệnh / sơ cứu. | Tùy admin, có thể True nhưng giảm Multiplier xuống 0.5. |
| `StitchMinigameEnabled` | Bật Minigame khâu vết thương. | **True** (Gây hứng thú cho gameplay). |

## 7. Loot / Distribution / Spawn
- **Phân bổ:** Mod đã chèn thuốc men vào `EHR_MedicationSpawns.lua` và `EHR_Distributions.lua`.
- **Vị trí:** Tủ thuốc nhà tắm (Bathroom), Nhà thuốc (Pharmacy), Xe cứu thương, Phòng y tế trường học.
- **Tỉ lệ:** Được điều chỉnh qua Sandbox `MedicationLootMultiplier`.

**Tester cần làm:** 
- [ ] Chạy đến một hiệu thuốc (Pharmacy) ở Riverside hoặc Muldraugh, kiểm tra xem có spawn thuốc dạng Vỉ, Tuýp mới không. Tránh tình trạng thuốc tràn ngập thùng chứa gây hỏng kinh tế.

## 8. Nghề / Trait / Skill / XP

| Nội dung | Thay đổi | Rủi ro balance | Cần test |
|---|---|---|---|
| **Nghề: EHR Doctor** | Tăng First Aid, biết các công thức y khoa. | Cân bằng. | Kiểm tra xem lúc tạo nhân vật có chọn được không. |
| **Nghề: EHR Surgeon** | Tương tự Doctor, thiên về khâu vá, mổ. | Cân bằng. | Kiểm tra xem có bị lỗi điểm kỹ năng âm không. |
| **Trait: Patient Zero** | Nhân vật miễn nhiễm hoàn toàn virus Zombie (Knox Infection) nhưng là mầm bệnh lây cho người khác. | **Nghiêm trọng** (Có thể phá hỏng PvP/Lore RP). | Admin NÊN KHÓA trait này lại bằng Sandbox `PatientZeroTraitDisabled = true`. |
| **Trait: Scalpel Master** | Phẫu thuật nhanh, ít đau. | Cân bằng. | Cầm Scalpel khâu vết thương xem có chạy bình thường không. |

## 9. Vehicle / Map / UI nếu có
- **Vehicle/Map:** Không phát hiện.
- **UI (Rất đồ sộ):**
  - **Health Panel Mới:** Thay thế Health Panel cũ. Có icon giọt máu, nhiệt kế.
  - **MP Examination:** Bác sĩ khi Examine người khác sẽ hiện một màn hình UI riêng để kiểm tra.
  - **Stitch Minigame:** Giao diện bấm nhịp phách để khâu.

**Tester cần làm:** Mở Health UI liên tục xem FPS có bị sụt giảm không. UI này có thể conflict với các mod sửa Health Panel khác.

## 10. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| **Lưu trữ Nhóm Máu** | Server quyết định bằng random script, lưu vào `GlobalModData`. | Rất an toàn. | Client không thể tự fake nhóm máu của mình để phù hợp với kho máu. |
| **Bệnh tật, Ngất xỉu** | Server tính toán thông qua `EHR_Disease.lua`, đồng bộ về Client. | An toàn. | Được đồng bộ thông qua `EHR_ClientCommands.lua` (UpdateModData). |
| **Truyền máu** | Server tính toán tương thích (`EHR_Transfusion.lua`), xử lý trừ máu túi, cộng máu người. | An toàn. | Có check khoảng cách và inventory của cả hai người (Bác sĩ & Bệnh nhân). |
| **Dùng thuốc** | Client thực hiện `ISBaseTimedAction`, hoàn thành gửi về Server báo tiêu hao. | Cân nhắc. | Giống vanilla, nhưng có thể bị lợi dụng Cancel Action nếu server lag. |

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | Dupe túi máu (Máu vô hạn) | Cao | 2 Bác sĩ cùng truyền máu cho 1 bệnh nhân. | Cả 2 cùng click truyền chung 1 bịch máu trong tủ hoặc dưới đất. | Người click sau bị báo lỗi "Không còn vật phẩm" hoặc Action bị hủy. | 1 bịch máu dùng được cho 2 người cùng lúc -> Máu bệnh nhân tăng gấp đôi. |
| EXP-02 | Farm XP y tế từ Minigame | Trung bình | Tự làm đứt tay rồi tự khâu liên tục. | Dùng miểng kính đâm vào tay, sau đó dùng chỉ khâu, rồi lại tháo chỉ, rồi khâu lại. | Nhận được XP vừa phải, vết thương trở nên tồi tệ hơn (nhiễm trùng). | Nhận quá nhiều XP, lên cấp First Aid quá nhanh mà vết thương không sao. |
| EXP-03 | Lỗi lưu trữ bệnh sau khi Relog | Cao | Đang bị nhiễm trùng máu (Sepsis) thì out game. | Để nhân vật bị bệnh nặng sắp chết. Rút dây mạng/Thoát game. Đăng nhập lại. | Vẫn giữ nguyên bệnh, thời gian đếm bệnh tiếp tục. | Bệnh tự khỏi, thanh máu hồi phục -> Lợi dụng Relog chữa bệnh. |

## 12. Checklist test cho tester

### 12.1 Test cài đặt và Health UI
- [ ] Bật server, join game.
- [ ] Bấm phím H. Xác nhận UI Health mới hiện ra đẹp, không vỡ layout, không báo lỗi đỏ góc phải dưới màn hình.
- [ ] Đứng im 1 phút, kiểm tra console/log không bị spam lỗi.

### 12.2 Test Truyền máu Multiplayer (Cần 2 người)
- [ ] Player A (Bác sĩ), Player B (Bệnh nhân).
- [ ] Player B dùng lệnh Admin rút bớt máu bản thân cho gần chết (Hoặc đập vỡ kính để rách tay).
- [ ] Player A cất kim tiêm, dây IV, và Túi máu rỗng vào túi.
- [ ] Player A dùng túi rỗng rút máu từ Player B. Xác nhận thu được Túi Máu Gắn Nhãn (A, B, O...).
- [ ] Player A lấy Túi Máu đúng loại, tiến hành truyền lại cho Player B. 
- [ ] Xác nhận Player B hồi máu trở lại, không xuất hiện triệu chứng ngộ độc máu.

### 12.3 Test sử dụng thuốc
- [ ] Player A spawn một vỉ thuốc Kháng Sinh (PrescriptionAntibiotics) hoặc Cảm cúm.
- [ ] Player A chuột phải -> Uống (Take).
- [ ] Xác nhận vỉ thuốc bị vơi đi 1 chút (thanh độ bền giảm xuống). Không bị mất hẳn cả vỉ.

### 12.4 Test Minigame khâu vết thương
- [ ] Tạo vết thương rách sâu (Deep Wound).
- [ ] Dùng kim khâu (Suture Needle), tiến hành khâu.
- [ ] Chơi thử minigame hiện trên màn hình. Nếu bấm trúng, thanh tiến độ tăng. Bấm xịt, bị chảy máu.

### 12.5 Test Sốc Nhóm Máu
- [ ] Bác sĩ dùng túi máu Type A truyền cho bệnh nhân Type B.
- [ ] Bệnh nhân có biểu hiện khó thở, sốt cao, tụt máu nghiêm trọng (Sốc phản vệ AHTR).

## 13. Log cần theo dõi
Nếu UI Health không mở được hoặc máu không lưu, hãy tìm các từ khóa sau trong Console của Client và Server:
- `[EHR Server] getOrCreateBloodType` (Để xem Server có gán đúng nhóm máu không)
- `[EHR Client] UpdateModData` (Xem Client có nhận được dữ liệu máu không)
- `ExtensiveHealthRework/EHR_HealthPanelUI` (Nếu vỡ UI)
- `EHR_Transfusion` (Nếu truyền máu báo lỗi)

## 14. Gợi ý chỉnh sửa cho admin

| Vấn đề | Hướng sửa | Mức ưu tiên |
|---|---|---|
| Trait Patient Zero phá vỡ Lore | Khóa trait này trong Server Setting/Sandbox (`ExtensiveHealthRework.PatientZeroTraitDisabled = true`). | Cao |
| Sepsis (Nhiễm trùng máu) quá chết chóc | Giảm `SepsisSpeed` trong Sandbox từ 1.0 xuống 0.5. | Trung bình |
| Túi máu (BloodBag) hỏng quá nhanh | Admin có thể dặn người chơi bỏ vào tủ đông, vì theo code mod: Máu hỏng sau 2h ở nhiệt độ thường. | Thấp |
| Mod xung đột UI | Yêu cầu tắt bỏ tất cả các mod sửa Health Panel khác như "Mini Health Panel" nếu bị đè UI. | Cao |

## 15. Kết luận cho tester
- Đây là một trong những mod hệ thống Y tế **tuyệt vời nhất** cho B42. Tuy nhiên vì nó can thiệp rất sâu vào Core game, tester bắt buộc phải **test cùng 1 người khác** để xem các thao tác như truyền máu, khám bệnh (Examine) có bị delay hay lỗi đồng bộ không.
- Test kỹ việc **Relog (Thoát ra vào lại)** xem bệnh tật (cảm cúm, mất máu) có lưu trữ đúng không, tránh người chơi lợi dụng để chữa bệnh.

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Hệ thống UI | Thay đổi toàn bộ Health UI | Lỗi hiển thị, xung đột mod | Cao | Bấm H, tương tác khám bệnh. |
| Cơ chế Máu (Blood) | Rất sát thực tế, server quản lý tốt. | Khai thác dupe máu | Trung bình | Test chức năng truyền/rút máu nhiều lần. |
| Vật phẩm Y tế | Đa dạng, chia liều tốt (UseDelta). | Rác loot table | Thấp | Chạy ra hiệu thuốc xem đồ có xuất hiện hợp lý không. |
| PvP / RP | Tuyệt vời cho RP Bác sĩ, cứu hộ. | Phá vỡ cân bằng | Rất Thấp | (Admin) Khóa trait Patient Zero. |
