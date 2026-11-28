# Bao cao Day 14 - NguyenDucHanh - 2A202603344

> Ban sao file mau thanh `report/individual/<MSSV>_<HoTen>.md` (khong dau).

- Ma hoc vien dung voi `--student`: `2A202603344`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`
- Task CVAT: `D14-2A202603344-A` (task #39), `D14-2A202603344-B`
- Data-VF: `C:\Hanh\Lab\K5-L2-DAY13-NguyenDucHanh-2A202603344-PointCloudCuboid\data\Data-VF`

## 1. Du doan truoc sweep (buoc 5b)

Ghi **truoc** khi chay `scripts/pp_sweep.py`, roi commit va push ngay (lich su commit la bang chung thoi diem viet). Khong sua phan nay sau khi co ket qua.

- Tham so toi nghi giam cong sua nhieu nhat: **tang `score_thr` tu 0.1 (gia tri goc) len khoang 0.35-0.45**, kem them **tang `min_points` tu 0 len khoang 20-30**.

- Vi sao (nhin anh BEV tap A: box thua nhieu hay box sot nhieu?): **box THUA nhieu, khong phai box sot.**

  Ly do cu the khi doi chieu 3 anh BEV trong `d14_2A202603344/png_A/` voi nhan tham chieu cua toi tren CVAT (task `D14-2A202603344-A`):

  | frame | so box model | so box toi ghan | thua | sot |
  |---|---:|---:|---:|---:|
  | s02f35 | 32 | 10 | 22 | 0 |
  | s04f08 | 24 | 21 | 7 | 2 |
  | s05f22 | 36 | 27 | 11 | 1 |
  | **Tong** | **92** | **58** | **40** | **3** |

  Tinh chi phi theo cong thuc cua lab (`0.3·xoa + 1.0·them + 0.5·sua`) voi cau hinh goc: **chi phi 17.0** (xoa 40, them 3, sua 4). Do 40 lan xoa chi mat 12 diem cong sua, trong khi chi 3 lan them mat 3 diem - **phan lon cong sua la xoa nhung hop thua**, nen dieu chinh dang "chat bo phu thua" chu khong phai "bo sot vat that".

  **Hai dau hieu de chon tham so:**

  1. *Diem tin cay cua model phan biet duoc hop thua voi hop dung.* Sau khi ghep theo BEV IoU >= 0,3, 52/55 hop cua toi khop mot hop du doan. Trung vip `score` cua nhom **khop** la **0,823** (nho nhat 0,20), con trung vip cua nhom **thua** chi la **0,415** (nho nhat 0,163). Neu tang nguong `score_thr` len ~0,4 thi phan lon nhom thua bi loai ma phan lon nhom khop van con.
  2. *Hop thua thuong it diem.* Trung vip `npts` cua nhom thua la **54 diem**, cua nhom khop la **169 diem**. Nhung `min_points` khong nen dat cao (gia tri 80 tro len se loai ca 19 hop dung), nen chi tang nhe khoang 20-30 de loai cum diem rai rac.

  **Gioi han cua du doan:** chi 3 frame tune nen "diem tin cay" co the la cua rieng tung frame (xe gan, duong khuc); mot nguong `score_thr` dat chung co the lam mat o tap B. Do do toi du kien dung nguong vua phai, va se kiem bang leave-one-out cua `pp_sweep.py`.

  > **Ket qua sweep (ghi sau, de doi chieu):** nguong toi doan **0,35-0,45 hoa ra qua cao**. Thuc te chi phi tot nhat la `score_thr=0.2` (15,5), con 0,3 / 0,4 / 0,5 deu tang chi phi (19,5 / 21,8 / 24,0). Ly do: mot so hop that o xa tren VF co **score thap** (diem it), nen tang nguong lam **them** nhieu hop bi sot (3 → 7 → 14 → 20) chu khong phai xoa them duoc hop thua. **Du doan ve huu huong dung** (model thua nhieu, phai chat bo phu thua), **nhung sai ve do lon**: nguong phai tang it (0,1 → 0,2) chu khong phai manh nhu 0,35-0,45. Phan `min_points` thi dung nhu du doan: 0 → 5 khong doi gi, 10 tro len lai ton.

## 2. Tap A: sua tay va tune

| Cau hinh | Xoa | Them | Sua | Chi phi |
|---|---:|---:|---:|---:|
| Goc (`score_thr=0.1`, `min_points=0`) | 40 | 3 | 4 | **17.0** |
| `best_config.json` (`score_thr=0.2`, `min_points=0`) | 35 | 3 | 4 | **15.5** |

Chi phi goc lay tu `python scripts/pp_prelabel.py --data "$DataVF" --frames d14_2A202603344/frames_A.txt --gt d14_2A202603344/ref_A.json` (khong dung `--config`).

- **Tham so da doi trong `best_config.json`:** chi **mot** tham so - `score_thr: 0.1 -> 0.2`. Moi tham so khong doi (`min_points=0`, `range_m=50`, `merge_nms_thr=0.1`, `size_pad_m=0.1`, `passes=4`, `voxel_size=0.16`...).

- **Ket qua leave-one-out** (chon tren cac frame con lai, cham tren frame bo ra) - lan sweep rong nhat (`sweep_wide.csv`, 150 cau hinh):

  ```
  s02f35: cau hinh chon {'score_thr': '0.2', 'min_points': '0', 'range_m': '50'} → 5.1 (tot nhat co the 3.6)
  s04f08: cau hinh chon {'score_thr': '0.2', 'min_points': '0', 'range_m': '50'} → 4.1 (tot nhat co the 2.9)
  s05f22: cau hinh chon {'score_thr': '0.5', 'min_points': '20', 'range_m': '50'} → 15.6 (tot nhat co the 6.3)
  ```

  Trong grid chuan cua README (15 cau hinh `score_thr=0.1..0.5` × `min_points=0,5,10`):

  ```
  s02f35: cau hinh chon {'score_thr': '0.2', 'min_points': '0'} → 5.1 (tot nhat co the 4.2)
  s04f08: cau hinh chon {'score_thr': '0.2', 'min_points': '0'} → 4.1 (tot nhat co the 3.2)
  s05f22: cau hinh chon {'score_thr': '0.5', 'min_points': '0'} → 15.9 (tot nhat co the 6.3)
  ```

- **Cau hinh co on dinh tren tung frame khong?** **Khong on dinh.** Hai frame `s02f35` va `s04f08` deu chon ra `score_thr=0.2` va cho ket qua gan tot nhat (5,1 vs 4,2 va 4,1 vs 3,2), nhung frame `s05f22` lai chon ra `score_thr=0.5` va ket qua **15,9 tren frame do - gap 2,5 lan so voi 6,3 cua `score_thr=0.2`**. Ly do cua `s05f22`: day la frame co **nhieu nguoi di xe/xe dap** (11 Cyclist + 1 Pedestrian), ma nhom này tren VF hay co score thap hon Car nhieu (trung vip nhom thua la 0,415 so voi 0,823 cua nhom khop), nen khi len nguong cao, model bo mat cac nhom nho - dong thoi so hop phai them lai len.

  **Vi sao toi van chon `score_thr=0.2`:** (1) no la **cau hinh tot nhat tren ca 3 frame** (15,5), va la cau hinh duy nhat duoc chon oi **ca 3 lan leave-one-out** trong grid chuan; (2) neu lay theo tung frame thi moi frame mot cau hinh rieng, nhung frame nao khong duoc diem, va chi phi tren tap B se khong do duoc; (3) `score_thr=0.5` chi tot tren `s05f22` nhung **rat te** tren frame khac (s02f35: 4,2 vs 5,1 - tot hon; s04f08: 3,9 vs 4,1 - tot hon; nhung tong cong lai 24,0 so voi 15,5). Mot cau hinh dua tren 3 frame la mau, nen **uu tien su on dinh va co the kiem chung** hon la chom mot frame don le.

  **Co so de tin dung cau hinh hon:** theo BEV IoU >= 0,3, `score_thr=0.2` giu duoc **52/55** hop khop (chi mat 0 hop), xoa **35** hop thua va chi bo **3** hop bi sot. Nguong 0.4 chi giu 41/55 hop, xoa duoc 21 hop thua nhung phai them 14 hop - theo cong thuc `0.3·xoa + 1.0·them + 0.5·sua` thi 4 hop them (4,0 diem) ton hon 14 hop xoa (4,2 diem)... thuc te do phai lan, nho phai `them` ton hon `xoa`. Day la ly do bang so lam mau "chat phu thua" cua toi sai do lon.

## 3. Truoc/sau (buoc 8)

![so sanh](../../d14_2A202603344/compare/s02f35.jpg)

- `scripts/pp_compare.py` bao **giam 9%** cong sua tren tap A (17,0 → 15,5). Do giam nho vi chi mot nguong `score_thr` thay doi va phan lon hop thua **khong phai hop score thap** ma la hop score trung binh.

  | frame | chi phi goc | chi phi `score_thr=0.2` | xoa | them | sua |
  |---|---:|---:|---:|---:|---:|
  | s02f35 | 6,6 | 5,1 | 22 → 17 | 0 → 0 | 0 → 0 |
  | s04f08 | 4,1 | 4,1 | 7 → 7 | 2 → 2 | 0 → 0 |
  | s05f22 | 6,3 | 6,3 | 11 → 11 | 1 → 1 | 4 → 4 |
  | **Tong** | **17,0** | **15,5** | **40 → 35** | **3 → 3** | **4 → 4** |

  Toan bo cai tien den tu **mot frame** `s02f35`: 5 hop thua bi loai. Hai frame con lai giong het voi cau hinh goc - vi duot nguong tu 0.1 len 0.2 chi loai duoc 5 hop, va nguong do **khong loai them hop thua nao** o `s04f08` hay `s05f22`.

- **Du doan o muc 1 dung hay sai?** **Dung ve huu huong, sai ve do lon.** Du doan "model thua nhieu, phai chat phu thua" **dung**: 40 hop thua vs chi 3 hop sot. Nhung du doan "tang `score_thr` len 0,35-0.45" **sai**: chi phi tang tu 15,5 (o 0,2) len 21,8 (o 0,4) va 24,0 (o 0,5). Ly do bang so: khi len nguong, so hop **them** (bi model bo sot) tang manh (3 → 7 → 14 → 20) trong khi so hop **xoa** chi giam nhe (35 → 21 → 10), va trong cong thuc `0.3·xoa + 1.0·them + 0.5·sua` mot hop them (1,0) dat hon mot hop xoa (0,3) **3,3 lan**, nen chat phu thua bang nguong cao lai **khong toi uu**.

## 4. Tap B

So do tu `python scripts/pp_prelabel.py --data "$DataVF" --frames d14_2A202603344/frames_B.txt --config d14_2A202603344/best_config.json --gt d14_2A202603344/ref_B.json` (chay sau khi da sua xong 12 frame va bam Save tren CVAT):

| Xoa | Them | Sua | Chi phi |
|---:|---:|---:|---:|
| 136 | 1 | 2 | **42.8** |

Tong hop tham chieu: **197 cuboid** tren 12 frame (10, 12, 17, 19, 17, 20, 21, 17, 14, 22, 14, 14). Model du doan ra **332 hop**, ghep duoc **196 hop**, xoa **136**, them **1**, sua **2**.

**Chi tiet tung frame:**

| frame | so hop GT | so hop du doan | xoa | them | sua | chi phi |
|---|---:|---:|---:|---:|---:|---:|
| s01f17 | 10 | 27 | 18 | 1 | 1 | 6,9 |
| s01f34 | 12 | 40 | 28 | 0 | 1 | 8,9 |
| s01f57 | 17 | 33 | 16 | 0 | 0 | 4,8 |
| s03f00 | 19 | 20 | 1 | 0 | 0 | 0,3 |
| s03f41 | 17 | 37 | 20 | 0 | 0 | 6,0 |
| s03f58 | 20 | 36 | 16 | 0 | 0 | 4,8 |
| s04f14 | 21 | 23 | 2 | 0 | 0 | 0,6 |
| s04f29 | 17 | 20 | 3 | 0 | 0 | 0,9 |
| s04f48 | 14 | 16 | 2 | 0 | 0 | 0,6 |
| s05f04 | 22 | 27 | 5 | 0 | 0 | 1,5 |
| s05f30 | 14 | 28 | 14 | 0 | 0 | 4,2 |
| s05f46 | 14 | 25 | 11 | 0 | 0 | 3,3 |
| **Tong** | **197** | **332** | **136** | **1** | **2** | **42,8** |

**So voi cau hinh goc** (cung chay tren tap B): **45,5 → 42,8, giam 6%**. Cai tien den tu 4 frame: `s01f17` (7,5 → 6,9), `s04f14` (0,9 → 0,6), `s04f48` (0,9 → 0,6), `s05f46` (4,8 → 3,3). 8 frame con lai giong het.

- **Loai box ton cong sua nhat o tap B: hop thua, va nhom doc bi thua nhat la `Cyclist` va `Pedestrian`.**

  | lop | hop du doan | hop khop | **hop thua** | hop bi sot |
  |---|---:|---:|---:|---:|
  | Car | 239 | 171 | **68** | 0 |
  | Cyclist | 83 | 24 | **59** | 0 |
  | Pedestrian | 10 | 1 | **9** | 0 |
  | Bus | 0 | 0 | 0 | **1** |
  | **Tong** | **332** | **196** | **136** | **1** |

  *So voi nhan tham chieu cua toi*, trong 136 hop thua co **68 Car**, **59 Cyclist**, **9 Pedestrian**. Nhom `Cyclist`/`Pedestrian` chiem **68/136 = 50%** so hop thua, chi duoc 24 + 1 = 25 hop khop - ty le thua **2,7 lan**. Day la mau kinh dien cua model KITTI tren VF: no duoc huấn luyện tren LiDAR 64 tia o KITTI (khong phai VF), co 3 lop, va **nhan nhom nho (nguoi, xe dap) nhieu hon** - model "thay" nhom diem nhieu ở duong cong la nguoi di bo/xe dap o xa. Trong **5 frame** co it nhom nho (s03f00, s04f14, s04f29, s04f48, s05f04) chi phi thap (0,3 - 1,5, duoi 5 hop thua moi frame); trong **7 frame** co nhom nho (s01f17, s01f34, s01f57, s03f41, s03f58, s05f30, s05f46) chi phi cao (3,3 - 8,9).

  *Mot hop thuoc lop Bus bi bo sot*: `s01f17`, xe bu 12,37 x 2,74 x 3,32 m o (7,0; -29,1) - cach 29,9 m. Model khong co lop Bus/Truck (chi 3 lop KITTI), va nhan VAT cua model cho hinh dang xe con (nho hon 5,6 m nen khong doi sang Truck/Bus theo luat kich thuoc) -> **xe bu la vat thuoc lop ma model khong the hieu, phai ve tay**. Day la chi tiet dinh nghia cua huu hanh "model biet Car/Cyclist/Pedestrian, khong biet Truck/Bus" trong README.

  *Hai hop can sua* (chi phi sua 0,5 moi hop) deu la **sai kich thuoc nho**, khong phai sai vi tri hay sai huong:
  - `s01f17`: Car, lech tam 0,11 m, chieu dai lech **0,22 m** (ngan hon), cao lech 0,15 m.
  - `s01f34`: Car, lech tam 0,16 m, **rong lech 0,32 m**, cao lech 0,25 m.

## 5. Gioi han

  Hai hop sua deu nho - **pre-label da dua duoc vi tri va huong ve ngan** (do la thuong cua PointPillars), chi can cham lai kich thuoc theo guong xe. So voi tap A (4 hop sua / 3 frame), tap B chi co **2 hop sua / 12 frame**, tuc **moi frame sua 0,17 hop** so voi **1,33 hop** o tap A - pre-label tiet kiem duoc nhieu hon o tap B.

  *Tuy nhien*: chi phi tang tu **15,5 (tap A, 3 frame)** len **42,8 (tap B, 12 frame)** khong phai vi pre-label kem hon, ma vi tap B nhieu frame hon va **nhieu hop thua hon** (136 hop thua tren 12 frame = 11,3 hop/frame so voi 11,7 hop/frame o tap A - giong nhau), trong khi so hop **bi sot** giam tu 3 xuong 1. Doi lau, **nhieu frame hon thi cong sua cong don vi phai xoa nhieu hop hon**, du pre-label van giong nhat.

- **Anh so sanh tren tap B** (trái: cau hinh goc, phai: `best_config.json`; xanh la = dung, vang = can sua, do = thua (xoa), xanh duong = bi sot (them)):

  ![so sanh tap B](../../d14_2A202603344/compare_B/s01f34.jpg)

  Frame `s01f34` la vi du ro nhat: 40 hop du doan chi ghep duoc **12 hop** cua toi - **28 hop do (thua)**. Nguyên nhan la frame nay co **17 Cyclist** trong du doan trong khi nhan tham chieu chi co **5 hop Cyclist**, va phan lon nhom nho la "hoang" (gia trong cua BEV khong co cum diem nao).

  **Mot nhan xac nhan ve "hop thua" khong phai hop trung hop:** kiem BEV IoU giua 136 hop thua va tat ca hop trong nhan tham chieu, **khong hop thua nao co IoU >= 0,05 voi hop nao cua toi** (136/136 deu khong co bat ky overlap nao). Vay "thua" o day **khong phai do model tach mot thanh xe ra thanh hai**, ma la **do model tim o nhung vat ma toi quyet dinh khong gan** (duong cong, cum diem rai rac, hay do toi ap dung nguong "it diem thi bo qua" cua guideline muc 2.6).

  **Dau hieu de phan biet "hop thua" voi "hop dung bi lo" (theo so lieu):**

  | dau hieu | hop khop (196) | hop thua (136) |
  |---|---:|---:|
  | `z_bottom` (do day) trung vip | **-1,62 m** (sat duong) | **-1,29 m** (noi 0,33 m) |
  | do xa trung vip | 21,8 m | **28,7 m** |
  | so diem `npts` trung vip | 125 | 56 |
  | hop o 35-50 m | - | **38/136** |

  Hop thua **noi cao hon mat duong** va **xa hon**. Rieng nhom `Cyclist` thua co `z_bottom` trung vip **-1,10 m** - cao hon mat duong ~0,6 m, trong khi hop Cyclist dung co `z_bottom` sat duong. Do do phan lon "hop thua" la **model nhung cuc diem o cao (ven duong, hay cot, hay người đứng) nhung lai dat nhip hon thuc te** - nhung doi voi nguoi di bo/xe dap o xa thi muc do chinh xac cua `z_bottom` khong quan trong bang viec co nen gan hay khong.

  **Hai hop can sua** (chi phi sua 0,5 moi hop) deu la **sai kich thuoc nho**, khong phai sai vi tri hay sai huong:

- Chi **3 frame tune** (s02f35, s04f08, s05f22) - va ket qua **khong on dinh giua cac frame**: frame `s05f22` (nhieu nguoi di xe/xe dap) cho ra cau hinh tot nhat rieng (`score_thr=0.5`) hoan toan khac hai frame con lai, va chi phi tren frame do cao gap 2,5 lan. Mot nguong dat chung cho 12 frame cua tap B la phu dong du nhat co the lam mat mot so viat nho o xa. **Bang chung them tu tap B**: `score_thr=0.2` chi giam 6% cong sua (45,5 → 42,8) - cai tien chi den tu 4/12 frame. Neu dung nguong 0,5 thi tren tap B se mat them ~20 hop (theo du doan o tap A: so hop them tang 3 → 20), tuc chi phi tang manh, dung nhu tap A.
- Model **KITTI 64 tia, chi nhin phia truoc, 3 lop** (Car/Cyclist/Pedestrian): khong co Truck/Bus (chi doan theo kich thuoc), va tren VF **bo sot nhieu Pedestrian/Cyclist**. Tren tap B: **59/83 hop Cyclist** va **9/10 hop Pedestrian** cua model la hop thua (ty le thua 2,7 lan so voi Car), va **1 xe bu (Bus) bi bo sot** - nhom ma model hoan toan khong co khai niem.
- **Chi phi la cong thuc, chua phai thoi gian sua thật**: `0.3·xoa + 1.0·them + 0.5·sua` uu tien mot hop "them" hon mot hop "xoa" 3,3 lan, nhung tren CVAT xoa mot hop cham hon ve hinh, them mot hop cham hon vi phai do lai. Do do chi phi uu tien **chat** hon thuc te. O tap B, 136 hop thua "xoa" chi mat 40,8 diem cong sua, trong khi tren CVAT **thuc te** toi phai bam va xoa 136 cuboid - con 1 hop bi sot (xe bu) thi ton hon nhieu.
- Chi phi chi tinh cho hop co tam cach LiDAR **toi da 50 m** tren mat phang ngang, va ghep theo BEV IoU >= 0,3 - mot hop model lech > 0,3 m se bi tinh la "them" + "xoa" thay vi "sua". Trong 2 hop bi sua o tap B, **ca hai chi sai kich thuoc** (lech dai 0,22 m / rong 0,32 m) chu khong sai vi tri - neu dung nguong vi tri 0,3 m thi chi phi "sua" se bang 0 va pre-label se duoc xem la "hoan hao" cho 196/197 hop. Do do **chi phi danh gia "sua" rat bi quan trong** va con phu thuoc vao nguong ma lab chon.
