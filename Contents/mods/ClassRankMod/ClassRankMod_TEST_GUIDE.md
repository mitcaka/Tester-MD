# HƯỚNG DẪN TEST MOD: ClassRankMod

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | ClassRankMod |
| Mod ID | ClassRankMod |
| Workshop ID | Chưa xác định |
| Phiên bản kiểm tra | B42.19 |
| Loại mod | gameplay / RPG / framework |
| Có dependency | Không |
| Có hỗ trợ multiplayer | Có, Server quyết định chỉ số nhưng Client tự cộng XP. |
| Có thể thêm giữa mùa | Có |
| Cần wipe/map reset | Không cần |
| Mức rủi ro tổng thể | Trung bình (Lỗi farm XP ở Client) |
| Khuyến nghị | Cần test / Nên thêm nếu server thích phong cách RPG (Cày cuốc nhặt đồ). |

## 2. Mod này làm gì?
Mod này biến hệ thống trang phục (Clothing) của Project Zomboid thành phong cách game nhập vai RPG.
- **Giám định đồ (Appraise):** Các trang bị nhặt được sẽ chưa có chỉ số phụ. Bạn phải "Giám định" chúng.
- **Xếp hạng:** Khi giám định, trang bị sẽ ngẫu nhiên nhận được 1 hạng (Rank) từ F, E, D, C, B, A, S (S là cao nhất). Hạng càng cao, đồ càng xịn.
- **Chỉ số cộng thêm:** Trang bị sau khi giám định sẽ được cộng thêm các chỉ số phụ ngẫu nhiên (Ví dụ: Chống cắn, Tốc độ chạy, Giữ ấm...).
- **Cấp độ trang bị:** Bạn phải có Đủ Tổng Level Kỹ Năng (Tổng số level của tất cả các skill bạn có) thì mới mặc được trang bị cấp cao. Ví dụ, áo hạng S yêu cầu tổng 230 level kỹ năng các loại.
- **Kỹ năng mới:** Mod thêm 1 kỹ năng mới tên là `Appraisal` (Giám định). Càng giám định nhiều, kỹ năng này càng tăng, giúp bạn có cơ hội lấy được chỉ số cao hơn.

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Giám định (Appraise) trang bị | Chuột phải vào trang bị chưa giám định trong túi đồ -> `Appraise:` | Trang bị là quần áo. | Hiện thanh chạy (Timed Action). Hoàn thành sẽ có âm thanh ting ting, đổi tên món đồ thành dạng `[Tên đồ] [S]`, và cộng XP. | Rất cao |
| 2 | Mặc trang bị | Chuột phải vào đồ đã giám định -> `Equip` | Có đồ đã giám định. Tổng level kỹ năng phải lớn hơn yêu cầu của hạng đồ (Rank). | Nếu đủ điều kiện, nhân vật sẽ mặc được đồ và hưởng thêm chỉ số cộng thêm. Nếu không đủ, đồ sẽ bị tự động tháo ra và báo lỗi chữ đỏ trên đầu. | Cao |
| 3 | Tooltip chỉ số | Trỏ chuột vào đồ đã giám định | Có đồ đã giám định. | Sẽ hiện bảng thông báo yêu cầu người chơi xem món đồ được cộng trừ những chỉ số gì. | Trung bình |

## 4. Danh sách item mod thêm
Mod không thêm item vật lý mới. Mod chỉ thêm dữ liệu ảo (ModData) vào quần áo Vanilla.

## 5. Danh sách công thức crafting/recipe
Mod không thêm công thức chế tạo mới.

## 6. Sandbox Options
Mod có rất nhiều Sandbox Option nằm trong `ClassRankMod`. Dưới đây là các nhóm chính:

| Option | Tác dụng | Gợi ý cấu hình cho server RP |
|---|---|---|
| `*Threshold` (FThreshold -> SThreshold) | Số lượng giới hạn hoặc chỉ số trần của các rank. | Giữ nguyên mặc định. |
| `*Req` (FReq -> SReq) | Yêu cầu Tổng level kỹ năng để mặc được đồ hạng tương ứng. Ví dụ: F=1, S=230. | Nếu server RP chơi khó, nhân vật ít khi max skill thì nên giảm SReq xuống khoảng 150-180. Vì Vanilla B42 tổng số level skill kiếm được là có hạn. |
| `*Chance` (FChance -> SChance) | Tỉ lệ % xuất hiện các hạng khi giám định. Mặc định S = 3%. | Nếu muốn trang bị S cực kỳ hiếm để giao dịch economy, có thể giảm S xuống 1% và A xuống 2%. |

## 7. Loot / Distribution / Spawn
Không phát hiện. Đồ đạc vẫn lấy từ loot mặc định của game. Mod chỉ gắn context menu vào các món đồ đó.

## 8. Nghề / Trait / Skill / XP

| Nội dung | Thay đổi | Rủi ro balance | Cần test |
|---|---|---|---|
| Kỹ năng mới `Appraisal` | Tăng mỗi khi người chơi giám định thành công. | Cân bằng. | Kiểm tra xem giám định đồ rác hạng F có được điểm XP không. |
| Trait ClassRank | Nhân vật sẽ tự động nhận được các trait ẩn như `ClassRank S` hoặc `ClassRank F` để đánh dấu hạng. | An toàn. | Bật bảng Info (Phím J) xem các trait này hiển thị có đúng không. |

## 9. Vehicle / Map / UI nếu có
- **UI:** Thêm biểu tượng Icon Xếp Hạng (F, E, D, C, B, A, S) vào Context Menu và Tooltip (Bảng thông tin khi di chuột vào item). Thêm chữ màu `[S]`, `[A]` vào sau tên Item.

**Tester cần test:**
- [ ] Mở túi đồ chứa vài chục món đã giám định xem FPS có bị tụt khi di chuột vào không (Lỗi Tooltip nặng).

## 10. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| **Tính toán chỉ số ngẫu nhiên** | Server (`ClassRankMod_Server.lua`). Khi Client bấm giám định, nó sẽ báo Server lắc xí ngầu và trả về kết quả. | An toàn. | Client không thể tự fake đồ xịn hạng S. |
| **Cộng điểm XP kỹ năng Appraisal** | Client (`ClassRankMod_Action.lua` dòng 96). | **Không an toàn.** | XP được cộng ở Client sau khi nhận kết quả từ Server. Một client bị hack (Cheat) có thể chặn gói tin và tự spam chạy hàm này để lấy vô hạn XP Appraisal. |
| **Yêu cầu mặc đồ (Worthy)** | Client (`ClassRankMod_Equip.lua`). Khi mặc, client check tổng số level. Nếu nhỏ hơn yêu cầu, Client tự tháo đồ ra. | Tạm ổn. | Cheater có thể tắt hàm tự tháo đồ ở Client để mặc được áo hạng S từ level 1. Tuy nhiên ảnh hưởng không lớn lắm. |

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | Mặc đồ xịn khi chưa đủ Level | Trung bình | Tạo 1 nhân vật mới toanh (Level 0). Lấy 1 cái áo hạng S từ hòm admin. | Cố tình mặc cái áo hạng S đó vào người. | Hệ thống phát hiện không đủ Level (Tổng skill < 230) -> Báo đỏ trên đầu -> Tự động tháo áo ra lại. | Vẫn mặc được áo hạng S và có thêm chỉ số chạy nhanh, chống cắn. |
| EXP-02 | Farm XP Giám định | Thấp | Cầm hàng chục cái quần áo rác. | Bấm giám định liên tục từng món. | Cứ mỗi món được 5-15 XP. Phải làm từng cái, có thanh thời gian. | Nếu người chơi lợi dụng Auto-click để giám định rác lấy XP, admin có thể cấm hoặc giới hạn (Mod không cấm việc này). |

## 12. Checklist test cho tester

### 12.1 Test Giám định (Appraise)
- [ ] Bật server. Tạo nhân vật thường.
- [ ] Lấy 1 cái Áo Len (Sweater) Vanilla.
- [ ] Chuột phải vào Áo Len -> Có chữ `Appraise:`.
- [ ] Bấm Appraise, đợi thanh Timed Action chạy hết.
- [ ] Nghe thấy tiếng "Ting". Item đổi tên thành `Sweater [C]` (hoặc hạng khác).
- [ ] Bật bảng Skills, kiểm tra xem kỹ năng `Appraisal` có lên XP không.

### 12.2 Test Trang bị (Equip) và Yêu cầu (Worthy)
- [ ] Mở bảng Menu của admin, xin thêm điểm XP cực nhiều để nâng tất cả các skill lên Level 10 (Tổng skill > 230).
- [ ] Mặc thử cái `Sweater [S]` (Nếu quay ra, hoặc mượn admin). Xác nhận mặc thành công.
- [ ] Bật bảng theo dõi nhân vật, xác nhận các chỉ số như Chạy Nhanh (Run Speed), Cách Nhiệt (Insulation) bị thay đổi theo Tooltip ghi trên đồ.
- [ ] Xóa nhân vật, tạo lại nhân vật level 1. Mặc cái áo `[S]` đó lại. Xác nhận KHÔNG THỂ mặc, áo bị tự tháo ra.

### 12.3 Test Cởi đồ (Unequip)
- [ ] Đang mặc đồ hạng C, có cộng thêm 10 Chống cắn (Bite Defense).
- [ ] Tháo đồ ra cất vào balo.
- [ ] Xác nhận chỉ số Chống cắn của nhân vật trở về bình thường, không bị giữ lại chỉ số buff.

### 12.4 Test Admin Debug
- [ ] Đăng nhập quyền Admin/Moderator.
- [ ] Trỏ vào 1 món đồ đã giám định, chuột phải sẽ thấy menu con tên là `DEBUG:`.
- [ ] Menu này cho phép ReAppraise (Giám định lại) món đồ đó liên tục. Xác nhận người chơi thường KHÔNG THẤY menu này.

## 13. Log cần theo dõi
Nếu quá trình Appraise bị lỗi không ra đồ, hãy mở Console Server và tìm:
- `[ClassRankMod] Server: item not found for ID` (Lỗi mất đồng bộ Item ID giữa client và server).
- `[ClassRankMod] randomizeStats: no valid stats` (Trang bị này không có chỉ số nào hợp lệ để cộng điểm, thường do Mod quần áo khác cấu trúc).

## 14. Gợi ý chỉnh sửa cho admin

| Vấn đề | File/khu vực cần sửa | Mức ưu tiên | Hướng sửa |
|---|---|---|---|
| Server RP quá khó đạt SReq | Chỉnh `SandboxOptions` | Cao | Chỉnh SReq xuống 180-200. BReq xuống 100. |
| XP cộng tại Client | `ClassRankMod_Action.lua` | Thấp | (Phức tạp) Muốn chống hack tuyệt đối thì phải chuyển `pl:getXp():AddXP` lên file `ClassRankMod_Server.lua` và dùng `sendServerCommand` trả XP về cho Client. Tuy nhiên Zomboid ít khi anti-cheat kỹ vậy, có thể bỏ qua. |

## 15. Kết luận cho tester
- Mod làm rất tốt, trải nghiệm cực kỳ thú vị giống game cày cuốc RPG (Diablo, POE).
- **Trọng tâm test:** Test thử **các loại quần áo từ Mod khác** xem có giám định được không, hay chỉ giám định được đồ Vanilla. Đôi khi đồ mod lạ sẽ bị báo đỏ.
- Hoàn toàn có thể cho vào server Mùa dài hạn vì tính năng Giám định tạo ra giá trị cày cuốc (Economy) vô tận, người chơi sẽ không bao giờ vứt quần áo cũ đi mà sẽ gom về để "quay gacha".

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Cơ chế giám định | Server tính toán chỉ số ngẫu nhiên rất an toàn, không sợ fake đồ. | Hack Item | Thấp | Test giám định trên 2 nhân vật cạnh nhau. |
| Cân bằng (Balance) | Cần xem xét lại yêu cầu Tổng Level của từng mốc áo để phù hợp server (Sandbox). | Đồ yêu cầu quá cao | Trung bình | Admin tự điều chỉnh Sandbox. |
| Chỉ số cộng thêm | Chỉ số cộng thêm được gỡ bỏ đúng cách khi cởi đồ. | Lỗi cộng đồn | Thấp | Thử mặc vào, cởi ra liên tục xem có bị cộng dồn phòng thủ không. |
