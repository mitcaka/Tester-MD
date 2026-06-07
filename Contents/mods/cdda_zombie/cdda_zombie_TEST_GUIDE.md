# HƯỚNG DẪN TEST MOD: CDDA Zombies

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | CDDA Zombies |
| Mod ID | CDDA_Zombie |
| Workshop ID | Chưa xác định |
| Phiên bản kiểm tra | B42.19 |
| Loại mod | gameplay / framework (Thêm chủng loại Zombie) |
| Có dependency | Không |
| Có hỗ trợ multiplayer | Có, nhưng tiềm ẩn rủi ro Desync (lệch đồng bộ) |
| Có thể thêm giữa mùa | Có |
| Cần wipe/map reset | Không cần |
| Mức rủi ro tổng thể | Cao (Nguy cơ lỗi hồi sinh xác chết và gửi command ảo từ client) |
| Khuyến nghị | Cần test cực kỳ kỹ lưỡng cơ chế hồi sinh xác chết (Necromancer) trên Server Multiplayer trước khi public. |

## 2. Mod này làm gì?
Mod này mang các chủng loại Zombie đột biến từ tựa game *Cataclysm: Dark Days Ahead (CDDA)* sang Project Zomboid.
- **Zombie đặc biệt:** Thêm các loại Zombie như Kẻ chạy nhanh (Feral), Kẻ hét to (Screamer/Screecher), Kẻ đẩy ngã (Brute/Wrestler), Phù thủy gọi hồn (Necromancer - hồi sinh xác chết), và Master (Nâng cấp zombie khác).
- **Cơ chế tiến hóa (Evolution):** Qua nhiều ngày sinh tồn, Zombie thường sẽ tự tiến hóa thành các biến thể nguy hiểm hơn.
- **Người chơi hóa Zombie:** Nếu người chơi chết, xác của họ sẽ được đánh dấu bằng 1 item ẩn (`CDDA.Player_Corpse`). Nếu bị Necromancer gọi dậy, xác đó sẽ biến thành "Survivor Zombie" (Zombie sinh tồn).

## 3. Danh sách chức năng cần test

| STT | Chức năng | Người chơi thao tác ở đâu | Điều kiện dùng | Kết quả đúng cần thấy | Mức ưu tiên test |
|---|---|---|---|---|---|
| 1 | Khả năng đặc biệt của Zombie | Tương tác/chiến đấu với Zombie | Gặp đúng loại Zombie đặc biệt | Zombie Brute đấm đẩy lùi người chơi. Grabber làm chậm người chơi. | Cao |
| 2 | Kẻ gọi hồn (Necromancer) | Quan sát Zombie Necromancer | Đứng gần xác chết thường | Necromancer hồi sinh xác chết nằm dưới đất thành Zombie sống lại. | Rất cao |
| 3 | Khả năng Tiến hóa (Master Zombie) | Quan sát Master Zombie | Đứng gần Zombie cấp thấp | Zombie cấp thấp được Master "nâng cấp" thành loại mạnh hơn. | Trung bình |
| 4 | Zombie hét (Screamer) | Gây tiếng động dụ Screamer | Screamer phát hiện người chơi | Phát ra âm thanh cực lớn, thanh hoảng loạn (Panic) của người chơi tăng vọt. | Cao |

## 4. Danh sách item mod thêm

| Item ID | Tên hiển thị | Loại item | Spawn từ đâu | Nhận xét balance |
|---|---|---|---|---|
| `Player_Corpse` | Không có (Item ẩn) | Normal, Weight 0 | Tự động sinh ra trong hòm đồ của người chơi khi người chơi chết. | Đây chỉ là "Tag" (Đánh dấu) để code nhận diện xác người chơi. Sẽ tự biến mất khi xác hồi sinh. An toàn. |

**Nhận xét:** Mod không thêm vật phẩm, vũ khí hay giáp nào.

## 5. Danh sách công thức crafting/recipe
Không phát hiện công thức nào trong mod này.

## 6. Sandbox Options
Mod có khá nhiều tùy chọn Sandbox nằm trong thẻ `CDDA_Zombies`:

| Option | Tác dụng | Gợi ý cấu hình cho server RP |
|---|---|---|
| `CDDAZombies.SandBox` | Cho phép mod can thiệp ghi đè (Override) sức mạnh/tốc độ của Zombie. | Tùy Admin. Nên test xem có bị đè cấu hình Zombie gốc của server không. |
| `CDDAZombies.EvoFactor` | Tốc độ tiến hóa (Mặc định 15). Giá trị càng cao, zombie đột biến càng nhanh theo thời gian sống sót của server. | Nên chỉnh thấp (< 5) cho server mùa dài hạn, tránh việc đầu mùa toàn quái vật mạnh. |
| `CDDAZombies.[Tên_Zombie]` | Tỉ lệ xuất hiện của các loại Zombie (Brute, Necromancer, Screamer...). | Admin tự cân đối tỉ lệ. |

## 7. Loot / Distribution / Spawn
Không phát hiện.

## 8. Nghề / Trait / Skill / XP
Không phát hiện.

## 9. Vehicle / Map / UI nếu có
**UI:**
- Mod có tích hợp chức năng hiển thị tên Zombie trên đỉnh đầu khi người chơi di chuột (Aim) vào chúng (Cần bật NameTag trong Mod Options).
- Text tên zombie đổi màu theo độ nguy hiểm.

## 10. Multiplayer và server authority

| Hành động | Ai quyết định theo code | Có an toàn MP không | Rủi ro |
|---|---|---|---|
| Cập nhật loại Zombie | Client gửi `UpdateZombieType` lên Server. | Không | Cao. Client có thể giả mạo loại Zombie. |
| Hồi sinh xác chết (Necromancer) | Client phát hiện và gửi lệnh `ReanimateCorpse` gồm tọa độ tương đối (x, y, z) lên Server. Server gọi hàm hồi sinh. | Không | Rất cao. Có thể bị lợi dụng để hồi sinh bất cứ xác nào trên bản đồ nếu gửi packet ảo. Tác giả mod có ghi chú tiếng Trung: *"似乎会在联机时导致超同"* (Có vẻ như sẽ gây lỗi đồng bộ khi chơi mạng ở đoạn getDeadBody). |
| Gán loại Zombie khi spawn | Server gửi `AssignZombieType` xuống Client | Có | An toàn. |

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ

| Mã test | Nghi vấn exploit | Mức độ | Điều kiện test | Cách test an toàn | Kết quả đúng | Dấu hiệu lỗi |
|---|---|---|---|---|---|---|
| EXP-01 | Desync xác chết (Hồi sinh lỗi) | Nghiêm trọng | Tìm 1 Necromancer, thả xác chết gần nó. Cần 2 Tester đứng xem. | Đứng xem Necromancer gọi xác dậy. Tester A và Tester B có thấy cùng 1 kết quả không? | Xác chết đứng dậy thành Zombie, đuổi theo người chơi trên màn hình của cả 2 Tester. | Tester A thấy zombie dậy, Tester B thấy xác vẫn nằm đất (Desync vật thể). Hoặc Crash Server. |
| EXP-02 | Hồi sinh xác player bị mất đồ | Cao | Người chơi chết. Để lại xác (chứa đồ). Đợi Necromancer gọi dậy. | Giết con Zombie vừa gọi dậy. Kiểm tra hòm đồ trên xác nó. | Đồ đạc của người chơi trước khi chết vẫn còn nguyên. | Bị xóa sạch đồ đạc khi biến thành Survivor Zombie. |
| EXP-03 | Lỗi lưu trữ tên/loại Zombie | Trung bình | Tắt server, bật lại. | Xem các con Zombie đặc biệt có bị biến lại thành Zombie thường không. | Giữ nguyên class (Brute vẫn là Brute). | Mất ModData, reset về Zombie thường. |

## 12. Checklist test cho tester

### 12.1 Test sinh tồn chiến đấu
- [ ] Dùng lệnh Admin spawn các loại Zombie đặc biệt ra xem có hoạt động đúng skill không (Brute đẩy lùi, Grabber làm chậm).
- [ ] Gây tiếng động dụ Screamer, xác nhận tiếng hét có tăng vọt chỉ số hoảng sợ (Panic) không.
- [ ] Dùng vũ khí cận chiến đánh Zombie. Xác nhận hiệu ứng đòn đánh đúng.
- [ ] Để Zombie Brute cào cắn, xem hoạt ảnh đẩy lùi có bị lỗi kẹt nhân vật (Stuck) không.

### 12.2 Test Multiplayer - Lỗi Hồi Sinh (Quan trọng nhất)
- [ ] 2 Tester cùng nhìn vào 1 khu vực.
- [ ] Admin dùng lệnh gọi 1 con Necromancer.
- [ ] Admin giết vài con Zombie thường quanh đó để làm xác chết mồi.
- [ ] Đợi Necromancer làm phép hồi sinh (Skill tự động chạy mỗi 5 phút in-game, có thể tua nhanh thời gian server để test).
- [ ] Quan sát xem 2 Tester có thấy xác chết đồng loạt đứng dậy không? Có bị văng game (Disconnect) không? Có báo lỗi Console đỏ rực góc dưới màn hình không?

### 12.3 Test Tên UI
- [ ] Cầm súng/vũ khí ngắm (Aim) vào Zombie đặc biệt.
- [ ] Xác nhận tên Zombie có nổi lên trên đầu không (nếu có Mod Options bật name tag).

## 13. Log cần theo dõi
Tìm các lỗi Exception liên quan đến:
- `CDDA_ZombieFunction.Reanim`
- `CDDA_ZombieFunction.Upgrade`
- `OnClientCommand` `CDDA_Zombie`

Đặc biệt chú ý nếu có lỗi `nil` ở hàm `getDeadBody()` hoặc `transmitModData()`.

## 14. Gợi ý chỉnh sửa cho admin

| Vấn đề | File/khu vực cần sửa | Mức ưu tiên | Hướng sửa |
|---|---|---|---|
| Lỗ hổng Client giả mạo lệnh Hồi sinh | `CDDA_Server.lua`, hàm `CDDAServerFunction.ReanimateCorpse` | Cao | Chuyển logic kiểm tra khoảng cách và quyền hồi sinh xác chết 100% sang Server-Side (đưa hàm `Reanim` vào `CDDA_ZombieUpdate` chạy trên server). Không nên tin tưởng tọa độ do Client gửi lên. |

## 15. Kết luận cho tester
- **Trọng tâm test:** Khả năng đồng bộ Multiplayer của các kỹ năng **Gọi Hồn (Necromancer)** và **Tiến Hóa (Master Zombie)**.
- Mod này được viết ban đầu cho Singleplayer và sau đó mới gắn thêm cơ chế gửi lệnh (Packet) qua lại giữa Client-Server. Có nhiều điểm Client quyết định rồi ép Server phải nghe (như việc gọi hồn).
- Do nguy cơ Desync vật thể và lỗi xác chết khá lớn, **tuyệt đối phải test trên Server Test có 2 người chơi trở lên** trước khi quyết định đưa vào Server chính thức.

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Đồng bộ Server-Client | Client gửi lệnh hồi sinh xác chết bằng tọa độ ngẫu nhiên. | Khai thác lệnh ảo / Desync | Nghiêm trọng | Test chức năng hồi sinh xác của Necromancer với 2 người chơi. |
| Gameplay/Combat | Bổ sung nhiều cơ chế chiến đấu thú vị. | Gây khó dễ đột ngột | Trung bình | Test bị Brute đẩy lùi có kẹt map không. |
| Cân bằng (Balance) | Đầu mùa thì dễ, cuối mùa zombie sẽ tiến hóa rất mạnh. | Phá vỡ độ khó | Thấp | Cấu hình lại `EvoFactor` trong Sandbox. |
