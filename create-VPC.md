AWS VPC

1. Tạo VPC
2. Tạo subnets (private)
3. Tạo internet gateway and add a subnet to internet
4. Tạo route table for vpc (add gateway)
5. Mở public for subnets is gateway : click vào subnet, edit route (destination (0.0.0.0/0)  , target (chọn gateway igw-....)
6. Tạo EC2 server web : choose vpc network, choose subnet (if choose the subnet that is set at gateway then have to choose to auto-asign public ip (enable))
   Chọn mở port 80 cho web
7. Tạo EC2 Database server: chọn như tạo server web nhưng disable cho kết nối internet, chỗ security group chọn mở ICMP v4 dịch vụ


=> connect to EC2 webserver using ssh
=> from EC2 webserver ping to DB server

NAT: allow subnet private connecting to internet

1. Tao Security Group for DB
Outbound : all
InBound: custom theo mong muốn có thể cho protocol nào truy cập vào
2. Tạo Nat Instance: để sử dụng internet cho subnet và cài xong các dịch vụ như mysql, oracle, ... => sau đó terminal cho đỡ tốn tầm 14$/ tuần 
  chọn detail : network chọn vpc của mình
  chọn subnet: chọn public subnet ta quy định ở vpc
  auto-assign-public: chọn enable
  Add Tag: Name: NAT Instance
3. Security Group chọn cái ở step 1
4. Add Nat Instance đi qua route table của chúng ta. select tick vào row có Main = "Yes" của Route tables của chúng ta.(check column Main) 
Sau đó chọn edit Routes: -> add Route (destination : 0.0.0.0/0 , Target: Instance cho lên gợi ý chọn Tag Name : NAT Instance 
5. disable source/des mặc định của nó: chọn actions->networking->change source/des check

Access Control List: ACL
+ router => ACL => group security
+ Nó sẽ control các traffic (services) đi vào/ra
+ mỗi 1 subnet chỉ duy nhất cho 1 ACL