# HƯỚNG DẪN TEST MOD: 1993lorevehiclepack

## 1. Thông tin nhanh

| Mục | Giá trị |
|---|---|
| Tên mod | 1993lorevehiclepack |
| Mod ID | 93lorevehiclepack |
| Workshop ID | Chưa xác định |
| Phiên bản kiểm tra | B42.19 (Phiên bản mod ghi là 2.7.451) |
| Loại mod | Phương tiện (Vehicle) - Nhưng hiện tại TRỐNG RỖNG |
| Có dependency | Không |
| Có hỗ trợ multiplayer | Chưa rõ (Không có file chạy) |
| Có thể thêm giữa mùa | N/A |
| Cần wipe/map reset | N/A |
| Mức rủi ro tổng thể | Nghiêm trọng (Lỗi thiếu file hoàn toàn) |
| Khuyến nghị | **Không nên thêm** (Bản mod đang bị lỗi mất file hoặc đang trong quá trình phát triển chưa có ruột). |

## 2. Mod này làm gì?
Theo mô tả `mod.info`, mod này nhằm mục đích thêm các phương tiện giao thông sản xuất từ năm 1986 đến 1993 vào game. 
Tuy nhiên, **HIỆN TẠI MOD NÀY HOÀN TOÀN TRỐNG RỖNG**. Bên trong thư mục mod chỉ có các file ảnh bìa (icon.png, preview.png) và thư mục trống, không hề có bất kỳ file code Lua, file Script phương tiện, Model 3D hay Texture nào.

Nếu bật mod này trên server, game sẽ chỉ nhận diện được tên mod nhưng **không có phương tiện nào được thêm vào**.

## 3. Danh sách chức năng cần test
Không có chức năng nào để test vì thiếu file code.

## 4. Danh sách item mod thêm
Chưa đủ dữ liệu để kết luận (Không có file `media/scripts/vehicles/`).

## 5. Danh sách công thức crafting/recipe
Không phát hiện.

## 6. Sandbox Options
Không phát hiện sandbox option trong source mod.

## 7. Loot / Distribution / Spawn
Chưa đủ dữ liệu để kết luận. Thư mục Spawn Distribution không có file.

## 8. Nghề / Trait / Skill / XP
Không phát hiện.

## 9. Vehicle / Map / UI nếu có

### Vehicle
Mục đích của mod là Vehicle, thư mục cấu trúc có tạo các folder như `media/models_X/Vehicles`, `media/scripts/vehicles`, `media/textures/Vehicles` nhưng **tất cả đều là thư mục rỗng**. Không có xe nào được khai báo.

## 10. Multiplayer và server authority
Chưa đủ dữ liệu để kết luận.

## 11. Các rủi ro exploit cần tester kiểm tra nội bộ
Không có mã độc hay exploit nào vì không có code. Rủi ro duy nhất là làm nặng danh sách mod vô ích.

## 12. Checklist test cho tester
**(Không cần test mod này cho đến khi có bản update bổ sung file)**.

## 13. Log cần theo dõi
Nếu bật mod này lên, có thể không gây ra lỗi đỏ nào cả vì bản chất game chỉ load thư mục rỗng.

## 14. Gợi ý chỉnh sửa cho admin

| Vấn đề | File/khu vực cần sửa | Mức ưu tiên | Hướng sửa |
|---|---|---|---|
| Thiếu file hoàn toàn | Toàn bộ mod | Rất cao | Admin vui lòng tải lại mod này từ Steam Workshop bằng lệnh `app_update 380870` hoặc kiểm tra lại quá trình copy file mod lên Server. Có vẻ như trong lúc copy từ máy cá nhân lên VPS, các thư mục con đã không được sao chép file bên trong. |

## 15. Kết luận cho tester
Mod hiện tại là "vỏ rỗng". Bạn hãy báo lại với Admin/Dev để kiểm tra lại file Mod này nhé. Không cần làm test ingame.

## 16. Bảng tổng hợp cuối

| Hạng mục | Nhận xét | Rủi ro | Mức độ | Tester cần làm |
|---|---|---|---|---|
| Tính toàn vẹn của File | Mod hoàn toàn không có file script hay models. | Không có xe | Nghiêm trọng | Báo cáo lại cho Admin. |
