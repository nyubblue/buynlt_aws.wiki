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