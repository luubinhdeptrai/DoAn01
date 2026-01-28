# 🚀 ĐỀ XUẤT ĐỀ TÀI - REAL-WORLD WORKFLOW APPLICATIONS

> **Đối tượng**: Sinh viên Kỹ thuật Phần mềm  
> **Định hướng**: Ứng dụng Web với workflow nghiệp vụ chuẩn  
> **Ngày tạo**: 27/01/2026

---

## 📋 TỔNG QUAN CÁC ĐỀ TÀI

| # | Tên đề tài | Workflow chính | Độ khó MVP | Tiềm năng mở rộng |
|---|------------|----------------|------------|-------------------|
| 1 | Food Delivery Platform | Đặt món → Chế biến → Giao hàng → Nhận | ⭐⭐ | 🚀🚀🚀 |
| 2 | Cinema Booking System | Chọn phim → Chọn ghế → Thanh toán → Nhận vé | ⭐⭐ | 🚀🚀🚀 |
| 3 | Bus/Coach Booking Platform | Tìm tuyến → Đặt vé → Thanh toán → Lên xe | ⭐⭐ | 🚀🚀🚀 |
| 4 | Hotel Booking System | Tìm phòng → Đặt phòng → Thanh toán → Check-in | ⭐⭐⭐ | 🚀🚀🚀 |
| 5 | Home Services Marketplace | Đặt dịch vụ → Matching → Thực hiện → Đánh giá | ⭐⭐⭐ | 🚀🚀🚀 |
| 6 | Medical Appointment System | Đặt lịch → Khám → Kê đơn → Thanh toán | ⭐⭐⭐ | 🚀🚀🚀 |
| 7 | Laundry Service Platform | Đặt giặt → Thu gom → Giặt → Giao trả | ⭐⭐ | 🚀🚀 |

---

## 🍔 ĐỀ TÀI 1: FOOD DELIVERY PLATFORM
### *Nền tảng đặt và giao đồ ăn trực tuyến*

### 🔍 Tham khảo trên thị trường
- **GrabFood** (grab.com/vn/food) - Nền tảng giao đồ ăn lớn nhất Việt Nam
- **ShopeeFood** (shopeefood.vn) - Food delivery tích hợp với e-commerce
- **Baemin** (baemin.vn) - Food delivery với UI/UX đặc trưng

### 🎯 Bài toán thực tế
Người dùng muốn đặt đồ ăn từ nhiều nhà hàng khác nhau, theo dõi trạng thái đơn hàng real-time và nhận giao tận nơi. Nhà hàng cần quản lý đơn, cập nhật menu. Shipper cần nhận đơn và điều hướng giao hàng.

### 🔄 WORKFLOW NGHIỆP VỤ CHÍNH

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   ĐẶT MÓN   │ → │  XÁC NHẬN   │ → │  CHẾ BIẾN   │ → │  GIAO HÀNG  │ → │  HOÀN TẤT   │
│             │    │   NHÀ HÀNG  │    │             │    │             │    │             │
│ - Chọn món  │    │ - Accept/   │    │ - Chuẩn bị  │    │ - Shipper   │    │ - Nhận hàng │
│ - Thêm giỏ  │    │   Reject    │    │ - Đóng gói  │    │   nhận đơn  │    │ - Đánh giá  │
│ - Checkout  │    │ - Estimate  │    │ - Ready to  │    │ - Tracking  │    │ - Payment   │
│ - Payment   │    │   time      │    │   pickup    │    │   live      │    │   confirm   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

**Chi tiết các trạng thái đơn hàng:**
1. `PENDING` - Đơn mới tạo, chờ thanh toán
2. `PAID` - Đã thanh toán, chờ nhà hàng xác nhận
3. `CONFIRMED` - Nhà hàng đã xác nhận
4. `PREPARING` - Đang chế biến
5. `READY_FOR_PICKUP` - Sẵn sàng để shipper lấy
6. `PICKED_UP` - Shipper đã lấy hàng
7. `DELIVERING` - Đang giao
8. `DELIVERED` - Đã giao thành công
9. `CANCELLED` - Đã hủy
10. `REFUNDED` - Đã hoàn tiền

### 👥 CÁC VAI TRÒ TRONG HỆ THỐNG

| Vai trò | Mô tả | Chức năng chính |
|---------|-------|-----------------|
| **Customer** | Người đặt món | Tìm kiếm, đặt món, theo dõi, đánh giá |
| **Restaurant** | Nhà hàng/Quán ăn | Quản lý menu, nhận đơn, cập nhật trạng thái |
| **Shipper** | Người giao hàng | Nhận đơn, giao hàng, cập nhật vị trí |
| **Admin** | Quản trị hệ thống | Quản lý users, nhà hàng, báo cáo, xử lý tranh chấp |

### 📝 CHỨC NĂNG THEO MỨC ĐỘ

#### 🔴 HIGH (MVP - Bắt buộc)

**Customer Web:**
- [ ] Đăng ký/Đăng nhập (Email, Google OAuth)
- [ ] Tìm kiếm nhà hàng theo tên, loại món, vị trí
- [ ] Xem chi tiết nhà hàng và menu
- [ ] Thêm món vào giỏ hàng (add/remove/update quantity)
- [ ] Checkout với địa chỉ giao hàng
- [ ] Thanh toán online (VNPay/Momo integration)
- [ ] Theo dõi trạng thái đơn hàng real-time
- [ ] Xem lịch sử đơn hàng
- [ ] Đánh giá và review sau khi nhận hàng

**Restaurant Portal:**
- [ ] Đăng ký nhà hàng (pending approval)
- [ ] Quản lý menu (CRUD dishes, categories, prices)
- [ ] Quản lý giờ mở cửa, trạng thái hoạt động
- [ ] Nhận và xử lý đơn hàng (accept/reject)
- [ ] Cập nhật trạng thái chế biến
- [ ] Xem thống kê đơn hàng cơ bản

**Shipper Web:**
- [ ] Đăng ký làm shipper (pending approval)
- [ ] Bật/tắt trạng thái online
- [ ] Xem danh sách đơn hàng có thể nhận
- [ ] Nhận đơn và xác nhận lấy hàng
- [ ] Cập nhật trạng thái giao hàng
- [ ] Xem thu nhập và lịch sử giao hàng

**Admin Dashboard:**
- [ ] Dashboard tổng quan (orders, revenue, users)
- [ ] Quản lý customers (view, ban/unban)
- [ ] Quản lý restaurants (approve, suspend)
- [ ] Quản lý shippers (approve, view performance)
- [ ] Quản lý categories món ăn
- [ ] Xem báo cáo doanh thu cơ bản

#### 🟡 MEDIUM (Nâng cao)

**Customer Web:**
- [ ] Lưu địa chỉ yêu thích (nhiều địa chỉ)
- [ ] Yêu thích nhà hàng/món ăn
- [ ] Áp dụng mã giảm giá (voucher codes)
- [ ] Đặt hàng lại từ lịch sử (reorder)
- [ ] Chia sẻ giỏ hàng nhóm (group order)
- [ ] Schedule order (đặt trước thời gian giao)
- [ ] Multiple payment methods (COD, wallet, card)
- [ ] Tích điểm thưởng (loyalty points)
- [ ] Chat với nhà hàng/shipper
- [ ] Push notifications (web push)
- [ ] Gợi ý món ăn dựa trên lịch sử (AI)
- [ ] Tìm kiếm bằng giọng nói (AI)

**Restaurant Portal:**
- [ ] Quản lý combo/set menu
- [ ] Flash sale và khuyến mãi
- [ ] Quản lý nguyên liệu và tự động ẩn món hết hàng
- [ ] Báo cáo chi tiết (top dishes, peak hours)
- [ ] Phản hồi đánh giá của khách
- [ ] Multi-branch management
- [ ] Dự đoán demand theo giờ (AI)
- [ ] Auto-suggest giá tối ưu (AI)

**Shipper Web:**
- [ ] Tối ưu route giao nhiều đơn (AI)
- [ ] Earnings breakdown chi tiết
- [ ] Bonus và incentive tracking
- [ ] Đánh giá từ khách hàng

**Admin Dashboard:**
- [ ] Quản lý vouchers và promotions
- [ ] Heat map đơn hàng theo khu vực
- [ ] Real-time monitoring hệ thống
- [ ] Revenue analytics chi tiết
- [ ] Fraud detection dashboard (AI)
- [ ] Churn prediction (AI)
- [ ] Customer segmentation (AI)

#### 🟢 LOW (Mở rộng)

- [ ] Chatbot hỗ trợ khách hàng (AI)
- [ ] Nhận diện món ăn qua hình ảnh để tìm kiếm (AI)
- [ ] Dynamic pricing theo demand (AI)
- [ ] Dự đoán thời gian giao hàng chính xác (AI)
- [ ] Subscription meal plans
- [ ] Corporate ordering (B2B)
- [ ] Kitchen display system integration
- [ ] POS integration cho nhà hàng
- [ ] Driver app với offline mode
- [ ] Multi-language support
- [ ] Dark mode

### 🖥️ GỢI Ý MÀN HÌNH FRONTEND

#### Customer Web App
```
├── Home Page
│   ├── Search bar với location
│   ├── Categories slider
│   ├── Featured restaurants
│   ├── Promotions banner
│   └── Near me restaurants
├── Restaurant Listing
│   ├── Filters (cuisine, rating, price, distance)
│   ├── Sort options
│   └── Restaurant cards với rating, delivery time
├── Restaurant Detail
│   ├── Header (cover, logo, info, rating)
│   ├── Menu categories tabs
│   ├── Dishes list với add to cart
│   └── Reviews section
├── Cart Page
│   ├── Items list với quantity controls
│   ├── Special instructions
│   ├── Voucher input
│   └── Order summary
├── Checkout Page
│   ├── Delivery address (saved/new)
│   ├── Delivery time (ASAP/scheduled)
│   ├── Payment method selection
│   └── Order confirmation
├── Order Tracking
│   ├── Order status stepper
│   ├── Map với shipper location (real-time)
│   ├── Estimated time
│   └── Contact shipper/restaurant
├── Order History
│   ├── Orders list với status
│   ├── Order detail modal
│   └── Reorder button
└── Profile
    ├── Personal info
    ├── Saved addresses
    ├── Payment methods
    ├── Favorites
    └── Settings
```

#### Restaurant Portal
```
├── Dashboard
│   ├── Today's summary (orders, revenue)
│   ├── Pending orders alerts
│   ├── Recent reviews
│   └── Quick actions
├── Order Management
│   ├── Incoming orders (real-time với sound)
│   ├── Active orders board (Kanban style)
│   ├── Order history với filters
│   └── Order detail modal
├── Menu Management
│   ├── Categories list
│   ├── Dishes CRUD
│   ├── Combo/Set menu builder
│   └── Bulk operations (enable/disable)
├── Promotions
│   ├── Active promotions
│   ├── Create new promotion
│   └── Promotion analytics
├── Analytics
│   ├── Sales charts
│   ├── Top selling items
│   ├── Peak hours analysis
│   └── Customer insights
└── Settings
    ├── Store info
    ├── Operating hours
    ├── Delivery zones
    └── Bank account
```

#### Admin Dashboard
```
├── Dashboard
│   ├── KPIs cards (GMV, orders, users, revenue)
│   ├── Orders trend chart
│   ├── Revenue by category
│   └── System health status
├── Users Management
│   ├── Customers list
│   ├── Customer detail (orders, spending)
│   └── Bulk actions
├── Restaurants Management
│   ├── Pending approvals queue
│   ├── Active restaurants
│   ├── Restaurant detail & performance
│   └── Commission settings
├── Shippers Management
│   ├── Pending approvals
│   ├── Active shippers
│   ├── Performance leaderboard
│   └── Payout management
├── Orders
│   ├── All orders với filters
│   ├── Disputed orders
│   └── Refund requests
├── Promotions
│   ├── Platform-wide promotions
│   ├── Voucher codes management
│   └── Campaign analytics
├── Reports
│   ├── Revenue reports
│   ├── Restaurant reports
│   ├── Shipper reports
│   └── Custom report builder
└── Settings
    ├── Platform configuration
    ├── Commission rates
    ├── Notification templates
    └── Admin users
```

### 🤖 TÍNH NĂNG AI CÓ THỂ TÍCH HỢP

| Tính năng | Công nghệ | Mô tả |
|-----------|-----------|-------|
| Gợi ý món ăn | Collaborative Filtering | Recommend dựa trên lịch sử và users tương tự |
| Dự đoán thời gian giao | Regression + Historical Data | Ước tính thời gian chính xác hơn |
| Tìm kiếm bằng hình ảnh | Computer Vision (CNN) | Upload ảnh để tìm món tương tự |
| Fraud Detection | Anomaly Detection | Phát hiện đơn hàng gian lận |
| Dynamic Pricing | Demand Forecasting | Điều chỉnh giá theo nhu cầu |
| Route Optimization | Graph Algorithms + ML | Tối ưu đường đi cho shipper |
| Chatbot Support | NLP + LLM | Hỗ trợ khách hàng tự động |
| Review Sentiment | Sentiment Analysis | Phân tích cảm xúc từ reviews |

### ✅ VÌ SAO PHÙ HỢP CHO SINH VIÊN KTPM

| Tiêu chí | Đánh giá | Giải thích |
|----------|----------|------------|
| **Dễ làm MVP** | ⭐⭐⭐⭐⭐ | Workflow rõ ràng, có thể đơn giản hóa (bỏ shipper app, chỉ web) |
| **Dễ mở rộng** | ⭐⭐⭐⭐⭐ | Thêm features dần: payment → tracking → AI |
| **Dễ trình bày** | ⭐⭐⭐⭐⭐ | Ai cũng hiểu GrabFood, dễ demo live |
| **Multi-role** | ⭐⭐⭐⭐⭐ | 4 roles với RBAC rõ ràng |
| **Real-time** | ⭐⭐⭐⭐ | WebSocket cho order tracking |
| **Clean Architecture** | ⭐⭐⭐⭐⭐ | Dễ áp dụng Layered/Clean Architecture |
| **Event-driven** | ⭐⭐⭐⭐ | Order status changes là events tự nhiên |

---

## 🎬 ĐỀ TÀI 2: CINEMA BOOKING SYSTEM
### *Hệ thống đặt vé xem phim trực tuyến*

### 🔍 Tham khảo trên thị trường
- **CGV** (cgv.vn) - Chuỗi rạp phim lớn nhất Việt Nam
- **Galaxy Cinema** (galaxycine.vn) - Hệ thống rạp phim Galaxy
- **Lotte Cinema** (lottecinemavn.com) - Chuỗi rạp Lotte

### 🎯 Bài toán thực tế
Khách hàng muốn xem lịch chiếu, chọn phim, chọn ghế và thanh toán online thay vì xếp hàng tại quầy. Rạp phim cần quản lý lịch chiếu, ghế ngồi, và báo cáo doanh thu.

### 🔄 WORKFLOW NGHIỆP VỤ CHÍNH

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  CHỌN PHIM  │ → │  CHỌN SUẤT  │ → │  CHỌN GHẾ   │ → │ THANH TOÁN  │ → │   NHẬN VÉ   │
│             │    │   CHIẾU     │    │             │    │             │    │             │
│ - Xem phim  │    │ - Chọn rạp  │    │ - Seat map  │    │ - Payment   │    │ - QR code   │
│ - Trailer   │    │ - Chọn ngày │    │ - Hold 10m  │    │ - Confirm   │    │ - Email     │
│ - Rating    │    │ - Chọn giờ  │    │ - Combos    │    │ - Timeout   │    │ - Check-in  │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

**Chi tiết trạng thái booking:**
1. `SELECTING_SEATS` - Đang chọn ghế (hold tạm 10 phút)
2. `PENDING_PAYMENT` - Chờ thanh toán (timeout 15 phút)
3. `PAID` - Đã thanh toán, vé confirmed
4. `CHECKED_IN` - Đã check-in tại rạp
5. `COMPLETED` - Suất chiếu đã kết thúc
6. `CANCELLED` - Đã hủy
7. `EXPIRED` - Hết hạn thanh toán
8. `REFUNDED` - Đã hoàn tiền

### 👥 CÁC VAI TRÒ TRONG HỆ THỐNG

| Vai trò | Mô tả | Chức năng chính |
|---------|-------|-----------------|
| **Customer** | Khách hàng | Đặt vé, xem lịch sử, tích điểm |
| **Staff** | Nhân viên rạp | Check-in, bán tại quầy, hỗ trợ |
| **Cinema Manager** | Quản lý rạp | Quản lý lịch chiếu, phòng, giá vé |
| **Admin** | Quản trị hệ thống | Quản lý phim, rạp, báo cáo toàn hệ thống |

### 📝 CHỨC NĂNG THEO MỨC ĐỘ

#### 🔴 HIGH (MVP - Bắt buộc)

**Customer Web:**
- [ ] Đăng ký/Đăng nhập (Email, Google, Facebook)
- [ ] Xem danh sách phim đang chiếu và sắp chiếu
- [ ] Xem chi tiết phim (trailer, mô tả, đánh giá, diễn viên)
- [ ] Xem lịch chiếu theo phim/theo rạp/theo ngày
- [ ] Chọn ghế với seat map interactive
- [ ] Giữ ghế tạm thời (10 phút countdown)
- [ ] Thêm combo bắp nước
- [ ] Thanh toán online (VNPay/Momo)
- [ ] Nhận vé điện tử (QR code qua email)
- [ ] Xem lịch sử đặt vé
- [ ] Đánh giá phim sau khi xem

**Staff Portal:**
- [ ] Đăng nhập nhân viên
- [ ] Check-in khách bằng QR code scanner
- [ ] Bán vé tại quầy (walk-in)
- [ ] Xem tình trạng ghế theo suất chiếu
- [ ] In vé giấy

**Cinema Manager Portal:**
- [ ] Quản lý phòng chiếu (tên, số ghế, loại phòng)
- [ ] Thiết lập seat layout cho mỗi phòng
- [ ] Tạo lịch chiếu (phim, phòng, giờ, giá)
- [ ] Quản lý giá vé theo loại ghế, ngày, giờ
- [ ] Quản lý combo bắp nước
- [ ] Xem báo cáo doanh thu theo ngày/tuần/tháng

**Admin Dashboard:**
- [ ] Dashboard tổng quan toàn hệ thống
- [ ] Quản lý danh sách phim (CRUD, poster, trailer)
- [ ] Quản lý danh sách rạp (chains)
- [ ] Quản lý users (customers, staff, managers)
- [ ] Báo cáo doanh thu toàn chuỗi
- [ ] Quản lý nội dung (banners, promotions)

#### 🟡 MEDIUM (Nâng cao)

**Customer Web:**
- [ ] Membership tích điểm thưởng
- [ ] Đổi điểm lấy voucher
- [ ] Yêu thích phim (watchlist)
- [ ] Nhắc lịch chiếu yêu thích
- [ ] Chia sẻ booking với bạn bè
- [ ] Mời bạn chọn ghế cùng (group booking)
- [ ] Multiple payment methods
- [ ] Mua gift card
- [ ] Lọc phim theo thể loại, rating
- [ ] Gợi ý phim dựa trên sở thích (AI)
- [ ] Nhắc nhở trước giờ chiếu (notifications)
- [ ] Đánh giá chi tiết (diễn xuất, kịch bản, hình ảnh)

**Staff Portal:**
- [ ] Quản lý hàng đợi tại quầy
- [ ] Xử lý đổi/trả vé
- [ ] Report incidents
- [ ] Chat support với khách

**Cinema Manager Portal:**
- [ ] Bulk import lịch chiếu
- [ ] Dynamic pricing theo demand (AI)
- [ ] Dự báo lượng khách (AI)
- [ ] Quản lý promotions riêng rạp
- [ ] Staff scheduling
- [ ] Inventory management (bắp, nước)

**Admin Dashboard:**
- [ ] Movie performance analytics
- [ ] Predictive analytics cho scheduling (AI)
- [ ] Customer segmentation (AI)
- [ ] A/B testing cho pricing
- [ ] Notification campaign manager
- [ ] Revenue forecasting (AI)

#### 🟢 LOW (Mở rộng)

- [ ] Chatbot hỗ trợ đặt vé (AI)
- [ ] Voice booking assistant (AI)
- [ ] AR seat preview
- [ ] Social features (reviews từ friends)
- [ ] Movie recommendations engine (AI)
- [ ] Sentiment analysis từ reviews (AI)
- [ ] Integration với review sites (IMDB, Rotten Tomatoes)
- [ ] E-wallet tích hợp
- [ ] Corporate booking
- [ ] Private screening booking
- [ ] Accessibility features

### 🖥️ GỢI Ý MÀN HÌNH FRONTEND

#### Customer Web App
```
├── Home Page
│   ├── Hero banner slider (featured movies)
│   ├── Now Showing carousel
│   ├── Coming Soon section
│   ├── Promotions
│   └── Quick booking widget
├── Movies Listing
│   ├── Filters (genre, rating, language)
│   ├── Sort (popularity, release date)
│   └── Movie cards với rating & showtime count
├── Movie Detail
│   ├── Trailer player (YouTube embed)
│   ├── Movie info (duration, genre, cast, director)
│   ├── User ratings & reviews
│   ├── Showtimes by cinema
│   └── "Book Now" CTA
├── Seat Selection
│   ├── Cinema & showtime info header
│   ├── Interactive seat map (drag, zoom)
│   ├── Seat legend (available, selected, taken, VIP)
│   ├── Selected seats summary
│   ├── Countdown timer
│   └── Combo selection popup
├── Checkout
│   ├── Booking summary
│   ├── Apply voucher
│   ├── Payment method selection
│   └── Terms confirmation
├── Booking Confirmation
│   ├── Success animation
│   ├── QR code ticket
│   ├── Booking details
│   ├── Add to calendar
│   └── Share options
├── My Bookings
│   ├── Upcoming bookings
│   ├── Past bookings
│   ├── Cancelled bookings
│   └── Booking detail modal
└── Profile
    ├── Personal info
    ├── Membership tier & points
    ├── Favorite movies
    ├── Preferences
    └── Payment methods
```

#### Staff Portal
```
├── Check-in Station
│   ├── QR scanner interface
│   ├── Manual ticket lookup
│   ├── Current showtime status
│   └── Check-in confirmation
├── Walk-in Sales
│   ├── Quick movie selection
│   ├── Seat selection
│   ├── Combo add-on
│   └── Payment processing
├── Today's Schedule
│   ├── Showtimes list
│   ├── Occupancy indicators
│   └── Quick actions
└── Support
    ├── Customer lookup
    ├── Ticket modification
    └── Incident report
```

#### Cinema Manager Portal
```
├── Dashboard
│   ├── Today's revenue
│   ├── Occupancy rate by room
│   ├── Top movies chart
│   └── Alerts (low inventory, issues)
├── Schedule Management
│   ├── Calendar view (room × time)
│   ├── Drag-drop showtime creation
│   ├── Bulk scheduling tool
│   └── Conflict detection
├── Room Management
│   ├── Room list
│   ├── Seat layout editor (drag-drop)
│   └── Room features & equipment
├── Pricing Management
│   ├── Base price configuration
│   ├── Price rules (time, day, seat type)
│   ├── Special pricing (holidays)
│   └── Dynamic pricing settings
├── Concessions
│   ├── Products CRUD
│   ├── Combo builder
│   ├── Inventory tracking
│   └── Sales reports
├── Reports
│   ├── Daily/weekly/monthly revenue
│   ├── Movie performance
│   ├── Seat utilization
│   └── Staff performance
└── Settings
    ├── Cinema info
    ├── Operating hours
    ├── Staff management
    └── Notification settings
```

#### Admin Dashboard
```
├── System Dashboard
│   ├── Chain-wide KPIs
│   ├── Revenue by cinema
│   ├── Top movies nationwide
│   └── System health
├── Movies Management
│   ├── Movies database
│   ├── Add/Edit movie (poster, trailer, info)
│   ├── Release schedule
│   └── Performance analytics
├── Cinemas Management
│   ├── Cinema list
│   ├── Add new cinema
│   ├── Manager assignments
│   └── Cinema performance comparison
├── Users Management
│   ├── Customers (view, membership)
│   ├── Staff accounts
│   ├── Manager accounts
│   └── Role permissions
├── Promotions
│   ├── Voucher codes
│   ├── Campaign management
│   ├── Partner promotions
│   └── Analytics
├── Reports
│   ├── Revenue reports
│   ├── Customer reports
│   ├── Movie reports
│   └── Custom report builder
└── System Settings
    ├── Global configurations
    ├── Payment gateway settings
    ├── Email templates
    └── Integrations
```

### 🤖 TÍNH NĂNG AI CÓ THỂ TÍCH HỢP

| Tính năng | Công nghệ | Mô tả |
|-----------|-----------|-------|
| Movie Recommendations | Collaborative Filtering | Gợi ý phim dựa trên lịch sử xem |
| Dynamic Pricing | Demand Forecasting | Điều chỉnh giá theo nhu cầu |
| Occupancy Prediction | Time-series Analysis | Dự báo lượng khách |
| Sentiment Analysis | NLP | Phân tích reviews để đánh giá phim |
| Chatbot | LLM + RAG | Hỗ trợ đặt vé qua chat |
| Optimal Scheduling | Optimization Algorithms | Tối ưu lịch chiếu |
| Customer Segmentation | Clustering | Phân nhóm khách hàng cho marketing |

### ✅ VÌ SAO PHÙ HỢP CHO SINH VIÊN KTPM

| Tiêu chí | Đánh giá | Giải thích |
|----------|----------|------------|
| **Dễ làm MVP** | ⭐⭐⭐⭐⭐ | Workflow rõ ràng, data model đơn giản |
| **Dễ mở rộng** | ⭐⭐⭐⭐⭐ | Thêm features: membership, AI, multi-cinema |
| **Dễ trình bày** | ⭐⭐⭐⭐⭐ | Ai cũng từng đặt vé phim online |
| **Multi-role** | ⭐⭐⭐⭐⭐ | 4 roles với permissions khác nhau |
| **Real-time** | ⭐⭐⭐⭐⭐ | Seat holding, availability updates |
| **Clean Architecture** | ⭐⭐⭐⭐⭐ | Domain rõ ràng: Movie, Showtime, Booking |
| **Event-driven** | ⭐⭐⭐⭐ | Booking events, payment events |

---

## 🚌 ĐỀ TÀI 3: BUS/COACH BOOKING PLATFORM
### *Nền tảng đặt vé xe khách liên tỉnh*

### 🔍 Tham khảo trên thị trường
- **VeXeRe** (vexere.com) - Nền tảng đặt vé xe lớn nhất Việt Nam
- **Futa Bus Lines** (futabus.vn) - Hãng xe và booking platform
- **123Go** (123go.vn) - Đặt vé xe và tour

### 🎯 Bài toán thực tế
Hành khách cần tìm chuyến xe phù hợp về quê, đi du lịch với nhiều hãng xe khác nhau. Nhà xe cần quản lý chuyến, ghế, và tài xế. Hệ thống giúp kết nối và tự động hóa quy trình đặt vé.

### 🔄 WORKFLOW NGHIỆP VỤ CHÍNH

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ TÌM CHUYẾN  │ → │  CHỌN GHẾ   │ → │ THANH TOÁN  │ → │   LÊN XE    │ → │  HOÀN TẤT   │
│             │    │             │    │             │    │             │    │             │
│ - Điểm đi   │    │ - Seat map  │    │ - Payment   │    │ - Check-in  │    │ - Đánh giá  │
│ - Điểm đến  │    │ - Điểm đón  │    │ - E-ticket  │    │ - Boarding  │    │ - Feedback  │
│ - Ngày đi   │    │ - Điểm trả  │    │ - SMS/Email │    │ - Tracking  │    │             │
│ - Hãng xe   │    │             │    │             │    │             │    │             │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

**Chi tiết trạng thái booking:**
1. `PENDING` - Đang chờ thanh toán
2. `CONFIRMED` - Đã thanh toán, vé confirmed
3. `CHECKED_IN` - Đã lên xe
4. `IN_TRANSIT` - Đang trên đường
5. `COMPLETED` - Đã đến nơi
6. `CANCELLED` - Đã hủy
7. `NO_SHOW` - Không đến lên xe
8. `REFUNDED` - Đã hoàn tiền

### 👥 CÁC VAI TRÒ TRONG HỆ THỐNG

| Vai trò | Mô tả | Chức năng chính |
|---------|-------|-----------------|
| **Customer** | Hành khách | Tìm chuyến, đặt vé, theo dõi chuyến |
| **Bus Operator** | Nhà xe | Quản lý chuyến, xe, tài xế, giá |
| **Driver** | Tài xế | Check-in hành khách, cập nhật trạng thái |
| **Admin** | Quản trị hệ thống | Quản lý nhà xe, routes, báo cáo |

### 📝 CHỨC NĂNG THEO MỨC ĐỘ

#### 🔴 HIGH (MVP - Bắt buộc)

**Customer Web:**
- [ ] Đăng ký/Đăng nhập
- [ ] Tìm chuyến xe (điểm đi, điểm đến, ngày)
- [ ] Filter theo hãng xe, giờ, giá, loại xe
- [ ] Xem chi tiết chuyến (thời gian, tiện ích, reviews)
- [ ] Chọn ghế với seat map
- [ ] Chọn điểm đón/trả khách
- [ ] Thanh toán online
- [ ] Nhận e-ticket (QR code)
- [ ] Xem lịch sử chuyến đi
- [ ] Hủy vé và hoàn tiền (theo chính sách)
- [ ] Đánh giá sau chuyến đi

**Bus Operator Portal:**
- [ ] Đăng ký nhà xe (pending approval)
- [ ] Quản lý xe (biển số, loại xe, số ghế, tiện ích)
- [ ] Thiết lập seat layout cho từng loại xe
- [ ] Quản lý tuyến đường (điểm đón/trả)
- [ ] Tạo và quản lý chuyến xe
- [ ] Quản lý giá vé theo tuyến, ngày
- [ ] Quản lý tài xế
- [ ] Xem booking và doanh thu

**Driver App:**
- [ ] Đăng nhập
- [ ] Xem danh sách chuyến được phân công
- [ ] Xem manifest hành khách
- [ ] Check-in hành khách bằng QR
- [ ] Cập nhật trạng thái chuyến (khởi hành, đến nơi)
- [ ] Report incidents

**Admin Dashboard:**
- [ ] Dashboard tổng quan
- [ ] Quản lý nhà xe (approve, suspend)
- [ ] Quản lý routes (tỉnh/thành, bến xe)
- [ ] Quản lý customers
- [ ] Báo cáo doanh thu platform
- [ ] Xử lý complaints

#### 🟡 MEDIUM (Nâng cao)

**Customer Web:**
- [ ] So sánh nhiều chuyến xe
- [ ] Đặt vé khứ hồi
- [ ] Đặt cho nhiều hành khách
- [ ] Lưu hành trình yêu thích
- [ ] Price alerts (thông báo khi giá giảm)
- [ ] Membership và tích điểm
- [ ] Đổi điểm lấy voucher
- [ ] Theo dõi xe real-time trên map
- [ ] Chat với nhà xe
- [ ] Gợi ý chuyến phổ biến (AI)
- [ ] Dự đoán giá tương lai (AI)

**Bus Operator Portal:**
- [ ] Dynamic pricing theo demand (AI)
- [ ] Quản lý promotions
- [ ] Multi-branch management
- [ ] Analytics chi tiết (occupancy, revenue)
- [ ] Dự báo demand theo route (AI)
- [ ] Driver performance tracking
- [ ] Fuel và maintenance tracking
- [ ] Auto-scheduling (AI)

**Driver App:**
- [ ] GPS tracking và chia sẻ vị trí
- [ ] Navigation integration
- [ ] Delay notifications tự động
- [ ] Offline mode
- [ ] Emergency SOS button

**Admin Dashboard:**
- [ ] Heat map routes phổ biến
- [ ] Price monitoring across operators
- [ ] Fraud detection (AI)
- [ ] Customer segmentation (AI)
- [ ] Revenue prediction (AI)
- [ ] Partner API management

#### 🟢 LOW (Mở rộng)

- [ ] Chatbot hỗ trợ đặt vé (AI)
- [ ] Voice search (AI)
- [ ] Multi-modal booking (xe + tàu)
- [ ] Corporate booking
- [ ] Travel insurance integration
- [ ] Hotel/tour combo packages
- [ ] Loyalty program cross-partners
- [ ] Carbon footprint calculator
- [ ] Accessibility features
- [ ] Multi-language support

### 🖥️ GỢI Ý MÀN HÌNH FRONTEND

#### Customer Web App
```
├── Home Page
│   ├── Search widget (from, to, date, passengers)
│   ├── Popular routes
│   ├── Featured operators
│   ├── Promotions banner
│   └── Why choose us section
├── Search Results
│   ├── Filters sidebar (time, price, operator, amenities)
│   ├── Sort options
│   ├── Trip cards (departure, arrival, duration, price)
│   └── Compare selected trips
├── Trip Detail
│   ├── Operator info và rating
│   ├── Trip timeline (stops, duration)
│   ├── Bus amenities (WiFi, AC, toilet, USB)
│   ├── Boarding/Dropping points
│   ├── Reviews from passengers
│   └── Price breakdown
├── Seat Selection
│   ├── Bus layout (upper/lower deck if sleeper)
│   ├── Seat types legend
│   ├── Selected seats summary
│   └── Boarding point selection
├── Passenger Details
│   ├── Passenger info form
│   ├── Contact details
│   ├── Special requests
│   └── Insurance options
├── Checkout
│   ├── Trip summary
│   ├── Passenger summary
│   ├── Voucher input
│   ├── Payment methods
│   └── Cancellation policy
├── Booking Confirmation
│   ├── E-ticket với QR code
│   ├── Trip details
│   ├── Boarding instructions
│   ├── Add to calendar
│   └── Share ticket
├── Live Tracking
│   ├── Map với bus location
│   ├── ETA updates
│   ├── Bus info
│   └── Contact driver
├── My Trips
│   ├── Upcoming trips
│   ├── Past trips
│   ├── Cancelled trips
│   └── Trip detail modal
└── Profile
    ├── Personal info
    ├── Saved passengers
    ├── Favorite routes
    ├── Points & rewards
    └── Preferences
```

#### Bus Operator Portal
```
├── Dashboard
│   ├── Today's trips overview
│   ├── Revenue metrics
│   ├── Bookings today
│   └── Alerts (low booking, issues)
├── Fleet Management
│   ├── Buses list
│   ├── Add/Edit bus
│   ├── Seat layout editor
│   └── Maintenance schedule
├── Routes
│   ├── Routes list
│   ├── Create route (stops, timing)
│   ├── Boarding/Dropping points
│   └── Route pricing
├── Schedules
│   ├── Calendar view
│   ├── Create trip
│   ├── Recurring schedules
│   └── Driver assignment
├── Bookings
│   ├── All bookings
│   ├── Today's passengers
│   ├── Cancellation requests
│   └── Manifest export
├── Drivers
│   ├── Drivers list
│   ├── Add/Edit driver
│   ├── License management
│   └── Performance tracking
├── Pricing
│   ├── Base prices
│   ├── Dynamic pricing rules
│   ├── Seasonal pricing
│   └── Promotions
├── Analytics
│   ├── Revenue reports
│   ├── Occupancy analysis
│   ├── Route performance
│   └── Customer insights
└── Settings
    ├── Company profile
    ├── Bank details
    ├── Policies (cancellation, baggage)
    └── Staff accounts
```

#### Admin Dashboard
```
├── Dashboard
│   ├── Platform metrics (GMV, bookings, users)
│   ├── Top routes
│   ├── Top operators
│   └── System health
├── Operators Management
│   ├── Pending approvals
│   ├── Active operators
│   ├── Operator detail & performance
│   └── Commission settings
├── Routes Management
│   ├── Cities/Provinces database
│   ├── Bus stations
│   ├── Popular routes analytics
│   └── Route suggestions
├── Customers
│   ├── Customer list
│   ├── Customer detail
│   ├── Complaint handling
│   └── Refund requests
├── Promotions
│   ├── Platform promotions
│   ├── Voucher codes
│   ├── Partner campaigns
│   └── Analytics
├── Reports
│   ├── Transaction reports
│   ├── Operator reports
│   ├── Revenue reports
│   └── Custom reports
└── Settings
    ├── Platform configuration
    ├── Commission rates
    ├── Payment gateways
    └── Email/SMS templates
```

### 🤖 TÍNH NĂNG AI CÓ THỂ TÍCH HỢP

| Tính năng | Công nghệ | Mô tả |
|-----------|-----------|-------|
| Price Prediction | Time-series Forecasting | Dự đoán giá vé tương lai |
| Demand Forecasting | ML Regression | Dự báo lượng khách theo route |
| Dynamic Pricing | RL/Optimization | Tối ưu giá theo nhu cầu |
| Route Recommendations | Collaborative Filtering | Gợi ý tuyến đường phổ biến |
| ETA Prediction | GPS + ML | Dự đoán thời gian đến |
| Chatbot | NLP + LLM | Hỗ trợ tìm và đặt vé |
| Fraud Detection | Anomaly Detection | Phát hiện booking bất thường |

### ✅ VÌ SAO PHÙ HỢP CHO SINH VIÊN KTPM

| Tiêu chí | Đánh giá | Giải thích |
|----------|----------|------------|
| **Dễ làm MVP** | ⭐⭐⭐⭐⭐ | Workflow chuẩn, sinh viên hay về quê = hiểu rõ |
| **Dễ mở rộng** | ⭐⭐⭐⭐⭐ | Thêm tracking, AI pricing, multi-operator |
| **Dễ trình bày** | ⭐⭐⭐⭐⭐ | VeXeRe rất phổ biến, dễ reference |
| **Multi-role** | ⭐⭐⭐⭐⭐ | 4 roles với domain riêng |
| **Real-time** | ⭐⭐⭐⭐⭐ | GPS tracking, seat availability |
| **Clean Architecture** | ⭐⭐⭐⭐⭐ | Clear domains: Route, Trip, Booking |
| **Event-driven** | ⭐⭐⭐⭐⭐ | Trip status events, booking events |

---

## 🏨 ĐỀ TÀI 4: HOTEL BOOKING SYSTEM
### *Nền tảng đặt phòng khách sạn trực tuyến*

### 🔍 Tham khảo trên thị trường
- **Booking.com** (booking.com) - OTA lớn nhất thế giới
- **Agoda** (agoda.com) - OTA phổ biến châu Á
- **Traveloka** (traveloka.com) - Super app du lịch Đông Nam Á

### 🎯 Bài toán thực tế
Khách du lịch cần tìm và đặt phòng khách sạn phù hợp ngân sách, vị trí, tiện nghi. Khách sạn cần quản lý phòng, giá, và tối ưu công suất.

### 🔄 WORKFLOW NGHIỆP VỤ CHÍNH

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ TÌM PHÒNG   │ → │  CHỌN PHÒNG │ → │ THANH TOÁN  │ → │  CHECK-IN   │ → │  CHECK-OUT  │
│             │    │             │    │             │    │             │    │             │
│ - Địa điểm  │    │ - Room type │    │ - Pay now   │    │ - Verify    │    │ - Đánh giá  │
│ - Ngày      │    │ - Amenities │    │ - Pay later │    │ - Key card  │    │ - Invoice   │
│ - Khách     │    │ - Policies  │    │ - Confirm   │    │ - Welcome   │    │ - Loyalty   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

**Chi tiết trạng thái booking:**
1. `PENDING` - Chờ thanh toán/xác nhận
2. `CONFIRMED` - Đã xác nhận
3. `CHECKED_IN` - Đã nhận phòng
4. `CHECKED_OUT` - Đã trả phòng
5. `CANCELLED` - Đã hủy
6. `NO_SHOW` - Không đến
7. `REFUNDED` - Đã hoàn tiền

### 👥 CÁC VAI TRÒ TRONG HỆ THỐNG

| Vai trò | Mô tả | Chức năng chính |
|---------|-------|-----------------|
| **Guest** | Khách hàng | Tìm phòng, đặt phòng, review |
| **Hotel** | Khách sạn | Quản lý phòng, giá, booking |
| **Receptionist** | Lễ tân | Check-in/out, hỗ trợ khách |
| **Admin** | Quản trị platform | Quản lý hotels, users, báo cáo |

### 📝 CHỨC NĂNG THEO MỨC ĐỘ

#### 🔴 HIGH (MVP - Bắt buộc)

**Guest Web:**
- [ ] Đăng ký/Đăng nhập
- [ ] Tìm kiếm (địa điểm, ngày check-in/out, số khách)
- [ ] Filter (giá, sao, tiện nghi, loại phòng)
- [ ] Sort (giá, rating, khoảng cách)
- [ ] Xem chi tiết khách sạn (ảnh, mô tả, tiện nghi, policies)
- [ ] Xem các loại phòng và giá
- [ ] Chọn phòng và số lượng
- [ ] Điền thông tin khách
- [ ] Thanh toán (full/deposit)
- [ ] Nhận confirmation email
- [ ] Xem và quản lý bookings
- [ ] Hủy booking (theo policy)
- [ ] Đánh giá sau khi checkout

**Hotel Portal:**
- [ ] Đăng ký khách sạn (pending approval)
- [ ] Quản lý thông tin khách sạn
- [ ] Upload photos và virtual tour
- [ ] Quản lý loại phòng (room types)
- [ ] Quản lý inventory (số phòng available)
- [ ] Thiết lập giá (base price, seasonal)
- [ ] Quản lý policies (cancellation, check-in time)
- [ ] Xem và manage bookings
- [ ] Calendar view availability

**Receptionist Portal:**
- [ ] Dashboard today's arrivals/departures
- [ ] Check-in process (verify guest, assign room)
- [ ] Check-out process (payment, invoice)
- [ ] Walk-in booking
- [ ] Room status board
- [ ] Guest requests management

**Admin Dashboard:**
- [ ] Platform dashboard
- [ ] Quản lý hotels (approve, suspend)
- [ ] Quản lý guests
- [ ] Quản lý destinations (cities, areas)
- [ ] Commission management
- [ ] Reports và analytics

#### 🟡 MEDIUM (Nâng cao)

**Guest Web:**
- [ ] Map view với hotels
- [ ] Compare hotels side by side
- [ ] Wishlist/Favorites
- [ ] Price alerts
- [ ] Loyalty program
- [ ] Group booking
- [ ] Special requests (late check-in, room preferences)
- [ ] Booking modification
- [ ] Multi-room booking
- [ ] Package deals (room + activities)
- [ ] Gợi ý khách sạn phù hợp (AI)
- [ ] Chatbot hỗ trợ (AI)
- [ ] Price prediction - best time to book (AI)

**Hotel Portal:**
- [ ] Dynamic pricing engine (AI)
- [ ] Channel manager (sync OTAs)
- [ ] Revenue management dashboard
- [ ] Competitor pricing analysis
- [ ] Demand forecasting (AI)
- [ ] Automated pricing rules
- [ ] Promotion management
- [ ] Guest communication (pre-arrival emails)
- [ ] Housekeeping management
- [ ] Maintenance requests

**Receptionist Portal:**
- [ ] Upselling suggestions (AI)
- [ ] Guest profile và preferences
- [ ] Multi-language support
- [ ] Payment processing
- [ ] Group check-in
- [ ] Express check-out

**Admin Dashboard:**
- [ ] Market analysis
- [ ] Price monitoring
- [ ] Customer segmentation (AI)
- [ ] Fraud detection (AI)
- [ ] API management for partners
- [ ] Marketing campaigns

#### 🟢 LOW (Mở rộng)

- [ ] Virtual room tours (360°)
- [ ] Voice search (AI)
- [ ] Instant booking chat (AI)
- [ ] Smart room controls (IoT)
- [ ] Flight + Hotel packages
- [ ] Car rental integration
- [ ] Activities booking
- [ ] Travel guides
- [ ] Corporate booking portal
- [ ] Review response automation (AI)
- [ ] Sentiment analysis của reviews (AI)

### 🖥️ GỢI Ý MÀN HÌNH FRONTEND

#### Guest Web App
```
├── Home Page
│   ├── Search widget (destination, dates, guests, rooms)
│   ├── Popular destinations
│   ├── Featured hotels
│   ├── Deals & promotions
│   └── Trust badges
├── Search Results
│   ├── Map toggle view
│   ├── Filters sidebar
│   ├── Sort options
│   ├── Hotel cards (image, name, rating, price, amenities)
│   └── Pagination/Infinite scroll
├── Hotel Detail
│   ├── Photo gallery (lightbox)
│   ├── Hotel info (location, description, amenities)
│   ├── Room types list
│   ├── Room detail modal (photos, amenities, policies)
│   ├── Reviews section
│   └── Location map
├── Booking Form
│   ├── Selected room summary
│   ├── Guest details form
│   ├── Special requests
│   ├── Price breakdown
│   └── Payment section
├── Confirmation Page
│   ├── Booking confirmed message
│   ├── Booking details
│   ├── Hotel contact info
│   ├── Check-in instructions
│   └── Add to calendar
├── My Bookings
│   ├── Upcoming stays
│   ├── Past stays
│   ├── Cancelled bookings
│   └── Booking actions (modify, cancel)
└── Profile
    ├── Personal details
    ├── Preferences
    ├── Saved payment methods
    ├── Loyalty status
    └── Wishlist
```

#### Hotel Portal
```
├── Dashboard
│   ├── Today's overview (arrivals, departures, occupancy)
│   ├── Revenue snapshot
│   ├── Pending bookings
│   └── Recent reviews
├── Property
│   ├── Basic info
│   ├── Photos management
│   ├── Amenities
│   ├── Policies
│   └── Location settings
├── Rooms
│   ├── Room types list
│   ├── Room type details (photos, amenities, max guests)
│   └── Inventory management
├── Rates & Availability
│   ├── Calendar view
│   ├── Rate plans
│   ├── Bulk update tools
│   └── Restrictions
├── Bookings
│   ├── All bookings list
│   ├── Today's arrivals
│   ├── Pending confirmations
│   └── Cancellations
├── Promotions
│   ├── Active promotions
│   ├── Create promotion
│   └── Performance tracking
├── Reviews
│   ├── All reviews
│   ├── Pending responses
│   └── Rating analytics
├── Reports
│   ├── Revenue reports
│   ├── Occupancy reports
│   ├── Source reports
│   └── Guest reports
└── Settings
    ├── Account settings
    ├── Staff accounts
    ├── Notifications
    └── Integrations
```

#### Admin Dashboard
```
├── Dashboard
│   ├── Platform KPIs
│   ├── Booking trends
│   ├── Top destinations
│   └── New registrations
├── Hotels
│   ├── Pending approvals
│   ├── Active hotels
│   ├── Suspended hotels
│   └── Hotel detail & performance
├── Destinations
│   ├── Countries/Cities
│   ├── Popular areas
│   ├── Attractions
│   └── SEO content
├── Users
│   ├── Guests
│   ├── Hotel accounts
│   └── Admin users
├── Finance
│   ├── Transactions
│   ├── Commission reports
│   ├── Payouts to hotels
│   └── Refunds
├── Marketing
│   ├── Campaigns
│   ├── Email templates
│   ├── Promotions
│   └── Partnerships
├── Reports
│   ├── Booking reports
│   ├── Revenue reports
│   ├── Market reports
│   └── Custom reports
└── Settings
    ├── Platform config
    ├── Payment gateways
    ├── Commission rates
    └── Policies
```

### 🤖 TÍNH NĂNG AI CÓ THỂ TÍCH HỢP

| Tính năng | Công nghệ | Mô tả |
|-----------|-----------|-------|
| Price Prediction | Time-series + ML | Gợi ý thời điểm đặt tốt nhất |
| Personalized Recommendations | Collaborative Filtering | Gợi ý hotels phù hợp |
| Dynamic Pricing | RL + Demand Forecasting | Tối ưu giá phòng |
| Review Sentiment | NLP Sentiment Analysis | Phân tích reviews |
| Chatbot | LLM + RAG | Hỗ trợ tìm và đặt phòng |
| Image Recognition | Computer Vision | Auto-tag photos |
| Demand Forecasting | Time-series | Dự báo occupancy |
| Fraud Detection | Anomaly Detection | Phát hiện booking fraud |

### ✅ VÌ SAO PHÙ HỢP CHO SINH VIÊN KTPM

| Tiêu chí | Đánh giá | Giải thích |
|----------|----------|------------|
| **Dễ làm MVP** | ⭐⭐⭐⭐ | Workflow chuẩn, nhiều reference |
| **Dễ mở rộng** | ⭐⭐⭐⭐⭐ | Channel manager, AI pricing, packages |
| **Dễ trình bày** | ⭐⭐⭐⭐⭐ | Booking.com ai cũng biết |
| **Multi-role** | ⭐⭐⭐⭐⭐ | 4 roles với business logic phức tạp |
| **Real-time** | ⭐⭐⭐⭐ | Availability updates, booking conflicts |
| **Clean Architecture** | ⭐⭐⭐⭐⭐ | Rich domain model |
| **Event-driven** | ⭐⭐⭐⭐ | Booking lifecycle events |

---

## 🔧 ĐỀ TÀI 5: HOME SERVICES MARKETPLACE
### *Nền tảng kết nối dịch vụ tại nhà*

### 🔍 Tham khảo trên thị trường
- **bTaskee** (btaskee.com) - Dịch vụ dọn dẹp, giúp việc nhà
- **Be** (be.com.vn) - Super app có BeClean, BeRepair
- **TaskRabbit** (taskrabbit.com) - Home services marketplace quốc tế

### 🎯 Bài toán thực tế
Người dùng cần các dịch vụ tại nhà (dọn dẹp, sửa chữa, lắp đặt) nhưng khó tìm người tin cậy. Thợ/người cung cấp dịch vụ cần kênh tìm khách hàng. Platform kết nối và đảm bảo chất lượng.

### 🔄 WORKFLOW NGHIỆP VỤ CHÍNH

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ ĐẶT DỊCH VỤ │ → │  MATCHING   │ → │  THỰC HIỆN  │ → │ THANH TOÁN  │ → │  ĐÁNH GIÁ   │
│             │    │             │    │             │    │             │    │             │
│ - Chọn DV   │    │ - Auto/     │    │ - Check-in  │    │ - In-app    │    │ - Rating    │
│ - Địa chỉ   │    │   Manual    │    │ - Làm việc  │    │ - Cash      │    │ - Review    │
│ - Thời gian │    │   assign    │    │ - Check-out │    │ - Tips      │    │ - Report    │
│ - Mô tả     │    │ - Confirm   │    │ - Photos    │    │ - Invoice   │    │             │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

**Chi tiết trạng thái booking:**
1. `PENDING` - Chờ matching/xác nhận
2. `MATCHED` - Đã match với provider
3. `PROVIDER_CONFIRMED` - Provider đã xác nhận
4. `IN_PROGRESS` - Provider đã check-in, đang làm việc
5. `COMPLETED` - Hoàn thành công việc
6. `PAID` - Đã thanh toán
7. `CANCELLED` - Đã hủy
8. `DISPUTED` - Có tranh chấp

### 👥 CÁC VAI TRÒ TRONG HỆ THỐNG

| Vai trò | Mô tả | Chức năng chính |
|---------|-------|-----------------|
| **Customer** | Người đặt dịch vụ | Đặt dịch vụ, theo dõi, đánh giá |
| **Service Provider** | Thợ/Người cung cấp | Nhận việc, thực hiện, thu tiền |
| **Admin** | Quản trị platform | Quản lý users, services, disputes |

### 📝 CHỨC NĂNG THEO MỨC ĐỘ

#### 🔴 HIGH (MVP - Bắt buộc)

**Customer Web:**
- [ ] Đăng ký/Đăng nhập
- [ ] Xem danh mục dịch vụ (Dọn dẹp, Sửa điện, Sửa nước, AC...)
- [ ] Chọn dịch vụ cụ thể
- [ ] Nhập địa chỉ và thời gian mong muốn
- [ ] Mô tả chi tiết yêu cầu (text + ảnh)
- [ ] Xem giá ước tính
- [ ] Đặt dịch vụ
- [ ] Theo dõi trạng thái booking
- [ ] Chat với provider
- [ ] Xác nhận hoàn thành
- [ ] Thanh toán (COD hoặc online)
- [ ] Đánh giá và review
- [ ] Xem lịch sử bookings

**Provider Web:**
- [ ] Đăng ký làm provider (pending verification)
- [ ] Tạo profile (skills, kinh nghiệm, portfolio)
- [ ] Thiết lập dịch vụ cung cấp và giá
- [ ] Thiết lập vùng làm việc
- [ ] Thiết lập lịch available
- [ ] Nhận và xem chi tiết booking requests
- [ ] Accept/Reject bookings
- [ ] Check-in khi đến nơi
- [ ] Upload ảnh before/after
- [ ] Check-out và ghi nhận công việc
- [ ] Xem earnings và lịch sử

**Admin Dashboard:**
- [ ] Dashboard tổng quan
- [ ] Quản lý service categories
- [ ] Quản lý customers
- [ ] Quản lý providers (verify, approve, suspend)
- [ ] Xem tất cả bookings
- [ ] Xử lý disputes và complaints
- [ ] Báo cáo doanh thu platform

#### 🟡 MEDIUM (Nâng cao)

**Customer Web:**
- [ ] Lưu địa chỉ yêu thích
- [ ] Yêu thích provider
- [ ] Đặt lại với provider cũ
- [ ] Subscription services (dọn dẹp định kỳ)
- [ ] Vouchers và promotions
- [ ] Chia sẻ referral code
- [ ] Theo dõi provider đang đến (live tracking)
- [ ] Multiple payment methods
- [ ] Tích điểm thưởng
- [ ] Gợi ý provider phù hợp (AI)
- [ ] Price estimation từ ảnh (AI)

**Provider Web:**
- [ ] Calendar sync (Google Calendar)
- [ ] Auto-accept rules
- [ ] Earnings analytics
- [ ] Instant payout
- [ ] Badge và certifications
- [ ] Quản lý team (cho agencies)
- [ ] Route optimization khi nhiều jobs (AI)
- [ ] Dynamic pricing suggestions (AI)

**Admin Dashboard:**
- [ ] Provider verification workflow
- [ ] Background check integration
- [ ] Quality monitoring (reviews analysis)
- [ ] Fraud detection (AI)
- [ ] Demand forecasting (AI)
- [ ] Marketing campaigns
- [ ] Customer segmentation (AI)
- [ ] Provider performance analytics

#### 🟢 LOW (Mở rộng)

- [ ] Chatbot để mô tả vấn đề (AI)
- [ ] Image recognition để detect issues (AI)
- [ ] Video call consultation
- [ ] Insurance integration
- [ ] B2B services (offices, buildings)
- [ ] Multi-language support
- [ ] Provider training platform
- [ ] Equipment rental
- [ ] Materials marketplace
- [ ] Smart home integration

### 🖥️ GỢI Ý MÀN HÌNH FRONTEND

#### Customer Web App
```
├── Home Page
│   ├── Service categories grid
│   ├── How it works
│   ├── Featured providers
│   ├── Promotions
│   └── Trust & safety info
├── Service Selection
│   ├── Category header
│   ├── Sub-services list
│   ├── Service detail modal
│   └── Add to booking
├── Booking Form
│   ├── Selected services
│   ├── Address input (with map)
│   ├── Date & time picker
│   ├── Problem description
│   ├── Photo upload
│   └── Special instructions
├── Price & Confirmation
│   ├── Price breakdown
│   ├── Apply voucher
│   ├── Payment method
│   └── Confirm booking
├── Booking Tracking
│   ├── Status timeline
│   ├── Provider info (after matched)
│   ├── Live location (when en route)
│   ├── Chat with provider
│   └── Actions (cancel, reschedule)
├── Job Completion
│   ├── Before/After photos
│   ├── Work summary
│   ├── Final price
│   ├── Payment
│   └── Rating form
├── My Bookings
│   ├── Upcoming
│   ├── In Progress
│   ├── Completed
│   └── Cancelled
└── Profile
    ├── Personal info
    ├── Saved addresses
    ├── Favorite providers
    ├── Payment methods
    └── Points & rewards
```

#### Provider Web App
```
├── Dashboard
│   ├── Today's schedule
│   ├── Earnings today/week/month
│   ├── New booking requests
│   └── Performance metrics
├── My Profile
│   ├── Basic info
│   ├── Services & pricing
│   ├── Work area (map)
│   ├── Portfolio (photos)
│   └── Certifications
├── Schedule
│   ├── Calendar view
│   ├── Available slots
│   ├── Booked jobs
│   └── Block time off
├── Job Requests
│   ├── New requests
│   ├── Request detail
│   ├── Accept/Decline
│   └── Filters
├── Active Jobs
│   ├── Today's jobs list
│   ├── Job detail
│   ├── Check-in/Check-out
│   ├── Upload photos
│   └── Chat with customer
├── Earnings
│   ├── Earnings summary
│   ├── Transaction history
│   ├── Pending payouts
│   └── Request payout
├── Reviews
│   ├── All reviews
│   ├── Rating breakdown
│   └── Respond to reviews
└── Settings
    ├── Notification preferences
    ├── Bank account
    └── Account settings
```

#### Admin Dashboard
```
├── Dashboard
│   ├── KPIs (GMV, bookings, users)
│   ├── Booking trends
│   ├── Category performance
│   └── Provider utilization
├── Services
│   ├── Categories management
│   ├── Sub-services
│   ├── Pricing guidelines
│   └── Service analytics
├── Customers
│   ├── Customer list
│   ├── Customer detail
│   ├── Booking history
│   └── Communication logs
├── Providers
│   ├── Pending verifications
│   ├── Active providers
│   ├── Provider detail & performance
│   ├── Verification documents
│   └── Payout management
├── Bookings
│   ├── All bookings
│   ├── Active bookings
│   ├── Disputed bookings
│   └── Booking detail
├── Disputes
│   ├── Open cases
│   ├── Case detail
│   ├── Resolution workflow
│   └── Refund processing
├── Promotions
│   ├── Active promotions
│   ├── Create promotion
│   ├── Referral program
│   └── Analytics
├── Reports
│   ├── Revenue reports
│   ├── Provider reports
│   ├── Service reports
│   └── Custom reports
└── Settings
    ├── Platform configuration
    ├── Commission rates
    ├── Verification requirements
    └── Email/SMS templates
```

### 🤖 TÍNH NĂNG AI CÓ THỂ TÍCH HỢP

| Tính năng | Công nghệ | Mô tả |
|-----------|-----------|-------|
| Smart Matching | ML Ranking | Match provider phù hợp nhất |
| Price Estimation | Computer Vision + NLP | Ước giá từ ảnh/mô tả |
| Demand Prediction | Time-series | Dự báo nhu cầu theo khu vực |
| Fraud Detection | Anomaly Detection | Phát hiện fake bookings/reviews |
| Chatbot | NLP + LLM | Hỗ trợ mô tả vấn đề |
| Route Optimization | Graph Algorithms | Tối ưu lộ trình cho provider |
| Quality Prediction | ML Classification | Dự đoán chất lượng dịch vụ |
| Review Analysis | Sentiment Analysis | Phân tích feedback |

### ✅ VÌ SAO PHÙ HỢP CHO SINH VIÊN KTPM

| Tiêu chí | Đánh giá | Giải thích |
|----------|----------|------------|
| **Dễ làm MVP** | ⭐⭐⭐⭐ | Workflow rõ, có thể đơn giản hóa matching |
| **Dễ mở rộng** | ⭐⭐⭐⭐⭐ | Thêm services, AI matching, subscription |
| **Dễ trình bày** | ⭐⭐⭐⭐⭐ | bTaskee/Grab services phổ biến |
| **Multi-role** | ⭐⭐⭐⭐ | 3 roles với business logic riêng |
| **Real-time** | ⭐⭐⭐⭐⭐ | Location tracking, status updates |
| **Clean Architecture** | ⭐⭐⭐⭐⭐ | Service-oriented design tự nhiên |
| **Event-driven** | ⭐⭐⭐⭐⭐ | Booking lifecycle, notifications |

---

## 🏥 ĐỀ TÀI 6: MEDICAL APPOINTMENT SYSTEM
### *Hệ thống đặt lịch khám bệnh trực tuyến*

### 🔍 Tham khảo trên thị trường
- **BookingCare** (bookingcare.vn) - Đặt lịch khám lớn nhất VN
- **Medpro** (medpro.vn) - Đặt lịch khám bệnh viện
- **Doctolib** (doctolib.fr) - Medical booking platform châu Âu

### 🎯 Bài toán thực tế
Bệnh nhân muốn đặt lịch khám với bác sĩ phù hợp, tránh chờ đợi lâu. Phòng khám/bệnh viện cần quản lý lịch hẹn hiệu quả. Platform kết nối và số hóa quy trình.

### 🔄 WORKFLOW NGHIỆP VỤ CHÍNH

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  ĐẶT LỊCH   │ → │  XÁC NHẬN   │ → │    KHÁM     │ → │   KÊ ĐƠN    │ → │  THANH TOÁN │
│             │    │             │    │             │    │             │    │             │
│ - Chọn BS   │    │ - Clinic    │    │ - Check-in  │    │ - Diagnosis │    │ - Phí khám  │
│ - Chọn slot │    │   confirm   │    │ - Waiting   │    │ - Đơn thuốc │    │ - Thuốc     │
│ - Mô tả TC  │    │ - Reminder  │    │ - Consult   │    │ - Xét nghiệm│    │ - Đánh giá  │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

**Chi tiết trạng thái appointment:**
1. `PENDING` - Chờ xác nhận từ phòng khám
2. `CONFIRMED` - Đã xác nhận
3. `CHECKED_IN` - Đã đến phòng khám
4. `IN_CONSULTATION` - Đang khám
5. `COMPLETED` - Hoàn thành khám
6. `CANCELLED` - Đã hủy
7. `NO_SHOW` - Không đến
8. `RESCHEDULED` - Đã đổi lịch

### 👥 CÁC VAI TRÒ TRONG HỆ THỐNG

| Vai trò | Mô tả | Chức năng chính |
|---------|-------|-----------------|
| **Patient** | Bệnh nhân | Đặt lịch, xem hồ sơ, theo dõi |
| **Doctor** | Bác sĩ | Quản lý lịch, khám, kê đơn |
| **Clinic Staff** | Nhân viên phòng khám | Check-in, quản lý queue |
| **Clinic Admin** | Quản lý phòng khám | Quản lý BS, services, báo cáo |
| **Platform Admin** | Quản trị hệ thống | Quản lý clinics, users |

### 📝 CHỨC NĂNG THEO MỨC ĐỘ

#### 🔴 HIGH (MVP - Bắt buộc)

**Patient Web:**
- [ ] Đăng ký/Đăng nhập
- [ ] Tìm kiếm bác sĩ (chuyên khoa, khu vực, tên)
- [ ] Xem profile bác sĩ (học vấn, kinh nghiệm, reviews)
- [ ] Xem lịch available của bác sĩ
- [ ] Chọn slot và đặt lịch
- [ ] Mô tả triệu chứng
- [ ] Upload kết quả xét nghiệm cũ (nếu có)
- [ ] Nhận email/SMS xác nhận
- [ ] Xem và quản lý appointments
- [ ] Hủy/đổi lịch hẹn
- [ ] Nhận reminder trước hẹn
- [ ] Đánh giá sau khám
- [ ] Xem lịch sử khám và đơn thuốc

**Doctor Portal:**
- [ ] Đăng nhập
- [ ] Xem lịch hẹn của mình
- [ ] Xem chi tiết appointment (patient info, symptoms)
- [ ] Bắt đầu consultation
- [ ] Ghi notes khám
- [ ] Kê đơn thuốc (thuốc, liều lượng, cách dùng)
- [ ] Chỉ định xét nghiệm
- [ ] Hoàn tất và tạo medical record
- [ ] Quản lý lịch làm việc

**Clinic Staff Portal:**
- [ ] Xem danh sách hẹn hôm nay
- [ ] Check-in bệnh nhân
- [ ] Quản lý waiting queue
- [ ] Gọi số thứ tự
- [ ] Xử lý walk-in patients

**Clinic Admin Portal:**
- [ ] Quản lý doctors (CRUD, schedules)
- [ ] Quản lý services và giá
- [ ] Quản lý phòng khám
- [ ] Xem báo cáo appointments
- [ ] Quản lý staff accounts

**Platform Admin Dashboard:**
- [ ] Dashboard tổng quan
- [ ] Quản lý clinics (approve, suspend)
- [ ] Quản lý specialties
- [ ] Quản lý patients
- [ ] Reports và analytics

#### 🟡 MEDIUM (Nâng cao)

**Patient Web:**
- [ ] Video consultation (telemedicine)
- [ ] Chat với bác sĩ trước/sau khám
- [ ] Family members management
- [ ] Insurance integration
- [ ] Health records timeline
- [ ] Medication reminders
- [ ] Find nearest pharmacy
- [ ] Second opinion requests
- [ ] Doctor recommendations (AI)
- [ ] Symptom checker (AI)
- [ ] Health insights từ records (AI)

**Doctor Portal:**
- [ ] Patient history dashboard
- [ ] Drug interaction checker (AI)
- [ ] Voice-to-text for notes (AI)
- [ ] Template prescriptions
- [ ] Referral to specialists
- [ ] Lab results integration
- [ ] Revenue dashboard
- [ ] Patient follow-up reminders

**Clinic Admin Portal:**
- [ ] Advanced scheduling (recurring, multi-location)
- [ ] Revenue analytics
- [ ] Patient demographics
- [ ] Marketing campaigns
- [ ] Integration với hospital systems
- [ ] Demand forecasting (AI)
- [ ] Wait time prediction (AI)

**Platform Admin:**
- [ ] Doctor verification workflow
- [ ] Quality monitoring
- [ ] Fraud detection (AI)
- [ ] Patient satisfaction analytics
- [ ] Partner insurance management

#### 🟢 LOW (Mở rộng)

- [ ] AI health assistant chatbot
- [ ] Wearable data integration
- [ ] Mental health support
- [ ] Chronic disease management
- [ ] Medicine delivery integration
- [ ] Lab booking integration
- [ ] Health insurance claims
- [ ] Corporate health programs
- [ ] Multi-language support
- [ ] Accessibility features

### 🖥️ GỢI Ý MÀN HÌNH FRONTEND

#### Patient Web App
```
├── Home Page
│   ├── Search widget (specialty, symptom, doctor)
│   ├── Popular specialties
│   ├── Top-rated doctors
│   ├── How it works
│   └── Health articles
├── Doctor Search
│   ├── Filters (specialty, location, gender, price)
│   ├── Sort (rating, experience, price)
│   └── Doctor cards
├── Doctor Profile
│   ├── Basic info (photo, name, specialty)
│   ├── Education & experience
│   ├── Services & prices
│   ├── Reviews
│   └── Available slots calendar
├── Booking Form
│   ├── Selected slot
│   ├── Patient info
│   ├── Symptoms description
│   ├── Medical history upload
│   └── Confirm booking
├── Video Consultation
│   ├── Video call interface
│   ├── Chat panel
│   ├── Share screen/files
│   └── End call
├── My Appointments
│   ├── Upcoming
│   ├── Past
│   ├── Cancelled
│   └── Appointment detail
├── Medical Records
│   ├── Visits timeline
│   ├── Prescriptions
│   ├── Lab results
│   └── Documents
└── Profile
    ├── Personal info
    ├── Health profile
    ├── Family members
    ├── Insurance info
    └── Settings
```

#### Doctor Portal
```
├── Dashboard
│   ├── Today's schedule
│   ├── Upcoming appointments
│   ├── Pending confirmations
│   └── Recent reviews
├── Appointments
│   ├── Calendar view
│   ├── List view
│   ├── Appointment detail
│   └── Patient history
├── Consultation
│   ├── Patient summary
│   ├── Symptoms review
│   ├── Examination notes
│   ├── Diagnosis
│   ├── Prescription builder
│   └── Lab orders
├── Patients
│   ├── Patient list
│   ├── Patient profile
│   ├── Medical history
│   └── Communication
├── Schedule
│   ├── Working hours
│   ├── Time off
│   ├── Recurring slots
│   └── Multi-clinic schedule
├── Earnings
│   ├── Revenue summary
│   ├── Transactions
│   └── Payouts
└── Settings
    ├── Profile
    ├── Notification preferences
    └── Account
```

#### Admin Dashboard
```
├── Dashboard
│   ├── Platform metrics
│   ├── Booking trends
│   ├── Top clinics
│   └── Patient satisfaction
├── Clinics
│   ├── Pending approvals
│   ├── Active clinics
│   ├── Clinic detail
│   └── Performance comparison
├── Doctors
│   ├── Doctor directory
│   ├── Verification status
│   ├── Performance metrics
│   └── Complaints
├── Specialties
│   ├── Specialty list
│   ├── Add/Edit specialty
│   └── Doctor mapping
├── Patients
│   ├── Patient list
│   ├── Patient detail
│   └── Support tickets
├── Reports
│   ├── Booking reports
│   ├── Revenue reports
│   ├── Satisfaction reports
│   └── Custom reports
└── Settings
    ├── Platform configuration
    ├── Fee structure
    ├── Email templates
    └── Integrations
```

### 🤖 TÍNH NĂNG AI CÓ THỂ TÍCH HỢP

| Tính năng | Công nghệ | Mô tả |
|-----------|-----------|-------|
| Symptom Checker | NLP + Medical KB | Gợi ý bác sĩ phù hợp từ triệu chứng |
| Doctor Matching | ML Ranking | Match bác sĩ theo nhu cầu |
| Drug Interaction | Rule Engine + ML | Cảnh báo tương tác thuốc |
| Voice Transcription | Speech-to-Text | Ghi notes tự động |
| Wait Time Prediction | ML Regression | Dự đoán thời gian chờ |
| Health Insights | Data Analytics | Phân tích trends sức khỏe |
| Chatbot | LLM + Medical RAG | Hỗ trợ tư vấn ban đầu |
| No-show Prediction | Classification | Dự đoán patient không đến |

### ✅ VÌ SAO PHÙ HỢP CHO SINH VIÊN KTPM

| Tiêu chí | Đánh giá | Giải thích |
|----------|----------|------------|
| **Dễ làm MVP** | ⭐⭐⭐⭐ | Workflow đặt hẹn chuẩn |
| **Dễ mở rộng** | ⭐⭐⭐⭐⭐ | Telemedicine, AI, insurance |
| **Dễ trình bày** | ⭐⭐⭐⭐⭐ | Healthcare là trending topic |
| **Multi-role** | ⭐⭐⭐⭐⭐ | 5 roles với domain phức tạp |
| **Real-time** | ⭐⭐⭐⭐ | Queue management, video call |
| **Clean Architecture** | ⭐⭐⭐⭐⭐ | Rich healthcare domain |
| **Event-driven** | ⭐⭐⭐⭐ | Appointment lifecycle |

---

## 👕 ĐỀ TÀI 7: LAUNDRY SERVICE PLATFORM
### *Nền tảng đặt dịch vụ giặt là*

### 🔍 Tham khảo trên thị trường
- **Laundro** (laundro.vn) - Giặt là online
- **WashOS** - Laundry management system
- **Laundrapp** (laundrapp.com) - UK laundry service

### 🎯 Bài toán thực tế
Người bận rộn cần dịch vụ giặt là tiện lợi, giao nhận tận nơi. Tiệm giặt cần quản lý đơn hàng, theo dõi quy trình. Platform kết nối và tối ưu logistics.

### 🔄 WORKFLOW NGHIỆP VỤ CHÍNH

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  ĐẶT GIẶT   │ → │   THU GOM   │ → │    GIẶT     │ → │  GIAO TRẢ   │ → │  HOÀN TẤT   │
│             │    │             │    │             │    │             │    │             │
│ - Loại đồ   │    │ - Pickup    │    │ - Check-in  │    │ - Delivery  │    │ - Nhận đồ   │
│ - Dịch vụ   │    │   scheduled │    │ - Processing│    │   scheduled │    │ - Đánh giá  │
│ - Địa chỉ   │    │ - Photos    │    │ - QC check  │    │ - Tracking  │    │ - Payment   │
│ - Thời gian │    │ - Confirm   │    │ - Packing   │    │ - Handover  │    │             │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

**Chi tiết trạng thái order:**
1. `PENDING` - Đơn mới, chờ xác nhận
2. `CONFIRMED` - Đã xác nhận pickup
3. `PICKED_UP` - Đã thu gom
4. `RECEIVED` - Tiệm đã nhận đồ
5. `PROCESSING` - Đang giặt/là
6. `QUALITY_CHECK` - Kiểm tra chất lượng
7. `READY` - Sẵn sàng giao
8. `OUT_FOR_DELIVERY` - Đang giao
9. `DELIVERED` - Đã giao
10. `CANCELLED` - Đã hủy

### 👥 CÁC VAI TRÒ TRONG HỆ THỐNG

| Vai trò | Mô tả | Chức năng chính |
|---------|-------|-----------------|
| **Customer** | Khách hàng | Đặt giặt, theo dõi, thanh toán |
| **Laundry Shop** | Tiệm giặt | Nhận đơn, xử lý, cập nhật |
| **Driver** | Người giao nhận | Pickup, delivery |
| **Admin** | Quản trị hệ thống | Quản lý shops, orders, drivers |

### 📝 CHỨC NĂNG THEO MỨC ĐỘ

#### 🔴 HIGH (MVP - Bắt buộc)

**Customer Web:**
- [ ] Đăng ký/Đăng nhập
- [ ] Chọn loại dịch vụ (Giặt thường, Giặt hấp, Là/Ủi, Giặt khô)
- [ ] Chọn loại đồ (Áo, Quần, Váy, Áo khoác, Chăn ga...)
- [ ] Nhập số lượng hoặc estimate weight
- [ ] Chọn địa chỉ và thời gian pickup
- [ ] Chọn thời gian delivery mong muốn
- [ ] Ghi chú đặc biệt (vết bẩn, yêu cầu riêng)
- [ ] Xem giá ước tính
- [ ] Đặt đơn
- [ ] Theo dõi trạng thái đơn hàng
- [ ] Xem lịch sử đơn
- [ ] Thanh toán (COD/Online)
- [ ] Đánh giá sau khi nhận đồ

**Laundry Shop Portal:**
- [ ] Đăng ký shop (pending approval)
- [ ] Quản lý dịch vụ và giá
- [ ] Quản lý capacity (số đơn/ngày)
- [ ] Nhận và xác nhận đơn hàng
- [ ] Cập nhật trạng thái xử lý
- [ ] Check-in items khi nhận (photos, count)
- [ ] Ghi nhận issues (vết bẩn không sạch, hư hỏng)
- [ ] Mark ready for delivery
- [ ] Xem doanh thu và báo cáo

**Driver App:**
- [ ] Đăng nhập
- [ ] Xem danh sách pickup/delivery tasks
- [ ] Navigate đến địa chỉ
- [ ] Confirm pickup với photos
- [ ] Handover items tại shop
- [ ] Pickup from shop
- [ ] Confirm delivery
- [ ] Earnings tracking

**Admin Dashboard:**
- [ ] Dashboard tổng quan
- [ ] Quản lý laundry shops
- [ ] Quản lý drivers
- [ ] Quản lý customers
- [ ] Xem all orders
- [ ] Xử lý disputes
- [ ] Báo cáo doanh thu

#### 🟡 MEDIUM (Nâng cao)

**Customer Web:**
- [ ] Subscription plans (weekly pickup)
- [ ] Express service (cùng ngày)
- [ ] Price calculator chi tiết
- [ ] Favorite items (đồ giặt thường xuyên)
- [ ] Multiple addresses
- [ ] Vouchers và promotions
- [ ] Loyalty points
- [ ] Real-time tracking on map
- [ ] Chat support
- [ ] Gợi ý dịch vụ phù hợp (AI)
- [ ] Stain detection từ ảnh (AI)

**Laundry Shop Portal:**
- [ ] Order queue management
- [ ] Staff task assignment
- [ ] Inventory tracking (detergent, supplies)
- [ ] Machine scheduling
- [ ] Batch processing optimization (AI)
- [ ] Quality control checklist
- [ ] Customer preferences history
- [ ] Revenue analytics
- [ ] Demand forecasting (AI)

**Driver App:**
- [ ] Route optimization (AI)
- [ ] Batch pickups/deliveries
- [ ] Earnings breakdown
- [ ] Availability schedule
- [ ] Customer ratings

**Admin Dashboard:**
- [ ] Coverage area management
- [ ] Driver assignment rules
- [ ] Pricing configuration
- [ ] Promotion campaigns
- [ ] Customer segmentation (AI)
- [ ] Fraud detection (AI)
- [ ] Partner API management

#### 🟢 LOW (Mở rộng)

- [ ] B2B services (hotels, gyms)
- [ ] Locker pickup/delivery
- [ ] Eco-friendly options
- [ ] Garment repair services
- [ ] Shoe cleaning
- [ ] Carpet/curtain cleaning
- [ ] Mobile app
- [ ] Multi-language support
- [ ] Carbon footprint tracker

### 🖥️ GỢI Ý MÀN HÌNH FRONTEND

#### Customer Web App
```
├── Home Page
│   ├── Service selection cards
│   ├── How it works
│   ├── Pricing overview
│   ├── Promotions
│   └── Testimonials
├── Order Creation
│   ├── Service type selection
│   ├── Items selection (with quantities)
│   ├── Special instructions
│   ├── Photo upload
│   └── Price estimate
├── Schedule
│   ├── Pickup address
│   ├── Pickup date/time slots
│   ├── Delivery preferences
│   └── Express option
├── Checkout
│   ├── Order summary
│   ├── Apply voucher
│   ├── Payment method
│   └── Confirm order
├── Order Tracking
│   ├── Status timeline
│   ├── Current step details
│   ├── Driver info (when applicable)
│   ├── Live map (pickup/delivery)
│   └── Contact support
├── Order Complete
│   ├── Items received
│   ├── Final bill
│   ├── Payment
│   └── Rating
├── My Orders
│   ├── Active orders
│   ├── Past orders
│   ├── Order detail
│   └── Reorder
├── Subscriptions
│   ├── Available plans
│   ├── My subscription
│   └── Manage subscription
└── Profile
    ├── Personal info
    ├── Addresses
    ├── Preferences
    ├── Payment methods
    └── Points & rewards
```

#### Laundry Shop Portal
```
├── Dashboard
│   ├── Today's orders
│   ├── Processing queue
│   ├── Ready for pickup
│   └── Revenue today
├── Orders
│   ├── New orders
│   ├── In process
│   ├── Ready
│   ├── Completed
│   └── Order detail (items, photos, notes)
├── Services
│   ├── Service types
│   ├── Pricing
│   ├── Item categories
│   └── Add-ons
├── Processing
│   ├── Check-in items
│   ├── Take photos
│   ├── Assign to machines
│   ├── Quality check
│   └── Pack items
├── Reports
│   ├── Revenue reports
│   ├── Order volume
│   ├── Popular services
│   └── Customer insights
└── Settings
    ├── Shop profile
    ├── Operating hours
    ├── Capacity settings
    ├── Staff accounts
    └── Bank details
```

#### Admin Dashboard
```
├── Dashboard
│   ├── Platform metrics
│   ├── Order trends
│   ├── Active orders map
│   └── System health
├── Laundry Shops
│   ├── Pending approvals
│   ├── Active shops
│   ├── Shop performance
│   └── Coverage areas
├── Drivers
│   ├── Driver list
│   ├── Driver detail
│   ├── Performance metrics
│   └── Payouts
├── Orders
│   ├── All orders
│   ├── Problematic orders
│   ├── Disputes
│   └── Refunds
├── Customers
│   ├── Customer list
│   ├── Customer detail
│   ├── Subscriptions
│   └── Support tickets
├── Pricing
│   ├── Base prices
│   ├── Service fees
│   ├── Promotions
│   └── Subscription plans
├── Reports
│   ├── Financial reports
│   ├── Operations reports
│   ├── Shop reports
│   └── Custom reports
└── Settings
    ├── Platform config
    ├── Service areas
    ├── Commission rates
    └── Notifications
```

### 🤖 TÍNH NĂNG AI CÓ THỂ TÍCH HỢP

| Tính năng | Công nghệ | Mô tả |
|-----------|-----------|-------|
| Stain Detection | Computer Vision | Phát hiện vết bẩn từ ảnh |
| Price Estimation | ML Regression | Ước giá chính xác từ ảnh |
| Route Optimization | Graph + RL | Tối ưu route pickup/delivery |
| Demand Forecasting | Time-series | Dự báo lượng đơn |
| Smart Scheduling | Optimization | Tối ưu lịch máy giặt |
| Customer Churn | Classification | Dự đoán khách rời bỏ |
| Quality Prediction | ML | Dự đoán issues trước khi xảy ra |
| Chatbot | NLP | Hỗ trợ khách hàng |

### ✅ VÌ SAO PHÙ HỢP CHO SINH VIÊN KTPM

| Tiêu chí | Đánh giá | Giải thích |
|----------|----------|------------|
| **Dễ làm MVP** | ⭐⭐⭐⭐⭐ | Workflow đơn giản, state machine rõ |
| **Dễ mở rộng** | ⭐⭐⭐⭐ | Thêm services, subscription, B2B |
| **Dễ trình bày** | ⭐⭐⭐⭐ | Dịch vụ quen thuộc, dễ hiểu |
| **Multi-role** | ⭐⭐⭐⭐⭐ | 4 roles với operations khác nhau |
| **Real-time** | ⭐⭐⭐⭐⭐ | Tracking, status updates |
| **Clean Architecture** | ⭐⭐⭐⭐⭐ | Clear order lifecycle |
| **Event-driven** | ⭐⭐⭐⭐⭐ | Order events, notifications |

---

## 🏆 TỔNG KẾT & KHUYẾN NGHỊ

### 📊 So sánh tổng quan

| Đề tài | Độ khó MVP | Workflow | Multi-role | Real-time | AI Potential |
|--------|------------|----------|------------|-----------|--------------|
| Food Delivery | ⭐⭐ | ⭐⭐⭐⭐⭐ | 4 roles | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Cinema Booking | ⭐⭐ | ⭐⭐⭐⭐⭐ | 4 roles | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Bus Booking | ⭐⭐ | ⭐⭐⭐⭐⭐ | 4 roles | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Hotel Booking | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 4 roles | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Home Services | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 3 roles | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Medical Booking | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 5 roles | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Laundry Service | ⭐⭐ | ⭐⭐⭐⭐⭐ | 4 roles | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

### 🎯 Khuyến nghị theo mục tiêu

**Muốn làm MVP nhanh nhất:**
> 🎬 **Cinema Booking** hoặc 👕 **Laundry Service** - Workflow đơn giản, state machine rõ ràng

**Muốn nhiều tính năng real-time:**
> 🍔 **Food Delivery** hoặc 🚌 **Bus Booking** - Live tracking, real-time updates

**Muốn domain phức tạp, ấn tượng:**
> 🏥 **Medical Appointment** - Nhiều role, nghiệp vụ phong phú

**Muốn tích hợp AI nhiều:**
> 🏨 **Hotel Booking** hoặc 🔧 **Home Services** - Recommendations, pricing, matching

**Phổ biến nhất, dễ reference:**
> 🍔 **Food Delivery** - Ai cũng dùng GrabFood/ShopeeFood

### 🛠️ Gợi ý Tech Stack chung

```
Frontend:  React/Next.js (SSR cho SEO) hoặc Vue/Nuxt
Backend:   Node.js (NestJS) hoặc Spring Boot (Java)
Database:  PostgreSQL + Redis (cache)
Real-time: Socket.io hoặc Firebase
Payment:   VNPay, Momo, ZaloPay
Maps:      Google Maps API hoặc Mapbox
Storage:   AWS S3 hoặc Cloudinary
Queue:     RabbitMQ hoặc Redis Queue
Search:    Elasticsearch (optional)
AI/ML:     Python FastAPI microservices
Deploy:    Docker + AWS/GCP/Azure
```

### 📅 Lộ trình phát triển gợi ý

```
Tuần 1-2:   Phân tích yêu cầu, thiết kế DB, setup project
Tuần 3-4:   Backend MVP (Auth, CRUD cơ bản)
Tuần 5-6:   Frontend Customer webapp
Tuần 7-8:   Frontend Provider/Staff webapp
Tuần 9-10:  Admin Dashboard
Tuần 11-12: Workflow integration, testing
Tuần 13-14: Payment integration, real-time features
Tuần 15-16: Polish, deploy, documentation
```

---

> *"The best projects are those that solve real problems with clear workflows. Start simple, iterate fast, and scale gradually."*

---

📅 **Cập nhật lần cuối**: 27/01/2026  
📧 **Liên hệ**: Đặt câu hỏi ngay trong chat!
