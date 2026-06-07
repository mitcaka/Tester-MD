# HƯỚNG DẪN TEST MOD: GatchaMod

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | GatchaMod |
| Mod ID | GatchaMod |
| Workshop ID | Chưa rõ |
| Phiên bản kiểm tra | B42.19 |
| Loại mod | Gameplay / UI / Item |
| Có dependency | Không |
| Có hỗ trợ multiplayer | Có (Code Server-side được thiết kế chuẩn cho MP). |
| Có thể thêm giữa mùa | Có |
| Cần wipe/map reset | Không |
| Mức rủi ro tổng thể | Thấp |
| Khuyến nghị | Rất khuyên dùng cho Server Roleplay để tạo các Event hoặc khu vực mua sắm bằng Token. |

## 2. Mod này làm gì?
Mod thêm một hệ thống **Máy Gacha (Vòng quay may mắn/Máy bán hàng tự động)**. 
- Admin có thể spawn các cỗ máy Gacha này ra map. 
- Admin có quyền thiết lập tỷ lệ thắng (Win Rate) và cấu hình đồ thưởng bên trong máy.
- Người chơi thường sẽ nhặt hoặc được Admin phát các Đồng Token (Vàng, Bạc, Xanh).
- Người chơi dùng Token để nhét vào máy và bấm quay thưởng. Nếu thắng, phần thưởng ngẫu nhiên sẽ rơi thẳng vào túi đồ của người chơi, kèm theo âm thanh và hiệu ứng máy nhấp nháy, hiện chữ Halo "WIN!".
- Người chơi không thể đập vỡ máy bằng búa tạ (Sledgehammer) hay mở kho đồ của máy ra để ăn cắp đồ bên trong (Chỉ Admin mới làm được).

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Quay máy Gacha | Đứng gần máy Gacha -> Bấm chuột phải -> Chọn Spin | Có đủ số lượng Token yêu cầu trong túi đồ | Mất Token. Nhận được một vật phẩm ngẫu nhiên vào túi. Máy nháy đèn và báo WIN. | Rất cao |
| 2 | Quay x5, x10 | Đứng gần máy Gacha -> Bấm chuột phải -> Chọn Spin xN | Có số Token tương ứng | Mất Token. Nhận được N phần thưởng. | Rất cao |
| 3 | Khóa bảo vệ máy (Anti-grief) | Dùng búa tạ (Sledgehammer) đập máy, hoặc cố mở Inventory máy | Là Player bình thường | Không thể đập máy. Không thể kéo thả đồ trong máy vào túi mình. | Cao |
| 4 | Spawn máy (Admin) | Chuột phải vào đất -> Spawn Spinners | Là Admin | Menu xổ ra chọn loại máy. Hiện hình con trỏ, bấm chuột trái sẽ đặt máy xuống. | Trung bình |
| 5 | Chỉnh tỷ lệ thắng (Admin) | Chuột phải vào máy Gacha -> Adjust Win Rate | Là Admin | Hiện bảng UI cho phép nhập tỷ lệ thắng (Từ 1-100%). | Trung bình |

## 4. Danh sách item mod thêm

| Item ID | Tên hiển thị | Loại item | Weight | Capacity/Damage/Protection nếu có | Spawn từ đâu | Có craft được không | Nhận xét balance |
|---|---|---|---|---|---|---|---|
| `Gatcha.Token1` | Token1 (Đồng vàng) | Vật phẩm (Junk) | 0.01 | N/A | Admin cấp / Loot (nếu cấu hình) | Không | Dùng để làm tiền tệ quay máy. Hoàn toàn cân bằng. |
| `Gatcha.Token2` | Token2 (Đồng bạc) | Vật phẩm (Junk) | 0.01 | N/A | Admin cấp / Loot (nếu cấu hình) | Không | Tương tự Token1. |
| `Gatcha.Token3` | Token3 (Đồng xanh) | Vật phẩm (Junk) | 0.01 | N/A | Admin cấp / Loot (nếu cấu hình) | Không | Tương tự Token1. |

*(Lưu ý: Script item đang thiếu thuộc tính DisplayName, game sẽ lấy tên mặc định dựa theo ID)*

## 5. Danh sách công thức crafting/recipe
Không phát hiện công thức crafting nào trong source mod.

## 6. Sandbox Options

| Option | Kiểu dữ liệu | Giá trị mặc định | Min/Max hoặc Enum | Tác dụng | Gợi ý cấu hình cho server RP |
|---|---|---|---|---|---|
| `GatchaMod.DefaultPrice` | integer | 1 | Min = 0, Max = 32256 | Giá quay mặc định (Số token mỗi lần quay) | `1` hoặc tuỳ hệ thống tiền tệ của Server. |
| `GatchaMod.DefaultCurrency` | string | Gatcha.Token1 | N/A | ID của đồng Token mặc định dùng để quay | Để mặc định là `Gatcha.Token1`. |

## 7. Loot / Distribution / Spawn
Mod không can thiệp vào file phân bổ Loot (Distribution). Nghĩa là các Đồng Token sẽ KHÔNG tự động sinh ra trong các tủ đồ nhà dân, và máy Gacha cũng KHÔNG tự mọc lên ngoài đường. 
Tất cả đều do Admin quyết định (Tự spawn máy, tự làm Event phát Token hoặc tự dùng mod Loot bổ sung để cho Token rớt ra từ Zombie). Rất an toàn và dễ kiểm soát cho Economy.

## 8. Nghề / Trait / Skill / XP
Không phát hiện mod chỉnh sửa hay thêm bất cứ thay đổi nào về Nghề/Trait/XP.

## 9. Vehicle / Map / UI nếu có

### Vehicle / Map
Không phát hiện.

### UI
- **Context Menu:** Thêm "Play Gacha" cho người chơi. Thêm "Spawn Spinners" cho Admin. Thêm "Adjust Win Rate" ở cửa sổ Inventory của máy cho Admin.
- **Panel UI:** Có popup chỉnh Win Rate (`GatchaMod_WinRate.lua`). Popup này hiển thị slider mượt mà và hoạt động chuẩn.

## 10. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| Bấm nút "Spin" | Client | - | Bấm xong nhân vật chạy tới máy, khóa máy lại (Anti-spam bằng LockMachine) và gửi `RequestSpin` lên Server. |
| Xác nhận thanh toán | Server (`GatchaMod_Server.lua`) | Có (Rất an toàn) | Server tự kiểm tra khoảng cách của người chơi (DistToSquared < 16). Server tự đếm lại số Token trong túi. Nếu đủ, Server xóa Token và Add item thưởng vào túi. Code xử lý chống Dupe/Cheat rất chuẩn B42. |
| Đánh cắp đồ trong máy | Cả hai | Có | Override hàm `ISGrabItemAction:isValid` và `ISInventoryTransferAction:isValid`. Nếu là người chơi thường, chuột sẽ bị chặn lại không cho kéo đồ ra khỏi máy Gacha. (Chỉ Admin mới làm được). |
| Đập máy Gacha | Cả hai | Có | Override `ISDestroyCursor.canDestroy`, nếu không phải Admin sẽ không xuất hiện tuỳ chọn đập búa tạ. |

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | **Spam nút quay** | Thấp | Có đủ Token cho 1 lần quay | Hai người cùng bấm quay 1 cái máy cùng 1 lúc, hoặc 1 người bấm Spam click liên tục vào lệnh Spin. | Máy khóa 5 giây, chỉ trừ tiền 1 lần quay và trả về 1 món đồ. Người bấm chậm hơn không bị trừ tiền. | Bị trừ 1 Token nhưng máy nhả ra 2-3 phần thưởng, hoặc trừ Token mà không ra phần thưởng. |
| EXP-02 | **Ăn cắp đồ trong kho máy** | Cao | Đứng cạnh máy đã được Admin nạp đầy đồ thưởng bên trong | Mở bảng Loot, xem bên trong máy Gacha có đồ không. Cố tình bấm chuột phải -> Grab, hoặc kéo thả đồ từ máy sang túi đồ của mình. | Bảng Inventory sẽ từ chối kéo đồ, báo viền màu đỏ. | Kéo thành công vật phẩm từ trong máy ra túi cá nhân mà không tốn Token quay. |
| EXP-03 | **Xa tầm với vẫn quay được** | Thấp | Có đủ Token | Đứng cách máy thật xa (Cách 5-10 ô). Bấm chuột phải -> Spin. Sau đó bấm phím Di chuyển để ngắt hành động đi bộ lại gần máy. | Lệnh spin bị hủy hoặc server từ chối trả đồ. | Ngồi từ xa 10 ô vẫn bị trừ tiền và đồ chui vào túi. |

## 12. Checklist test cho tester

### 12.1 Test Admin Setup (Vai trò Admin)
- [ ] Dùng lệnh Admin cấp cho mình 100 cái `Gatcha.Token1`.
- [ ] Đứng ra bãi đất trống. Chuột phải -> Spawn Spinners -> Chọn `GatchaMod_1` và đặt xuống đất.
- [ ] Mở Inventory của cái Máy vừa đặt (Loot Container). Thả vào đó 3 cây súng, 3 hộp đạn, 3 bình nước (Đây là Quỹ phần thưởng của máy).
- [ ] Chuột phải vào cái Máy -> Adjust Win Rate -> Kéo thanh slider xuống 50% (Tỷ lệ thắng).
- [ ] Đổi trạng thái sang Player bình thường (Tắt Admin mode / Invite 1 người chơi thường vào test).

### 12.2 Test User Play (Vai trò Người chơi thường)
- [ ] Tiến lại gần cái máy Gacha. Cố tình kéo thả cây súng từ máy sang túi mình. Kết quả: **Không kéo được**.
- [ ] Cố tình lấy Búa Tạ đập máy Gacha. Kết quả: **Không đập được**.
- [ ] Để sẵn `Gatcha.Token1` trong người. Bấm chuột phải vào máy -> Chọn Spin x1.
- [ ] Nhân vật xoay người lại, thực hiện TimedAction, có tiếng xèng kêu.
- [ ] Kết thúc thanh quay, túi đồ bị trừ 1 Token, có chữ WIN hiện lên đầu và đồ được add thẳng vào túi đồ (Hoặc ra đồ, hoặc trượt do lúc nãy Admin chỉnh tỷ lệ 50%).
- [ ] Cố tình spam chuột "Spin x5" khi máy đang quay. Máy sẽ hiện chữ đỏ "Máy đang bận...".

## 13. Log cần theo dõi
- Lỗi `GatchaMod_Server.lua` hoặc Exception ở `OnClientCommand`: Nếu console báo đỏ dòng này khi user bấm Spin, chức năng trả đồ sẽ bị liệt. Admin cần theo dõi kĩ log khi test Multiplayer.

## 14. Gợi ý chỉnh sửa cho admin
- **Về item tên hiển thị:** Các đồng xu `Token1`, `Token2`, `Token3` đang thiếu bản dịch (Translation) nên ingame có thể chỉ hiện là `Token1` chứ không hiện thành `Đồng Vàng Gacha`. Admin có thể viết thêm file `Translate/VN/ItemName_VN.txt` đính kèm theo máy chủ để việt hóa tên các đồng Token này nếu muốn RP chuẩn hơn.

## 15. Kết luận cho tester
Mod GatchaMod là một mod được viết cực kỳ chắc tay và chuyên nghiệp cho môi trường Multiplayer B42. Toàn bộ tính toán quan trọng (Trừ tiền, Quay random đồ, Trả đồ) đều được đẩy lên Server xử lý (Server Authority), đồng thời modder đã block toàn bộ các chức năng kéo đồ, đập phá đối với Player thường. 
Rủi ro Exploit gần như bằng KHÔNG. 
Tester chỉ cần check lại xem UI hoạt động có đúng như mô tả không là có thể duyệt. Mod hoàn toàn sẵn sàng cho Server thật.

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Server logic | `GatchaMod_Server.lua` xử lý toàn bộ transaction. Kèm tính toán khoảng cách và số dư Token rất đầy đủ. | Dupe / Lỗi xử lý | Thấp | Cố tình spam bấm nút Spin nhiều lần để check Anti-spam có hoạt động không. |
| Anti-grief | Override `ISInventoryTransferAction` và `ISDestroyCursor` để khóa người chơi. Không cho cướp đồ. | Mất trộm đồ trong máy | Thấp | Dùng acc người chơi thường cố gắng cướp đồ trong máy Gacha. |
| Economy | Không đẻ Token ra rác rưởi ngoài đường. Tất cả là do Admin quyết định. | Phá economy | Thấp | Không cần thiết. |
