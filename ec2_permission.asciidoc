dr-xr-xr-x 18 root     root

d : directory => Folder
r: read
w : write
x: excute a process

chia làm 3 phân vùng liên tiếp:
[user] - [group] - [other]

other : tức là public/remote... 

Cách đọc khác :

0 : no permission => ---
1:  excute              => --x
2: write                 => -w-
3: Excute + write  => -wx 
4: read                 => r--
5: reaed + excute => r-x
6: read + write + excute  => rwx

Lệnh set quyền cho file or folder :
chmod [quyền] [tên file hoặc thư mục]
VD: chmod -Rf 777 ketoan

Lệnh gán quyền cho user và group
chown [tên user]: [tên group] [tên file hoặc folder]
VD: chown -Rf buyn:devIt deverlop-data

Thêm user vào group:
usermod a -G groupname username
VD: usermod -a -G nhansu dat

Kiểm tra user đã nằm trong group hay chưa :
id username
VD: id buynlt