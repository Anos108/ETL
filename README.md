Data Engineering ELT Pipeline (dbt + Snowflake + Airflow)
Dự án xây dựng một hệ thống ELT Pipeline hiện đại, sử dụng dữ liệu mẫu từ Snowflake (TPCH) để thực hiện quy trình xử lý dữ liệu từ thô đến các bảng báo cáo (Data Marts).

🛠 Công nghệ sử dụng
Database: Snowflake (Quản lý kho dữ liệu, RBAC).
Transformation: dbt Core (Mô hình hóa dữ liệu, staging, marts, macros).
Orchestration: Apache Airflow (Sử dụng Astronomer Cosmos để điều phối dbt DAG).
🏗 Kiến trúc dự án
Staging: Chuyển đổi dữ liệu thô (raw) thành các view sạch.
Intermediate: Xử lý logic trung gian và tính toán các surrogate keys.
Marts (Fact Tables): Tổng hợp dữ liệu để phục vụ mục đích phân tích kinh doanh.
🧪 Kiểm soát chất lượng (Testing)
Generic Tests: Kiểm tra tính duy nhất (unique), giá trị rỗng (not null) và tham chiếu (relationships).
Singular Tests: Kiểm tra các logic nghiệp vụ cụ thể (ví dụ: discount amount > 0).
🚀 Cách triển khai
Thiết lập môi trường Snowflake (Warehouse, Database, Role).
Cấu hình dbt project và các gói thư viện (dbt-utils).
Đẩy code lên Airflow để tự động hóa quy trình chạy pipeline hàng ngày.
