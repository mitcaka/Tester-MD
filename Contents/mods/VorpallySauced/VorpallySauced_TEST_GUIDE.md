# HƯỚNG DẪN TEST MOD: VorpallySauced (Weapon Mastery System)

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | VorpallySauced - Weapon Mastery System |
| Mod ID | VorpallySauced |
| Workshop ID | Chưa xác định |
| Phiên bản kiểm tra | B42.19 (Hỗ trợ 42.15+) |
| Loại mod | gameplay / framework / weapon |
| Có dependency | Không |
| Có hỗ trợ multiplayer | Có (Kiến trúc Client-Server cực kỳ phức tạp và chặt chẽ) |
| Có thể thêm giữa mùa | Có |
| Cần wipe/map reset | Không cần |
| Mức rủi ro tổng thể | Trung bình (Mod can thiệp sâu vào combat, crafting và quản lý đạn) |
| Khuyến nghị | Nên thêm / Cần test kỹ (Phù hợp server RP dài hạn) |

## 2. Mod này làm gì?
Mod "VorpallySauced" là hệ thống thông thạo vũ khí (Weapon Mastery) cho B42.
- Khi người chơi dùng một vũ khí (melee hoặc súng) để giết zombie, vũ khí đó sẽ tích lũy số kill.
- Đạt mốc kill định trước, vũ khí sẽ tiến hóa và nhận thêm các Phụ tố (Prefix, Suffix) hoặc trạng thái Huyết thệ (Blooded) tăng mạnh chỉ số (Sát thương, Tốc đánh, Độ bền, Cỡ băng đạn...). Có hơn 18,000 tổ hợp.
- Cung cấp các quyển sách `Compendium` để mở khóa nhật ký khám phá (`Morrison's Field Journal`).
- Cung cấp vật phẩm `Vorpal Shard` để người chơi "roll" (tẩy tủy) lại các phụ tố của vũ khí.
- Mod xử lý hoàn toàn trên Server (Server-Authoritative) để tính kill, đảm bảo không thể dùng cheat engine hay client-side exploit để farm kill.

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Tích lũy Kill | Cầm vũ khí đánh chết Zombie | Vũ khí hợp lệ (Vanilla hoặc Mod) | Sau khi giết zombie, ModData vũ khí tăng kill. | Cao |
| 2 | Nâng cấp vũ khí | Tự động khi đạt đủ kill | Vũ khí đạt mốc kill (Ví dụ: 10, 30, 200) | Vũ khí đổi tên (có thêm Prefix/Suffix), nhận buff chỉ số, sửa chữa độ bền (nếu cấu hình bật). | Cao |
| 3 | Eject Magazine (Súng) | Bấm tháo băng đạn khỏi súng | Súng có phụ tố tăng cỡ băng đạn (ClipSize) | Băng đạn rớt ra phải mang theo chỉ số Bonus của súng, tên băng đạn đổi thành có Prefix/Suffix tương ứng. | Cao (Dễ lỗi dupe) |
| 4 | Craft Transfer (Chuyển hồn) | Nấu ăn/Chế tạo/Sửa chữa tiêu hao vũ khí | Dùng vũ khí đã Blooded làm nguyên liệu craft | Vật phẩm tạo ra (nếu là vũ khí hoặc WeaponPart) sẽ kế thừa toàn bộ Kill và Phụ tố của vũ khí cũ. | Rất cao (Dễ lỗi dupe) |
| 5 | Dùng Vorpal Shard | Chuột phải vào Vorpal Shard -> Dùng lên vũ khí | Có Vorpal Shard (3 lần dùng) và vũ khí có phụ tố | Vũ khí bị đổi ngẫu nhiên phụ tố, Vorpal Shard giảm 1 lần dùng. | Trung bình |

## 4. Danh sách item mod thêm

| Item ID | Tên hiển thị | Loại item | Spawn từ đâu | Có craft được không | Nhận xét balance |
|---|---|---|---|---|---|
| CompendiumAwakening -> CompendiumBlooded | The Stir Vol. I -> VIII | Sách (Literature) | Tủ sách, thư viện (Loot) | Không | Giúp mở khóa lore và UI theo dõi. Cân bằng. |
| MorrisonsFieldJournal | Morrison's Field Journal | Sách | Tự cấp khi đọc Compendium / Craft | Có (từ sổ tay cũ) | Chỉ là UI hiển thị tiến trình cá nhân. |
| VorpalShard | Vorpal Shard | Drainable (3 uses) | Tự rớt khi max Blooded vũ khí | Không | Quý hiếm, dùng để reroll vũ khí. Phù hợp economy. |

## 5. Danh sách công thức crafting/recipe

| Recipe ID/Tên công thức | Input | Output | Skill yêu cầu | XP thưởng | Nhận xét rủi ro |
|---|---|---|---|---|---|
| MakeMorrisonsFieldJournal | 1 Sổ tay (Notebook/Journal...) + Bút | MorrisonsFieldJournal | Không | 0 | Không có rủi ro, craft bù khi mất sổ. |

**Rủi ro từ CraftTransfer.lua (Cực kỳ quan trọng):**
Mod can thiệp vào hành động `ISHandcraftAction:performRecipe` của toàn bộ game. Khi bạn dùng 1 vũ khí có "Hồn" (đã có Affix) làm nguyên liệu craft (ví dụ: tháo cán rìu, đập vỡ, hoặc chế tạo vũ khí mới từ vũ khí cũ), hệ thống sẽ tìm cách "chuyển hồn" sang vật phẩm đầu ra.
-> Cần test kỹ các công thức rã đồ (Dismantle) xem có sinh ra nhiều bản sao của Hồn vũ khí không.

## 6. Sandbox Options

Mod cung cấp rất nhiều tùy chọn, dưới đây là các cấu hình quan trọng cho Server RP:

| Option | Tác dụng | Gợi ý cấu hình cho server RP |
|---|---|---|
| VorpallySauced.EnableFirearmAffixes | Cho phép súng cũng được nhận nâng cấp | `true` |
| VorpallySauced.PrefixKillsMin/Max | Mốc kill nhận Prefix (Từ 10-29 mặc định) | Chỉnh lên 50-100 để cày cuốc lâu hơn |
| VorpallySauced.SuffixKillsMin/Max | Mốc kill nhận Suffix (Từ 30-70 mặc định) | Chỉnh lên 150-300 |
| VorpallySauced.BondingKillsMin/Max | Mốc kill đạt Blooded (200-400 mặc định) | Chỉnh lên 500-1000 cho mùa dài hạn |
| VorpallySauced.AutoRepairOnUpgrade | Tự sửa full độ bền khi nâng cấp | `false` (Nên tắt để thợ rèn/thợ mộc không mất việc) |
| VorpallySauced.ShardOnFullBonding | Thưởng Vorpal Shard khi max Blooded | `true` |

## 7. Loot / Distribution / Spawn
Mod chèn sách `Compendium` và `Vorpal Shard` vào các vùng loot (Bookstore, Library, GunStore...). Tỉ lệ spawn có thể kiểm soát. Không ảnh hưởng đến economy cơ bản.

## 8. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| Tính Kill | Server (Qua `OnHitZombie` và `OnZombieDead`) | Có | Rất an toàn. Server tự lưu Log đánh trúng và gán kill khi zombie chết. Client không thể gửi lệnh fake kill. |
| Random Affix | Server (`UpgradeManager.lua`) | Có | Rất an toàn. |
| Đồng bộ Băng đạn | Server (`MagazineSync.lua` Eject) | Có | Rủi ro nhỏ: Game giật lag có thể làm lỗi hiển thị đạn của súng. |
| Reroll Shard | Server (Nhận lệnh từ Client) | Có | An toàn. Server kiểm tra vũ khí và shard trước khi roll. |

## 9. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | CraftTransfer Dupe Hồn | Cao | Lấy vũ khí đã có Affix, dùng công thức rã đồ (ví dụ rã giáo lấy dao). | Giao cho tester nội bộ làm thử các công thức rã đồ. | Dao nhận được Affix, cán gỗ mất đi. | Cả dao và cán gỗ hoặc sinh ra 3-4 item đều giữ nguyên Affix cũ. |
| EXP-02 | Exploit Băng đạn | Cao | Dùng súng có Affix "+ ClipSize" (Tăng đạn). Lắp băng đạn đầy vào, tháo ra liên tục, đưa băng đạn cho người khác. | Nạp đạn đầy, tháo băng ra, nạp băng khác vào. | Băng đạn tháo ra giữ mức đạn tối đa + Bonus. Lắp băng thường vào súng không bị lỗi đạn ảo. | Đạn bị x2 hoặc MaxAmmo của súng/băng đạn tăng lên vĩnh viễn mỗi lần tháo lắp. |
| EXP-03 | Lửa cháy lan (Fire Affix) | Trung bình | Dùng vũ khí có Affix Lửa chém zombie. | Chém đến khi zombie cháy, dụ zombie chạy vào nhà/rừng. | Zombie cháy chết nhưng lửa KHÔNG lan ra sàn nhà/rừng (Do code mod đã set `setFireSpreadProbability(0)`). | Lửa cháy lan ra nhà cửa làm hỏng map. |

## 10. Checklist test cho tester

### 10.1 Test Hệ thống Kill & Nâng cấp
- [ ] Spawn một cây Rìu (Axe) thường.
- [ ] Chém chết 15-30 zombie.
- [ ] Xác nhận vũ khí tự nhiên được đổi tên (VD: "Bloody Axe") và có hiệu ứng chớp sáng/âm thanh báo hiệu.
- [ ] Kiểm tra độ bền (Durability) và Sát thương xem có được buff không.

### 10.2 Test Súng & Băng đạn (Đặc biệt lưu ý)
- [ ] Spawn một khẩu M9 và vài băng đạn.
- [ ] Bắn chết zombie cho đến khi M9 nhận dòng phụ tố tăng đạn (Clip Size).
- [ ] Tháo băng đạn hiện tại ra. Kiểm tra tên băng đạn rớt ra xem có chữ của Affix không.
- [ ] Kiểm tra xem sức chứa băng đạn tháo ra có lớn hơn bình thường không.

### 10.3 Test Reroll (Vorpal Shard)
- [ ] Spawn một `Vorpal Shard`.
- [ ] Chuột phải chọn dùng lên một vũ khí đã có Affix.
- [ ] Xác nhận vũ khí bị đổi Affix và Vorpal Shard mất 1 điểm durability/use.

### 10.4 Test CraftTransfer (Chuyển hồn)
- [ ] Cầm một con dao bếp (Kitchen Knife) đã max Affix (Blooded).
- [ ] Dùng dao này và Gậy gỗ để chế tạo Mũi giáo (Spear with Kitchen Knife).
- [ ] Kiểm tra cây giáo tạo ra: Nó PHẢI kế thừa toàn bộ Affix và Kill của con dao bếp.
- [ ] Rã cây giáo ra để lấy lại dao bếp. Con dao bếp lấy lại PHẢI giữ được Affix.

## 11. Log cần theo dõi
Nếu xảy ra lỗi mất hồn vũ khí hoặc lag đạn, tìm từ khóa này trong console server:
- `VorpallySauced`
- `CraftTransfer DIAG` (Ghi nhận quá trình chuyển hồn khi chế tạo)
- `Failed to apply magazine bonus`

## 12. Gợi ý chỉnh sửa cho admin

| Vấn đề | Hướng giải quyết |
|---|---|
| Người chơi cày max vũ khí quá nhanh | Mở `Sandbox Options`, tăng mạnh `PrefixKillsMax`, `SuffixKillsMax` và `BondingKillsMax` x3 x4 lần. |
| Thợ rèn thất nghiệp | Tắt option `AutoRepairOnUpgrade` trong Sandbox. Vũ khí lên cấp sẽ không tự động phục hồi độ bền nữa. |

## 13. Kết luận cho tester
- Đây là một mod **cực kỳ chất lượng và phức tạp**, xử lý Anti-cheat trên server rất chuẩn chỉ.
- Tuy nhiên, vì mod can thiệp vào cốt lõi combat và hệ thống băng đạn (Magazine), tester cần đặc biệt chú ý test kỹ **khả năng bị kẹt đạn, dupe đạn** khi tháo lắp đạn ở những khẩu súng đã có Affix tăng ClipSize.
- Ngoài ra, tester cần thử rã/ghép vũ khí (Spear) để xem ModData (Hồn vũ khí) có truyền đi chính xác không, tránh bị nhân bản vũ khí xịn.
