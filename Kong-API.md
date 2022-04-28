-- Install docker --
**sudo apt update**

Tiếp theo, cài đặt một vài package điều kiện tiên quyết cho phép apt sử dụng các gói qua HTTPS:

**sudo apt install apt-transport-https ca-certificates curl software-properties-common**

Sau đó thêm khóa GPG cho kho Docker vào hệ thống của bạn:

**sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"**

Tiếp theo, update lại list packages với các package Docker từ repo mới được thêm vào:

**sudo apt update**

Đảm bảo bạn sắp cài đặt từ repo Docker thay vì repo Ubuntu mặc định:

**apt-cache policy docker-ce**

Chúng ta sẽ thấy đầu ra như thế này, mặc dù version cho Docker có thể khác:

**docker-ce:**
  **Installed: (none)**
  **Candidate: 18.03.1~ce~3-0~ubuntu**
  **Version table:**
     **18.03.1~ce~3-0~ubuntu 500**
        **500 https://download.docker.com/linux/ubuntu bionic/stable amd64 Packages**

Cuối cùng, cài đặt Docker:

**sudo apt install docker-ce**

Kiểm tra xem Docker đã được cài đặt và có chạy hay không

**sudo systemctl status docker**
