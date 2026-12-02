# Chính Sách Quyền Riêng Tư — iADAS (Privacy Policy)


## TIẾNG VIỆT

**Chính sách quyền riêng tư cho ứng dụng iADAS**  
Ngày cập nhật gần nhất: 02/12/2026  
Nhà phát triển: Đỗ Huy Phương (Cá nhân)  
Email liên hệ: dohuyphuong@gmail.com

### 1. Cam kết cốt lõi: Xử lý hoàn toàn ngoại tuyến (Offline-First)
**iADAS** là ứng dụng hỗ trợ quan sát và cảnh báo lái xe chạy trực tiếp trên thiết bị Android của bạn.  
Chúng tôi **KHÔNG** thu thập, **KHÔNG** tải lên máy chủ đám mây, **KHÔNG** bán và **KHÔNG** chia sẻ hình ảnh camera, video hành trình, dữ liệu vị trí GPS hay thông tin nhận dạng cá nhân của bạn cho bất kỳ bên thứ ba nào.

### 2. Các quyền truy cập thiết bị và mục đích sử dụng
iADAS chỉ yêu cầu các quyền tối thiểu cần thiết để tính năng hoạt động ngay trên máy của bạn và luôn hiển thị hộp thoại giải thích rõ trước khi xin quyền Camera / Vị trí:
- **Camera (CAMERA)**: Đọc khung hình trực tiếp từ camera thiết bị hoặc camera USB để hiển thị giao diện hỗ trợ lái xe, nhận diện làn đường/phương tiện bằng mô hình AI cục bộ và hiệu chuẩn góc nhìn. Toàn bộ khung hình được xử lý trong bộ nhớ tạm (RAM) trên thiết bị và không gửi lên Internet.
- **Vị trí (ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION)**: Chỉ dùng để đọc tốc độ di chuyển (km/h) và hướng xe từ bộ thu GPS trên thiết bị nhằm hiển thị đồng hồ tốc độ, đánh giá cảnh báo và khóa thao tác cài đặt khi xe đang chạy. Trên Android 10–12 (API 29–32), quyền vị trí còn được Android yêu cầu để kết nối Wi-Fi cục bộ với camera hành trình. Tọa độ GPS không được tải lên máy chủ hay chia sẻ cho bên thứ ba.
- **Mạng cục bộ & Wi-Fi (INTERNET, ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE, CHANGE_NETWORK_STATE, NEARBY_WIFI_DEVICES)**: Chỉ dùng để kết nối với camera hành trình Wi-Fi và đọc luồng video RTSP trong mạng nội bộ trên xe (LAN/Wi-Fi của camera hành trình qua Media3 RTSP). Ứng dụng không gửi dữ liệu người dùng về máy chủ quảng cáo, phân tích hay báo lỗi từ xa.
- **Rung (VIBRATE)**: Tạo phản hồi xúc giác cục bộ trên thiết bị khi thao tác hoặc cảnh báo.
- **Chọn video cục bộ (Android Storage Access Framework)**: Khi bạn dùng tính năng phát lại video để hiệu chuẩn, ứng dụng sử dụng bộ chọn tệp chuẩn của hệ điều hành Android (ACTION_OPEN_DOCUMENT) và chỉ đọc đúng tệp bạn chủ động chọn; ứng dụng không xin quyền quét toàn bộ bộ nhớ thiết bị.

### 3. Dữ liệu lưu trữ cục bộ trên thiết bị
- Các cài đặt do bạn chọn (mẫu xe hiển thị, màu sơn, biển số trang trí, thông số hiệu chuẩn camera, bố cục HUD, cài đặt nguồn camera) được lưu cục bộ trong bộ nhớ riêng của ứng dụng (SharedPreferences / filesDir).
- Mật khẩu Wi-Fi camera hành trình (nếu bạn cấu hình tự động kết nối) được mã hóa cục bộ bằng **AES-GCM thông qua Android Keystore** và chỉ lưu trên thiết bị.
- Nhật ký chẩn đoán cục bộ (khi dùng chế độ phát lại hoặc gói sự kiện học cục bộ shadow_events chỉ ghi khi người dùng đồng ý rõ ràng) được lưu hoàn toàn trong thư mục riêng trên máy (filesDir), không tự động gửi ra ngoài.
- Ứng dụng tắt sao lưu đám mây (android:allowBackup="false"). Bạn có thể xóa toàn bộ dữ liệu cục bộ bất cứ lúc nào bằng cách **Xóa dữ liệu ứng dụng** trong Cài đặt Android hoặc gỡ cài đặt ứng dụng.

### 4. Không quảng cáo, Không theo dõi & Cập nhật cho tính năng tương lai
iADAS không tích hợp SDK quảng cáo, không tích hợp SDK phân tích hành vi/crash từ xa và không hướng tới trẻ em dưới 13 tuổi. Phiên bản hiện tại không bắt buộc đăng nhập tài khoản để sử dụng các tính năng ngoại tuyến cơ bản. Nếu các phiên bản trong tương lai bổ sung tính năng tài khoản người dùng (quản lý credit), gửi báo lỗi (report issue) hoặc đóng góp dữ liệu biển báo theo GPS, ứng dụng sẽ thông báo rõ ràng, áp dụng cơ chế đồng ý chủ động (opt-in) và cập nhật Chính sách quyền riêng tư này trước khi phát hành.

### 5. Miễn trừ trách nhiệm an toàn
iADAS là công cụ hỗ trợ quan sát và cảnh báo tham khảo cho người lái, không phải hệ thống tự lái, không điều khiển phanh/ga/vô-lăng và không thay thế gương chiếu hậu hoặc trách nhiệm lái xe an toàn của người điều khiển phương tiện.

### 6. Liên hệ
Nếu bạn có câu hỏi về quyền riêng tư hoặc muốn yêu cầu hỗ trợ, vui lòng liên hệ: dohuyphuong@gmail.com.

---

## ENGLISH

**Privacy Policy for iADAS**  
Last updated: December 2, 2026  
Developer: Đỗ Huy Phương (Personal)  
Contact Email: dohuyphuong@gmail.com

### 1. Offline-First Privacy Commitment
**iADAS** is an offline-first driver-assistance visualization and warning application for Android.  
We **DO NOT** collect, upload, store on remote servers, sell, or share your camera feed, driving videos, GPS location, or personal information with any third party.

### 2. Device Permissions and How They Are Used
iADAS requests only the minimum permissions required for on-device functionality and shows an in-app disclosure dialog before requesting Camera or Location access:
- **Camera (CAMERA)**: Used solely to capture live frames for on-device driver-assistance visualization, local AI lane/object/depth inference, and camera calibration. Frames are processed strictly in device memory and are never transmitted to external servers.
- **Location (ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION)**: Used solely to read real-time vehicle speed and heading from the device GPS receiver for HUD display, warning evaluation, and driving-safety settings lockout. On Android 10–12 (API 29–32), Android also requires Location permission to pair with local in-vehicle Wi-Fi dashcam access points. Location coordinates are neither uploaded nor shared.
- **Local Network & Wi-Fi (INTERNET, ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE, CHANGE_NETWORK_STATE, NEARBY_WIFI_DEVICES)**: Used solely to connect to local in-vehicle Wi-Fi dashcams and decode local RTSP video streams via Media3 RTSP. No personal analytics, crash telemetry, or user data are transmitted to external servers.
- **Vibration (VIBRATE)**: Used to provide local haptic feedback on the device.
- **User-Selected Local Video (Android Storage Access Framework)**: Video replay for calibration uses Android's zero-permission system document picker (ACTION_OPEN_DOCUMENT) and accesses only the specific file chosen by the user.

### 3. On-Device Data Storage
- User preferences (selected display vehicle, custom paint color, decorative plate text, camera calibration profile, HUD layout, and camera source settings) are stored exclusively in private app storage (SharedPreferences / filesDir).
- Dashcam Wi-Fi passphrases (if configured for auto-connect) are encrypted locally using **AES-GCM backed by Android Keystore** and never leave the device.
- Local diagnostic event files (during replay or consent-gated local shadow-event packaging under filesDir/shadow_events) remain strictly on-device and are never automatically uploaded.
- Cloud backup is disabled (android:allowBackup="false"). You can delete all local data at any time by clearing app data in Android Settings or uninstalling iADAS.

### 4. No Ads, No Third-Party Tracking & Future Feature Updates
iADAS does not contain advertising SDKs or third-party analytics/crash trackers, and is not directed at children under 13. The current release does not require an account login for core offline features. If future releases introduce optional user accounts (e.g., credit management), issue reporting, or opt-in GPS traffic-sign contributions, we will update this Privacy Policy and Google Play Data Safety disclosures with clear opt-in controls prior to release.

### 5. Safety Disclaimer
iADAS is a driver-assistance visualization and warning aid only. It is not an autonomous driving system, does not control steering, braking, or throttle, and does not replace legally required mirrors or attentive driving.

### 6. Contact Us
If you have any questions regarding this Privacy Policy, please contact us at dohuyphuong@gmail.com.