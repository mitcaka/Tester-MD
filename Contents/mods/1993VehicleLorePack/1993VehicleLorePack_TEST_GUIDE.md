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
| Mức rủi ro tổng thể | Ổn định (Lỗi thiếu file hoàn toàn) |
| Khuyến nghị | **Không nên thêm** (Bản mod đang bị lỗi mất file hoặc đang trong quá trình phát triển chưa có ruột). |

## 2. Mod này làm gì?
Theo mô tả `mod.info`, mod này nhằm mục đích thêm các phương tiện giao thông sản xuất từ năm 1986 đến 1993 vào game. 
Tuy nhiên, **MOD ĐÃ ĐƯỢC BỔ SUNG SCRIPT**. Bên trong thư mục mod chỉ có các file ảnh bìa (icon.png, preview.png) và thư mục trống, không hề có bất kỳ file code Lua, file Script phương tiện, Model 3D hay Texture nào.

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
Mục đích của mod là Vehicle, thư mục cấu trúc có tạo các folder như `media/models_X/Vehicles`, `media/scripts/vehicles`, `media/textures/Vehicles` nhưng **tất cả đều là thư mục rỗng**. Bình thường nào được khai báo.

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
| Tính toàn vẹn của File | Mod đã được bổ sung file script đầy đủ. | Bình thường | Ổn định | Đã check xong. |

## 17. Phân tích chỉ số xe (Theo yêu cầu)

Đã tìm thấy các file script bạn vừa bổ sung. Dưới đây là danh sách phân loại 392 phương tiện theo Tier (dựa trên sức mạnh động cơ - EngineForce):

- **Tier S**: Sức mạnh >= 7000 (Thường là xe tải, xe cứu hỏa lớn)
- **Tier A**: Sức mạnh 5000 - 6999 (Xe hạng nặng, SUV, xe cơ bắp)
- **Tier B**: Sức mạnh 3000 - 4999 (Xe sedan, xe tải nhẹ)
- **Tier C**: Sức mạnh < 3000 (Các loại xe nhỏ)

### Danh sách xe

| TÃªn xe | PhÃ¢n loáº¡i | Tier (Theo Engine) | Sá»©c máº¡nh Engine | Sá»©c chá»©a (Trunk) |
|---|---|---|---|---|
| 87gmcc7000pickup | Heavy | Tier A | 6100 | 130 |
| 91ramD350 | Heavy | Tier A | 5800 | 130 |
| 91dakota4X4 | Heavy | Tier A | 5800 | 120 |
| 91tahoe | Heavy | Tier A | 5600 | 100 |
| 93capricetaxi1 | Standard | Tier A | 5600 | 75 |
| 93capriceLTZ | Standard | Tier A | 5600 | 65 |
| 91chevysuburban | Heavy | Tier A | 5600 | 110 |
| 92explorer4X4 | Heavy | Tier A | 5600 | 100 |
| 93capricetaxi2 | Standard | Tier A | 5600 | 75 |
| 93capricetaxi3 | Standard | Tier A | 5600 | 75 |
| 91tahoeranger | Heavy | Tier A | 5600 | 100 |
| 92explorerfire | Heavy | Tier A | 5600 | 100 |
| 92explorer | Heavy | Tier A | 5600 | 100 |
| 92F150sheriff | Heavy | Tier A | 5600 | 145 |
| 92explorerpolice | Heavy | Tier A | 5600 | 100 |
| 93capriceclassic | Standard | Tier A | 5600 | 65 |
| 92c1500silverado4x4 | Heavy | Tier A | 5600 | 100 |
| 93gmcsuburban | Heavy | Tier A | 5600 | 110 |
| 91caprice | Standard | Tier A | 5600 | 70 |
| 91ramD150 | Heavy | Tier A | 5500 | 130 |
| 91dakotaLE | Heavy | Tier A | 5500 | 120 |
| 91ramD250 | Heavy | Tier A | 5500 | 130 |
| 91dakota | Heavy | Tier A | 5500 | 120 |
| 939c1policestatecruiser1 | Standard | Tier A | 5400 | 70 |
| 939c1policestatecruiser2 | Standard | Tier A | 5400 | 70 |
| 919c1taxi2 | Standard | Tier A | 5300 | 80 |
| 95caprice9c1 | Standard | Tier A | 5300 | 75 |
| 919c1taxi1 | Standard | Tier A | 5300 | 80 |
| 92beretta | Standard | Tier A | 5300 | 30 |
| 91caprice9c1rangerv2 | Standard | Tier A | 5300 | 75 |
| 91caprice9c1ranger | Standard | Tier A | 5300 | 75 |
| 90tornado | Standard | Tier A | 5300 | 30 |
| 939c1policecruiser2 | Standard | Tier A | 5300 | 70 |
| 88riviera | Standard | Tier A | 5300 | 30 |
| 91caprice9c1statev2 | Standard | Tier A | 5300 | 75 |
| 90laser | Standard | Tier A | 5300 | 30 |
| 92grandprix | Standard | Tier A | 5300 | 30 |
| 939c1policecruiser | Standard | Tier A | 5300 | 70 |
| 88lesabrecoupe | Standard | Tier A | 5300 | 35 |
| 91roadmasterwagonV2 | Standard | Tier A | 5300 | 100 |
| 91capriceclassicwagonv2 | Standard | Tier A | 5300 | 100 |
| 91capricewagontaxiV2 | Standard | Tier A | 5300 | 100 |
| 91capricewagonfireV2 | Standard | Tier A | 5300 | 100 |
| 91capriceltzv2 | Standard | Tier A | 5300 | 75 |
| 89cougar | Standard | Tier A | 5300 | 30 |
| 91caprice9c6taxiv2_0 | Standard | Tier A | 5300 | 90 |
| 91customcruiserV2 | Standard | Tier A | 5300 | 70 |
| 87thunderbirdturbo | Standard | Tier A | 5300 | 30 |
| 91capriceclassicv2 | Standard | Tier A | 5300 | 75 |
| 91caprice9c6taxiv2_2 | Standard | Tier A | 5300 | 90 |
| 91caprice9c6taxiv2_1 | Standard | Tier A | 5300 | 90 |
| 93caprice9c1_1 | Standard | Tier A | 5300 | 75 |
| 93caprice9c2fireV2 | Standard | Tier A | 5300 | 75 |
| 93corvette | Standard | Tier A | 5300 | 30 |
| 93dodgeviper | Standard | Tier A | 5300 | 25 |
| 93caprice9c1statecrusierV2 | Standard | Tier A | 5300 | 75 |
| 93caprice9c1stateV2 | Standard | Tier A | 5300 | 75 |
| 93caprice9c6taxiV2 | Standard | Tier A | 5300 | 75 |
| 93caprice9c6taxi2V2 | Standard | Tier A | 5300 | 75 |
| 93caprice9c6taxi1V2 | Standard | Tier A | 5300 | 75 |
| 93capricev2 | Standard | Tier A | 5300 | 75 |
| 93capriceltzv2 | Standard | Tier A | 5300 | 75 |
| 93capriceclassicv2 | Standard | Tier A | 5300 | 75 |
| 93thunderbird | Standard | Tier A | 5300 | 30 |
| 93markviii | Standard | Tier A | 5300 | 30 |
| 93caprice9c1 | Standard | Tier A | 5300 | 75 |
| 93camaro | Standard | Tier A | 5300 | 30 |
| 93camarostate | Standard | Tier A | 5300 | 30 |
| 93caprice9c1ranger | Standard | Tier A | 5300 | 75 |
| 93dodgeviperstate | Standard | Tier A | 5300 | 25 |
| 93firebird | Standard | Tier A | 5300 | 30 |
| 93dodgeviperAR10 | Standard | Tier A | 5300 | 25 |
| 78monacohazzard | Standard | Tier A | 5200 | 80 |
| 91ramranger | Heavy | Tier A | 5200 | 130 |
| 77coronethazzard | Standard | Tier A | 5200 | 80 |
| 91ramD150fire | Heavy | Tier A | 5100 | 130 |
| 92broncopolice | Heavy | Tier A | 5100 | 100 |
| 92cherokee4X4 | Heavy | Tier A | 5000 | 90 |
| 84continetal | Standard | Tier A | 5000 | 70 |
| 92cherokeefire | Heavy | Tier A | 5000 | 90 |
| 92cherokeeranger | Heavy | Tier A | 5000 | 90 |
| 90caprice9c1state | Standard | Tier A | 5000 | 70 |
| 91c1500silverado | Heavy | Tier A | 5000 | 100 |
| 92cherokee | Heavy | Tier A | 5000 | 90 |
| 92c1500silverado | Heavy | Tier A | 5000 | 100 |
| 93crownvictoriataxi3 | Standard | Tier B | 4800 | 75 |
| 93crownvictoriataxi2 | Standard | Tier B | 4800 | 75 |
| 92F150 | Heavy | Tier B | 4800 | 130 |
| 92F150duallong | Heavy | Tier B | 4800 | 145 |
| 92F150dual | Heavy | Tier B | 4800 | 160 |
| 93crownvictoriaV2 | Standard | Tier B | 4800 | 75 |
| 93crownvictoriaP72taxi1 | Standard | Tier B | 4800 | 75 |
| 93crownvictoriap71statepoliceV2 | Standard | Tier B | 4800 | 70 |
| 93crownvictoriap71statepolice | Standard | Tier B | 4800 | 70 |
| 93crownvictoriataxi1 | Standard | Tier B | 4800 | 75 |
| 93crownvictoriaP72taxi3 | Standard | Tier B | 4800 | 75 |
| 93crownvictoriaP72taxi2 | Standard | Tier B | 4800 | 75 |
| 92F150long | Heavy | Tier B | 4800 | 145 |
| 90capricetaxi2 | Standard | Tier B | 4800 | 70 |
| 63monteray | Standard | Tier B | 4800 | 120 |
| 92grandmarquisV2 | Standard | Tier B | 4800 | 75 |
| 90caprice9c1police | Standard | Tier B | 4800 | 75 |
| 92lumiacoupe | Standard | Tier B | 4800 | 40 |
| 90capricetaxi1 | Standard | Tier B | 4800 | 70 |
| 92grandmarquistaxiV2_0 | Standard | Tier B | 4800 | 75 |
| 92grandmarquispoliceV2_1 | Standard | Tier B | 4800 | 70 |
| 92grandmarquispoliceV2_0 | Standard | Tier B | 4800 | 70 |
| 93p71interceptor2 | Standard | Tier B | 4800 | 65 |
| 93p71interceptor1 | Standard | Tier B | 4800 | 65 |
| 92grandmarquistaxiV2_1 | Standard | Tier B | 4800 | 75 |
| 92crownvictoriaP72taxi3 | Standard | Tier B | 4800 | 75 |
| 92crownvictoriaP72taxi2 | Standard | Tier B | 4800 | 75 |
| 92crownvictoriaP72taxi1 | Standard | Tier B | 4800 | 75 |
| 92crownvictoriataxi1 | Standard | Tier B | 4800 | 75 |
| 92crownvictoriaranger | Standard | Tier B | 4800 | 70 |
| 92bronco | Heavy | Tier B | 4800 | 110 |
| 92crownvictoriap71police | Standard | Tier B | 4800 | 70 |
| 92crownvictoria | Standard | Tier B | 4800 | 60 |
| 92colonyparkV2 | Standard | Tier B | 4800 | 95 |
| 92crownvictoriap71stateV2 | Standard | Tier B | 4800 | 70 |
| 92crownvictoriap71state | Standard | Tier B | 4800 | 70 |
| 92crownvictoriap71policeV2_0 | Standard | Tier B | 4800 | 70 |
| 92crownvictoriataxi2 | Standard | Tier B | 4800 | 75 |
| 93crownvictoriap71police | Standard | Tier B | 4800 | 70 |
| 91ramD150covered | Heavy | Tier B | 4800 | 120 |
| 92cyclone4x4 | Standard | Tier B | 4800 | 125 |
| 93crownvictoriap71ranger | Standard | Tier B | 4800 | 70 |
| 93crownvictoriap71policeV2_1 | Standard | Tier B | 4800 | 70 |
| 93crownvictoriap71policeV2_0 | Standard | Tier B | 4800 | 70 |
| 93capricewagonfire | Standard | Tier B | 4800 | 75 |
| 92crownvictoriaV2 | Standard | Tier B | 4800 | 75 |
| 92crownvictoriataxi3 | Standard | Tier B | 4800 | 75 |
| 93crownvictoria | Standard | Tier B | 4800 | 60 |
| 92cyclone | Standard | Tier B | 4800 | 125 |
| 92crownvictoriawagonV2 | Standard | Tier B | 4800 | 100 |
| 89diplomatpolice | Standard | Tier B | 4800 | 70 |
| 89diplomatstate | Standard | Tier B | 4800 | 70 |
| 78monacotaxi1 | Standard | Tier B | 4800 | 80 |
| 78LTD | Standard | Tier B | 4800 | 80 |
| 89diplomattaxi1 | Standard | Tier B | 4800 | 80 |
| 89furypolice | Standard | Tier B | 4800 | 70 |
| 77coronetaxi2 | Standard | Tier B | 4800 | 80 |
| 89diplomattaxi2 | Standard | Tier B | 4800 | 5 |
| 77lemanns | Standard | Tier B | 4800 | 80 |
| 81stregispolice | Standard | Tier B | 4800 | 80 |
| 81stregis | Standard | Tier B | 4800 | 80 |
| 81stregistaxi2 | Standard | Tier B | 4800 | 80 |
| 81stregistaxi1 | Standard | Tier B | 4800 | 80 |
| 81newportstate | Standard | Tier B | 4800 | 80 |
| 86crownvictorialtdpolice | Standard | Tier B | 4800 | 75 |
| 78monacotaxi2 | Standard | Tier B | 4800 | 80 |
| 81newport | Standard | Tier B | 4800 | 80 |
| 81furysheriff | Standard | Tier B | 4800 | 80 |
| 81lebaronpolice | Standard | Tier B | 4800 | 70 |
| 93grandamcoupe | Standard | Tier B | 4600 | 70 |
| 93D60DFhighflyerhighmod | Heavy | Tier B | 4500 | 500 |
| 87rtsbusshort | Heavy | Tier B | 4500 | 250 |
| 93D60DFhighflyerhigh | Heavy | Tier B | 4500 | 500 |
| 81furytaxi1 | Standard | Tier B | 4500 | 80 |
| 81fury | Standard | Tier B | 4500 | 80 |
| 81furytaxi2 | Standard | Tier B | 4500 | 80 |
| 87rtsbuslong | Heavy | Tier B | 4500 | 500 |
| 83malibu | Standard | Tier B | 4500 | 60 |
| 84electraparkavenew | Standard | Tier B | 4500 | 80 |
| 82regency | Standard | Tier B | 4500 | 80 |
| 93D60LFhighflyerlow | Heavy | Tier B | 4500 | 600 |
| 89crownvictorialtdstate | Standard | Tier B | 4500 | 70 |
| 92gmcserriasheriff | Heavy | Tier B | 4400 | 120 |
| 92gmcserriautility | Heavy | Tier B | 4400 | 130 |
| 92gmcserriafiredept | Heavy | Tier B | 4400 | 100 |
| 92c1500silveradolong | Heavy | Tier B | 4400 | 130 |
| 93yukon | Heavy | Tier B | 4400 | 100 |
| 93yukonpolice | Heavy | Tier B | 4400 | 100 |
| 93blazer | Heavy | Tier B | 4400 | 100 |
| 93chevyjimmy | Heavy | Tier B | 4400 | 100 |
| 93chevyblazer | Heavy | Tier B | 4400 | 90 |
| 92F150utility | Heavy | Tier B | 4400 | 130 |
| 93tahoe | Heavy | Tier B | 4400 | 100 |
| 92typhoon | Standard | Tier B | 4400 | 100 |
| 90F150 | Heavy | Tier B | 4400 | 130 |
| 92F150duallong4x4 | Heavy | Tier B | 4400 | 145 |
| 93suburban | Heavy | Tier B | 4400 | 110 |
| 92gmcjimmy | Heavy | Tier B | 4400 | 120 |
| 92gmcserria | Heavy | Tier B | 4400 | 100 |
| 92F1504x4 | Heavy | Tier B | 4400 | 130 |
| 92gmcserriadualsmall | Heavy | Tier B | 4400 | 100 |
| 92gmcserriamedium | Heavy | Tier B | 4400 | 100 |
| 93tahoesheriff | Heavy | Tier B | 4400 | 100 |
| 92explorerranger | Heavy | Tier B | 4400 | 100 |
| 92gmcserriacovered | Heavy | Tier B | 4400 | 100 |
| 92gmcserriadual | Heavy | Tier B | 4400 | 100 |
| 84ramvanutility | Heavy | Tier B | 4000 | 220 |
| 84regency | Standard | Tier B | 4000 | 75 |
| 85lesabre | Standard | Tier B | 4000 | 70 |
| 84electra | Standard | Tier B | 4000 | 65 |
| 85impala | Standard | Tier B | 4000 | 65 |
| 85impalawagon | Standard | Tier B | 4000 | 70 |
| 84ramvan | Heavy | Tier B | 4000 | 220 |
| 84grandmarquis | Standard | Tier B | 4000 | 68 |
| 92imperial | Standard | Tier B | 4000 | 70 |
| 92lesabre | Standard | Tier B | 4000 | 60 |
| 92vision | Standard | Tier B | 4000 | 60 |
| 93aerostarlong | Heavy | Tier B | 4000 | 140 |
| 939c2fire | Standard | Tier B | 4000 | 75 |
| 85impalacruiser | Standard | Tier B | 4000 | 70 |
| 85impalataxi2 | Standard | Tier B | 4000 | 75 |
| 85impalataxi1 | Standard | Tier B | 4000 | 75 |
| 939c1fire | Standard | Tier B | 4000 | 75 |
| 85impalastate | Standard | Tier B | 4000 | 70 |
| 92intrepidtaxi | Standard | Tier B | 4000 | 65 |
| 92premiersts | Standard | Tier B | 4000 | 60 |
| 92towncar | Standard | Tier B | 4000 | 70 |
| 84towncar | Standard | Tier B | 4000 | 68 |
| 85fifthavenue | Standard | Tier B | 4000 | 68 |
| 92intrepid | Standard | Tier B | 4000 | 65 |
| 92intrepidpolice | Standard | Tier B | 4000 | 65 |
| 92intrepidstatepolice | Standard | Tier B | 4000 | 65 |
| 92towncartaxi | Standard | Tier B | 4000 | 70 |
| 93aurora | Standard | Tier B | 4000 | 70 |
| 84caravelle | Standard | Tier B | 4000 | 60 |
| 93lumiasedan | Standard | Tier B | 4000 | 70 |
| 93lhstaxi | Standard | Tier B | 4000 | 70 |
| 77delta88 | Standard | Tier B | 4000 | 70 |
| 93sevillests | Standard | Tier B | 4000 | 80 |
| 77capricetaxi2 | Standard | Tier B | 4000 | 70 |
| 93lhs | Standard | Tier B | 4000 | 70 |
| 93g10vanScarlet | Heavy | Tier B | 4000 | 220 |
| 93g10vanmassgenfacvo | Heavy | Tier B | 4000 | 220 |
| 93g10vanshort | Heavy | Tier B | 4000 | 180 |
| 93grandamsedan | Standard | Tier B | 4000 | 70 |
| 93g10vanshortlectromax | Heavy | Tier B | 4000 | 180 |
| 93vanduraScarlet | Heavy | Tier B | 4000 | 220 |
| 93vanduramassgenfacvo | Heavy | Tier B | 4000 | 220 |
| 93vandurashort | Heavy | Tier B | 4000 | 190 |
| 93vanduraspiffo | Heavy | Tier B | 4000 | 220 |
| 93vandurashortspiffo | Heavy | Tier B | 4000 | 190 |
| 93vanduraKnoxDisti | Heavy | Tier B | 4000 | 220 |
| 93taurus | Standard | Tier B | 4000 | 70 |
| 93tauriswagon | Standard | Tier B | 4000 | 60 |
| 77capricetaxi1 | Standard | Tier B | 4000 | 70 |
| 93vandurafossoil | Heavy | Tier B | 4000 | 220 |
| 93vandura | Heavy | Tier B | 4000 | 220 |
| 93g10vanlectromax | Heavy | Tier B | 4000 | 220 |
| 81lebaron | Standard | Tier B | 4000 | 5 |
| 77caprice | Standard | Tier B | 4000 | 70 |
| 81catalina | Standard | Tier B | 4000 | 70 |
| 80crownvictoria | Standard | Tier B | 4000 | 68 |
| 80crownvictorialtdpolice | Standard | Tier B | 4000 | 60 |
| 81lebarontaxi1 | Standard | Tier B | 4000 | 5 |
| 82marathontaxi1 | Standard | Tier B | 4000 | 95 |
| 82marathontaxi2 | Standard | Tier B | 4000 | 70 |
| 93capricewagon | Standard | Tier B | 4000 | 70 |
| 93continental | Standard | Tier B | 4000 | 70 |
| 81lebarontaxi2 | Standard | Tier B | 4000 | 5 |
| 77lesabre | Standard | Tier B | 4000 | 70 |
| 93eldarado | Standard | Tier B | 4000 | 80 |
| 93g10van | Heavy | Tier B | 4000 | 220 |
| 93g10vanKnoxDisti | Heavy | Tier B | 4000 | 220 |
| 93g10vanfossoil | Heavy | Tier B | 4000 | 220 |
| 78diplomat | Standard | Tier B | 4000 | 65 |
| 78LTDlandau | Standard | Tier B | 4000 | 85 |
| 78mailibu | Standard | Tier B | 4000 | 70 |
| 93crownvictoriawagon | Standard | Tier B | 4000 | 90 |
| 78diplomattaxi1 | Standard | Tier B | 4000 | 70 |
| 78diplomattaxi2 | Standard | Tier B | 4000 | 70 |
| 89fleetwood | Standard | Tier B | 4000 | 85 |
| 89fury | Standard | Tier B | 4000 | 65 |
| 89diplomatwagon | Standard | Tier B | 4000 | 95 |
| 91buickroadmaster | Standard | Tier B | 4000 | 70 |
| 90spirit | Standard | Tier B | 4000 | 60 |
| 90ninetyeight | Standard | Tier B | 4000 | 70 |
| 90lesabrewagon | Standard | Tier B | 4000 | 70 |
| 90skylark | Standard | Tier B | 4000 | 70 |
| 90regal | Standard | Tier B | 4000 | 70 |
| 89diplomat | Standard | Tier B | 4000 | 5 |
| 92colony | Standard | Tier B | 4000 | 60 |
| 87GMCarmoredcar | Heavy | Tier B | 4000 | 500 |
| 92concord | Standard | Tier B | 4000 | 65 |
| 87crownvictoriacoupe | Standard | Tier B | 4000 | 68 |
| 88electawagon | Standard | Tier B | 4000 | 95 |
| 91dynasty | Standard | Tier B | 4000 | 70 |
| 89touringdeville | Standard | Tier B | 4000 | 85 |
| 88electawagon2 | Standard | Tier B | 4000 | 95 |
| 91grandamsedan | Standard | Tier B | 4000 | 65 |
| 89furytaxi1 | Standard | Tier B | 4000 | 65 |
| 89furytaxi2 | Standard | Tier B | 4000 | 65 |
| 90century | Standard | Tier B | 4000 | 60 |
| 90capricewagon | Standard | Tier B | 4000 | 70 |
| 89grandmarquis | Standard | Tier B | 4000 | 68 |
| 90bonnvilleSSE | Standard | Tier B | 4000 | 70 |
| 89towncar | Standard | Tier B | 4000 | 70 |
| 89sedandeville | Standard | Tier B | 4000 | 90 |
| 90caprice | Standard | Tier B | 4000 | 70 |
| 90crownvictoria | Standard | Tier B | 4000 | 68 |
| 90devillecoupe | Standard | Tier B | 4000 | 90 |
| 90cutlassupremesedan | Standard | Tier B | 4000 | 70 |
| 90grandamsedan | Standard | Tier B | 4000 | 70 |
| 90electra | Standard | Tier B | 4000 | 70 |
| 90customcrusierwagon | Standard | Tier B | 4000 | 70 |
| 90crownvictoriataxi1 | Standard | Tier B | 4000 | 75 |
| 90crownvictorialtdpolice | Standard | Tier B | 4000 | 75 |
| 90crownvictoriawagon | Standard | Tier B | 4000 | 68 |
| 90crownvictoriataxi2 | Standard | Tier B | 4000 | 75 |
| 86parisiennetaxi2 | Standard | Tier B | 4000 | 70 |
| 85ltdlxtaxi1 | Standard | Tier B | 4000 | 60 |
| 86capricewagon | Standard | Tier B | 4000 | 70 |
| 86bonnvilleSSE | Standard | Tier B | 4000 | 70 |
| 85ltdlxtaxi2 | Standard | Tier B | 4000 | 60 |
| 86delta88police | Standard | Tier B | 4000 | 70 |
| 86delta88taxi1 | Standard | Tier B | 4000 | 75 |
| 86delta88taxi2 | Standard | Tier B | 4000 | 75 |
| 85ltdlxpolice | Standard | Tier B | 4000 | 60 |
| 92grandmarquis | Standard | Tier B | 4000 | 60 |
| 86delta88 | Standard | Tier B | 4000 | 70 |
| 86crownvictorialtdtaxi1 | Standard | Tier B | 4000 | 68 |
| 86capricetaxi2 | Standard | Tier B | 4000 | 70 |
| 86crownvictoria | Standard | Tier B | 4000 | 68 |
| 92crownvictoriawagon | Standard | Tier B | 4000 | 60 |
| 86capricetaxi1 | Standard | Tier B | 4000 | 70 |
| 86caprice | Standard | Tier B | 4000 | 65 |
| 86crownvictorialtdtaxi2 | Standard | Tier B | 4000 | 68 |
| 86capricecoupe | Standard | Tier B | 4000 | 60 |
| 86caprice9c1police | Standard | Tier B | 4000 | 75 |
| 86diplomatcoupe | Standard | Tier B | 4000 | 4 |
| 86parisiennepolice | Standard | Tier B | 4000 | 70 |
| 85lesabrepolice | Standard | Tier B | 4000 | 70 |
| 86lebaronsedan | Standard | Tier B | 4000 | 5 |
| 86parisienne | Standard | Tier B | 4000 | 70 |
| 85lesabretaxi1 | Standard | Tier B | 4000 | 70 |
| 86parisienneelegance | Standard | Tier B | 4000 | 70 |
| 85lesabretaxi2 | Standard | Tier B | 4000 | 70 |
| 92grandmarquislouisville | Standard | Tier B | 4000 | 70 |
| 92grandmarquistaxi2 | Standard | Tier B | 4000 | 75 |
| 92grandmarquissheriff | Standard | Tier B | 4000 | 70 |
| 86parisiennetaxi1 | Standard | Tier B | 4000 | 70 |
| 85ltdlx | Standard | Tier B | 4000 | 60 |
| 92grandmarquistaxi1 | Standard | Tier B | 4000 | 70 |
| 93aerostar | Heavy | Tier B | 3800 | 110 |
| 93fleetwood | Standard | Tier B | 3800 | 70 |
| 90pontiac6000 | Standard | Tier B | 3800 | 60 |
| 92deville | Standard | Tier B | 3800 | 70 |
| 93voyagerdodge | Heavy | Tier B | 3800 | 100 |
| 91customcruiser | Standard | Tier B | 3800 | 70 |
| 93voyager | Heavy | Tier B | 3800 | 100 |
| 92roadmaster | Standard | Tier B | 3800 | 70 |
| 90cutlasssupreme | Standard | Tier B | 3800 | 40 |
| 92sixtysixspeical | Standard | Tier B | 3800 | 70 |
| 91grandprix | Standard | Tier B | 3600 | 70 |
| 88lebaron | Standard | Tier B | 3600 | 25 |
| 89trofeo | Standard | Tier B | 3600 | 25 |
| 90newyorker | Standard | Tier B | 3200 | 75 |
| 90cutlassciera | Standard | Tier B | 3200 | 80 |
| 90cutlasscalais | Standard | Tier B | 3000 | 70 |
| 89FLC112logcarrier | Heavy | Tier S | 7200 | 900 |
| 89flc112flatbed | Heavy | Tier S | 7200 | 800 |
| 93lefranceengine | Heavy | Tier S | 7000 | 300 |
| 88W900boxfossoil | Heavy | Tier S | 7000 | 1000 |
| 93lefranceengine2 | Heavy | Tier S | 7000 | 300 |
| 93lefranceladder | Heavy | Tier S | 7000 | 300 |
| 88navistarboxspiffo | Heavy | Tier S | 7000 | 700 |
| 88navistarlogcarrier1 | Heavy | Tier S | 7000 | 900 |
| 88navistarboxlectromax | Heavy | Tier S | 7000 | 700 |
| 88navistarboxmail | Heavy | Tier S | 7000 | 700 |
| 88W900boxmassgenfacvo | Heavy | Tier S | 7000 | 1000 |
| 88W900boxscarletdist | Heavy | Tier S | 7000 | 1000 |
| 88navistarlogcarrier2 | Heavy | Tier S | 7000 | 900 |
| 88W900box | Heavy | Tier S | 7000 | 1000 |
| 87mackd680flatbed | Heavy | Tier S | 7000 | 675 |
| 87mackd680logcarrier | Heavy | Tier S | 7000 | 600 |
| 87gmcc7000ambulance | Heavy | Tier S | 7000 | 150 |
| 87mackd680box | Heavy | Tier S | 7000 | 500 |
| 88navistarbox | Heavy | Tier S | 7000 | 700 |
| 88navistarboxknoxdistillery | Heavy | Tier S | 7000 | 700 |
| 87mackd680logcarrier2 | Heavy | Tier S | 7000 | 600 |
| 87mackd680swat | Heavy | Tier S | 7000 | 300 |
| 88W900firedept | Heavy | Tier S | 7000 | 300 |
| 93fl70logcarrier1 | Heavy | Tier S | 7000 | 600 |
| 93fl70logcarrier2 | Heavy | Tier S | 7000 | 600 |
| 93fl70fireengine | Heavy | Tier S | 7000 | 300 |
| 93fl70flatbed | Heavy | Tier S | 7000 | 675 |
| 93g10ambulancebox | Heavy | Tier S | 7000 | 120 |
| 93arrow | Heavy | Tier S | 7000 | 300 |
| 93fl70swat | Heavy | Tier S | 7000 | 300 |
| 93g10ambulance | Heavy | Tier S | 7000 | 300 |
| 88W900swat | Heavy | Tier S | 7000 | 300 |
| 89flc112boxtruck | Heavy | Tier S | 7000 | 600 |
| 88W900logcarrier1 | Heavy | Tier S | 7000 | 1200 |
| 88W900logcarrier2 | Heavy | Tier S | 7000 | 1200 |
| 93fl70box | Heavy | Tier S | 7000 | 500 |
| 93fl70dump | Heavy | Tier S | 7000 | 675 |
| 93fl70ambulance | Heavy | Tier S | 7000 | 150 |
| 93fl70ambulancefire | Heavy | Tier S | 7000 | 180 |

