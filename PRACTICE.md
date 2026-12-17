# Ghi chú luyện testing trên eShop

Repo này là bản fork của [dotnet/eShop](https://github.com/dotnet/eShop), dùng để luyện testing từng bước:
E2E và API test với Playwright, performance test với k6.

> File README.md gốc giữ nguyên để dễ đồng bộ với upstream. Mọi ghi chú học tập để trong file này.

## 1. Chạy eShop trên máy

Cần cài:

1. [.NET 11 SDK](https://dotnet.microsoft.com/download/dotnet/11.0) (phiên bản theo `global.json`).
2. [Aspire CLI](https://aspire.dev/get-started/install-cli/), kiểm tra bằng `aspire --version`.
3. [Docker Desktop](https://www.docker.com/products/docker-desktop/), và phải bật Docker trước khi chạy.

Chạy ở thư mục gốc repo:

```console
aspire run
```

Terminal sẽ in ra link Aspire Dashboard (`https://localhost:<port>/login?t=<token>`).
Từ dashboard mở được trang web bán hàng (WebApp) và xem log, trace của từng service.
Bấm `Ctrl+C` để dừng.

## 2. Các service chính (đối tượng để test)

| Service | Vai trò |
|---|---|
| `WebApp` | Website bán hàng (Blazor): xem sản phẩm, giỏ hàng, đặt hàng |
| `Identity.API` | Đăng nhập, đăng ký (OpenID Connect) |
| `Catalog.API` | Danh mục sản phẩm, tìm kiếm |
| `Basket.API` | Giỏ hàng (Redis, gRPC) |
| `Ordering.API` | Đơn hàng (DDD, PostgreSQL) |
| `OrderProcessor`, `PaymentProcessor` | Xử lý nền qua event bus (RabbitMQ) |
| `Webhooks.API` | Đăng ký webhook khi có sự kiện |

## 3. Lộ trình gợi ý

- [ ] Chạy được eShop, tự đi qua luồng mua hàng bằng tay
- [ ] Viết test case thủ công cho các luồng chính
- [ ] Cài Playwright, viết E2E test đầu tiên
- [ ] API test cho Catalog, Basket, Ordering
- [ ] Performance test với k6
- [ ] Đưa test vào CI (GitHub Actions)

Lưu ý: repo gốc đã có sẵn thư mục `e2e/` và `playwright.config.ts` do Microsoft viết.
Có thể tự viết test riêng trước rồi so sánh với bản của họ để học.

## 4. Đồng bộ với bản gốc

```console
git remote add upstream https://github.com/dotnet/eShop.git
git fetch upstream
git merge upstream/main
```
