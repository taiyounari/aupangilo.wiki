**Cách cài OpenGL trên Visual studio code:**
1. Cài VSCode
2. Tải Extension "C/C++ extension for VS Code", mở extension view Ctrl+Shift+X
3. Tải MinGW về. Đưa nó vào Path theo các bước:

-Link MinGW: https://drive.google.com/file/d/1UpQWw1fAfXrz7nK9K9poSrAzKYcHlob2/view. Tải về và giải nén ra

-Tìm _Edit environment variables_ ở thanh search

-Chọn _Environment table_ rồi _Path_ và chọn Edit.

-Thêm một cái bằng cách ấn new rồi thêm vào địa chỉ đến chỗ giải nén cái kia %Chỗ_giải_nén%/MinGW/bin. VD: D:\Document\MinGW\bin

-Ấn OK để lưu

4.Chỉnh sửa các file config launch ở trong .vscode
- Ở c_cpp_properties.json sửa compilerPath

- Ở launch.json sửa miDebuggerPath

- Ở task.json sửa command

Thay _D:\\Document\\MinGW\\bin\\g++.exe_ thanfnh _%Chỗ_giải_nén%\\MinGW\\bin\\g++.exe_