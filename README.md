# BAI 4: Liem chinh hoc thuat va Kiem chung dau ra

## 1. Dap an lua chon

Phuong an dung nhat la: B.

## 2. Lap luan ly do chon phuong an B

Phuong an B the hien dung trach nhiem hoc thuat cua nguoi hoc vi sinh vien khong sao chep nguyen van ket qua AI ma biet kiem chung, phan bien va cai thien dau ra. AI co the sinh code chay duoc trong mot so test don gian, nhung dieu do khong dong nghia voi viec code dung ve mat ky thuat trong bai toan tai chinh.

Trong Java, `double` va `float` la kieu so thuc dau phay dong nhi phan. Chung khong bieu dien chinh xac nhieu gia tri thap phan nhu 0.1, 0.2 hoac cac ty le lai suat nho. Voi bai toan tinh tien lai tiet kiem luy tien, sai so co the bi tich luy qua nhieu thang. Trong moi truong tai chinh, sai so tien te la rui ro nghiem trong, khong the bo qua chi vi bai tap test voi so nguyen don gian van qua.

Phuong an B dung hon vi sinh vien nhan ra rui ro, tu tra cuu tai lieu Java chinh thuc va chon `BigDecimal`, mot lop phu hop hon cho phep tinh thap phan can do chinh xac va che do lam tron ro rang. Theo tai lieu Java, `BigDecimal` cho phep kiem soat hanh vi lam tron, con `RoundingMode` quy dinh cach xu ly khi phep tinh can loai bo phan le.

Tai lieu tham khao chinh thuc:

- Oracle Java `BigDecimal`: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/math/BigDecimal.html
- Oracle Java `RoundingMode`: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/math/RoundingMode.html

Ngoai ra, phuong an B con yeu cau viet ham `main` de kiem thu voi gia tri bien nhu so tien lon, lai suat nho va so thang dai. Day la hanh vi quan trong cua nguoi hoc khi lam viec voi AI: AI la cong cu ho tro, con nguoi van phai dong vai tro kiem duyet vien cuoi cung truoc khi nop bai.

## 3. Phan tich phuong an A

Phuong an A khong dung vi sao chep nguyen van code AI ma khong kiem chung. Viec he thong test tu dong cua truong chay qua voi du lieu don gian khong co nghia la code dat chuan ky thuat. Test co the chua bao phu truong hop lai suat thap phan, so thang dai, so tien lon hoac yeu cau lam tron tien te.

Hanh vi nay vi pham tinh than liem chinh hoc thuat vi nguoi hoc khong thuc su hieu rui ro cua loi giai, khong kiem tra lai dau ra cua AI va dua len bai nop mot ket qua co the sai trong thuc te. Neu AI khang dinh code dung nhung nguoi hoc khong tu xac minh, trach nhiem van thuoc ve nguoi nop bai.

## 4. Phan tich phuong an C

Phuong an C con sai hon ve mat ky thuat. Doi `double` thanh `float` khong giai quyet van de sai so thap phan ma con lam mat do chinh xac nhieu hon, vi `float` co do chinh xac thap hon `double`. Ly do "tiet kiem bo nho" khong phu hop voi bai toan tai chinh, noi tinh dung dan va kha nang lam tron minh bach quan trong hon vai byte bo nho.

Phuong an C cung the hien thai do hoc tap khong nghiem tuc vi bo qua viec tra cuu va kiem chung. Khi bai toan lien quan den tien, sinh vien can ap dung tieu chuan ky thuat thuc te, ke ca khi day chi la bai tap tren lop.

## 5. Ket luan

Can chon phuong an B vi day la cach lam dung voi vai tro cua nguoi hoc khi su dung AI: biet nghi ngo, biet tra cuu, biet sua prompt, biet chon giai phap ky thuat phu hop va biet tu kiem thu truoc khi nop.
