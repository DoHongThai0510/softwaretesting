# Testing QLDT

Tài liệu kiểm thử cho **Hệ thống Quản lý Đào tạo (QLDT)**.

## Cấu trúc

```
Testing QLDT/
├── README.md                    ← File này
├── Current_Test_Status.md       ← Trạng thái tổng hợp
├── Test_Cases_Backend.md        ← Test case API (tổng hợp)
├── Test_Cases_Frontend.md       ← Test case UI (tổng hợp)
├── Detailed_Granular_Test_List.md
├── backend/                     ← Chi tiết test API từng module
│   ├── BackendTestStatus.md
│   └── *ApiTest.md
└── frontend/                    ← Chi tiết test UI từng module
    ├── FrontendTestStatus.md
    └── *UiTest.md
```

## Chạy test tự động

```bash
cd ..
npm test
```

Xem thêm: [`../tests/README.md`](../tests/README.md)
