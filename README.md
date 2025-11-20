# Docker

## Docker là gì?
Docker là một nền tảng mã nguồn mở được thiết kế để phát triển, vận chuyển và chạy các ứng dụng bằng cách sử dụng công nghệ container (hay còn gọi là công-ten-nơ hóa).

Container cho phép người dùng đóng gói một ứng dụng cùng với tất cả các thành phần cần thiết để chạy nó (thư viện, dependencies, cấu hình, v.v.) thành một gói duy nhất, độc lập.

## Vấn đề mà Docker giải quyết
Trong quá khứ, việc chuyển ứng dụng từ môi trường phát triển (Development) sang môi trường kiểm thử (Testing) hoặc sản xuất (Production) thường gặp khó khăn do sự khác biệt về hệ điều hành, phiên bản thư viện, hoặc cấu hình.

Docker giải quyết vấn đề này bằng cách đảm bảo rằng môi trường chạy ứng dụng luôn nhất quán, bất kể cơ sở hạ tầng bên dưới là gì.

## Khái niệm chính của Docker
### Docker Image
Image là một khuôn mẫu, là phiên bản tĩnh của ứng dụng và môi trường của nó. Nó bao gồm mã ứng dụng, các thư viện runtime, biến môi trường và file cấu hình.

Tính chất: Chỉ đọc (read-only).

Chức năng: Dùng để tạo ra các Container. Image được xây dựng thông qua một file gọi là Dockerfile.

### Docker Container (Công-ten-nơ Docker)

Container là một phiên bản đang chạy (runtime) của Image. Nó là một môi trường biệt lập, nhẹ, chứa ứng dụng của bạn.

Tính chất: Có thể đọc/ghi (read-write).

Chức năng: Chạy ứng dụng một cách độc lập và cô lập với hệ thống máy chủ.