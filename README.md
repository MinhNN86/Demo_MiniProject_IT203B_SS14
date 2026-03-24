# Flash Sale E-Commerce Engine

Ứng dụng Java (JDBC + MySQL) mô phỏng hệ thống đặt hàng flash sale, tập trung vào **transaction management** để chống overselling khi nhiều người mua cùng lúc.

## Mục tiêu chính

- Quản lý dữ liệu người dùng, danh mục, sản phẩm, đơn hàng và chi tiết đơn hàng.
- Đặt hàng theo transaction nguyên khối (atomic): lỗi ở bất kỳ bước nào sẽ rollback toàn bộ.
- Chống overselling bằng `SELECT ... FOR UPDATE` + isolation level `SERIALIZABLE`.
- Gọi báo cáo qua stored procedures:
  - `SP_GetTopBuyers`
  - `SP_GetRevenueByCategory`
- Có stress test đa luồng trong `MainApp` (50 threads tranh mua sản phẩm tồn kho 10).

## Công nghệ sử dụng

- Java (Gradle project)
- JDBC
- MySQL Connector/J `9.6.0`
- MySQL (schema + stored procedures + sample data)
- JUnit 5 (cấu hình sẵn trong `build.gradle`)

## Kiến trúc mã nguồn

Mã nguồn theo mô hình phân lớp:

- `entity`: các model dữ liệu (`User`, `Product`, `Order`, ...)
- `dao`: truy cập dữ liệu (CRUD, stored procedure, batch insert)
- `service`: nghiệp vụ (`OrderService.placeOrder`)
- `config`: cấu hình DB (`DBConfig`)
- `utils`: quản lý kết nối (`DatabaseConnectionManager` - Singleton)
- `app`: điểm vào chương trình (`MainApp`)

Luồng chính trong `MainApp`:

1. Khởi tạo database từ `src/main/resources/init.sql`.
2. Chạy flow đặt hàng mẫu và in báo cáo.
3. Chạy stress test đồng thời để kiểm tra chống overselling.

## Cấu hình database

`DBConfig` hỗ trợ cấu hình bằng biến môi trường (nếu không có sẽ dùng default):

- `FLASHSALE_DB_URL`
  - Mặc định: `jdbc:mysql://localhost:3306/flash_sale_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC`
- `FLASHSALE_DB_USER`
  - Mặc định: `root`
- `FLASHSALE_DB_PASSWORD`
  - Mặc định: `123456`

> Lưu ý: Hãy đổi mật khẩu mặc định khi chạy môi trường thật.

## Yêu cầu trước khi chạy

- Đã cài JDK.
- Đã cài MySQL server và có user/password hợp lệ.
- Máy có internet lần đầu để Gradle tải dependencies.

## Cách chạy

### 1) Build dự án

```bash
./gradlew clean build
```

### 2) Chạy ứng dụng

Khuyến nghị chạy class `com.flashsale.app.MainApp` trực tiếp từ IDE (IntelliJ) để thuận tiện debug.

Khi chạy, chương trình sẽ:

- tự thực thi `init.sql` để tạo schema + dữ liệu mẫu,
- thực hiện đặt hàng mẫu,
- in 2 báo cáo từ stored procedures,
- chạy stress test đa luồng.

## Mô tả transaction chống overselling

Trong `OrderService.placeOrder(...)`:

1. `setAutoCommit(false)` để bắt đầu transaction.
2. đặt isolation level `TRANSACTION_SERIALIZABLE`.
3. với mỗi sản phẩm: đọc bằng `findByIdForUpdate(...)` (`FOR UPDATE`) để khóa dòng.
4. kiểm tra tồn kho, trừ kho, gom chi tiết đơn hàng.
5. tạo order và batch insert order details.
6. `commit()` nếu thành công; `rollback()` nếu có lỗi.

## Database schema

### ERD Diagram

```mermaid
erDiagram

    USERS {
        INT user_id PK
        VARCHAR username
        VARCHAR email
        TIMESTAMP created_at
    }

    CATEGORIES {
        INT category_id PK
        VARCHAR category_name
    }

    PRODUCTS {
        INT product_id PK
        VARCHAR product_name
        DECIMAL price
        INT stock
        INT category_id FK
    }

    ORDERS {
        INT order_id PK
        INT user_id FK
        TIMESTAMP order_date
        DECIMAL total_amount
    }

    ORDER_DETAILS {
        INT order_detail_id PK
        INT order_id FK
        INT product_id FK
        INT quantity
        DECIMAL price
    }

    USERS ||--o{ ORDERS : places
    ORDERS ||--o{ ORDER_DETAILS : contains
    PRODUCTS ||--o{ ORDER_DETAILS : included_in
    CATEGORIES ||--o{ PRODUCTS : categorizes
```

`init.sql` còn bao gồm:

- `CHECK` constraints cho `price > 0`, `stock >= 0`, `quantity > 0`
- index tối ưu truy vấn (`idx_product_stock`, `idx_order_user`, `idx_orderdetail_order`)
- dữ liệu mẫu cho Users/Categories/Products

## Cấu trúc thư mục

```text
src/main/java/com/flashsale/
  app/      # MainApp
  config/   # DBConfig
  dao/      # Data access classes
  entity/   # POJOs/Report models
  service/  # Business logic
  utils/    # DatabaseConnectionManager

src/main/resources/
  init.sql  # Schema + procedures + sample data
```

## Gợi ý kiểm thử nhanh

```bash
./gradlew test
```

Nếu muốn thử lại stress test nhiều lần, chỉ cần chạy lại `MainApp`; script `init.sql` sẽ reset dữ liệu.

