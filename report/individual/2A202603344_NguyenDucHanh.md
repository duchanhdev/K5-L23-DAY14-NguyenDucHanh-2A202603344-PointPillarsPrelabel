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
