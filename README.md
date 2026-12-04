ecommerce-multivendor/
├── backend/
│   ├── EcommerceMultivendor.sln
│   └── src/
│       ├── Ecommerce.Domain/
│       │   ├── Common/                      # BaseEntity, DomainException, IDomainEvent
│       │   ├── Entities/                    # User, RefreshToken, Address, Shop, ShopRequest, Product, ProductVariant, Cart, Checkout, Order, OrderItem, Voucher...
│       │   ├── Enums/                       # OrderStatus, PaymentStatus, PaymentMethod, ShopStatus, UserRole...
│       │   ├── Events/                      # OrderPlacedEvent.cs, OrderCancelledEvent.cs, OrderStatusChangedEvent.cs, PaymentStatusChangedEvent.cs
│       │   └── Services/
│       │       └── OrderCancellationService.cs
│       │
│       ├── Ecommerce.Application/
│       │   ├── Common/
│       │   │   ├── Behaviors/               # LoggingBehavior.cs, ValidationBehavior.cs, TransactionBehavior.cs
│       │   │   ├── Interfaces/              # IApplicationDbContext.cs, ICurrentUserService.cs, INotificationService.cs, IVnPayService.cs, ICloudinaryService.cs...
│       │   │   ├── Mappings/                # Cấu hình Mapster
│       │   │   └── Models/                  # ApiResponse, ApiError, PagedResult
│       │   └── Features/
│       │       ├── Auth/
│       │       │   ├── Commands/
│       │       │   └── Queries/
│       │       ├── Users/
│       │       │   ├── Commands/
│       │       │   └── Queries/
│       │       ├── Shops/
│       │       │   ├── Commands/
│       │       │   └── Queries/
│       │       ├── Categories/
│       │       │   ├── Commands/
│       │       │   └── Queries/
│       │       ├── Products/
│       │       │   ├── Commands/
│       │       │   └── Queries/
│       │       ├── Cart/
│       │       │   ├── Commands/
│       │       │   └── Queries/
│       │       ├── Checkouts/
│       │       │   └── Commands/
│       │       │       ├── PlaceOrder/
│       │       │       │   ├── PlaceOrderCommand.cs
│       │       │       │   ├── PlaceOrderCommandHandler.cs
│       │       │       │   └── PlaceOrderCommandValidator.cs
│       │       │       ├── RetryVnPayPayment/
│       │       │       │   ├── RetryVnPayPaymentCommand.cs
│       │       │       │   ├── RetryVnPayPaymentCommandHandler.cs
│       │       │       │   └── RetryVnPayPaymentCommandValidator.cs
│       │       │       └── ProcessVnPayIpn/
│       │       │           ├── ProcessVnPayIpnCommand.cs
│       │       │           └── ProcessVnPayIpnCommandHandler.cs
│       │       ├── Orders/
│       │       │   ├── Commands/
│       │       │   │   ├── CancelOrder/
│       │       │   │   │   ├── CancelOrderCommand.cs
│       │       │   │   │   ├── CancelOrderCommandHandler.cs
│       │       │   │   │   └── CancelOrderCommandValidator.cs
│       │       │   │   ├── CancelOrderBySeller/
│       │       │   │   │   ├── CancelOrderBySellerCommand.cs
│       │       │   │   │   ├── CancelOrderBySellerCommandHandler.cs
│       │       │   │   │   └── CancelOrderBySellerCommandValidator.cs
│       │       │   │   ├── ConfirmOrder/
│       │       │   │   │   ├── ConfirmOrderCommand.cs
│       │       │   │   │   ├── ConfirmOrderCommandHandler.cs
│       │       │   │   │   └── ConfirmOrderCommandValidator.cs
│       │       │   │   ├── StartShipping/
│       │       │   │   │   ├── StartShippingCommand.cs
│       │       │   │   │   ├── StartShippingCommandHandler.cs
│       │       │   │   │   └── StartShippingCommandValidator.cs
│       │       │   │   ├── ConfirmReceived/
│       │       │   │   │   ├── ConfirmReceivedCommand.cs
│       │       │   │   │   ├── ConfirmReceivedCommandHandler.cs
│       │       │   │   │   └── ConfirmReceivedCommandValidator.cs
│       │       │   │   └── MarkOrderRefunded/
│       │       │   │       ├── MarkOrderRefundedCommand.cs
│       │       │   │       ├── MarkOrderRefundedCommandHandler.cs
│       │       │   │       └── MarkOrderRefundedCommandValidator.cs
│       │       │   ├── Queries/
│       │       │   │   ├── GetMyOrders/
│       │       │   │   │   ├── GetMyOrdersQuery.cs
│       │       │   │   │   └── GetMyOrdersQueryHandler.cs
│       │       │   │   ├── GetShopOrders/
│       │       │   │   │   ├── GetShopOrdersQuery.cs
│       │       │   │   │   └── GetShopOrdersQueryHandler.cs
│       │       │   │   ├── GetOrderDetail/
│       │       │   │   │   ├── GetOrderDetailQuery.cs
│       │       │   │   │   └── GetOrderDetailQueryHandler.cs
│       │       │   │   └── GetRefundPendingOrders/
│       │       │   │       ├── GetRefundPendingOrdersQuery.cs
│       │       │   │       └── GetRefundPendingOrdersQueryHandler.cs
│       │       │   └── EventHandlers/
│       │       │       ├── OrderPlacedEventHandler.cs
│       │       │       ├── OrderCancelledEventHandler.cs
│       │       │       ├── OrderStatusChangedEventHandler.cs
│       │       │       └── PaymentStatusChangedEventHandler.cs
│       │       ├── Uploads/
│       │       │   └── Queries/
│       │       │       └── GetUploadSignature/
│       │       │           ├── GetUploadSignatureQuery.cs
│       │       │           ├── GetUploadSignatureQueryHandler.cs
│       │       │           └── GetUploadSignatureQueryValidator.cs
│       │       └── Vouchers/                # (Nâng cao)
│       │           ├── Commands/
│       │           └── Queries/
│       │
│       ├── Ecommerce.Infrastructure/
│       │   ├── DependencyInjection.cs
│       │   ├── Identity/                    # JWT, RefreshToken, PasswordHasher, CurrentUserService
│       │   ├── Persistence/
│       │   │   ├── Configurations/          # EF Core Fluent API (rowversion, Enum->string)
│       │   │   ├── Migrations/
│       │   │   └── ApplicationDbContext.cs
│       │   ├── BackgroundJobs/              # Hangfire jobs (HT-01 đến HT-06)
│       │   └── Services/                    # Cloudinary, VNPay, Email (SMTP), FCM, NotificationService
│       │
│       └── Ecommerce.WebAPI/
│           ├── Controllers/                 # Thin Controllers (/api/v1/...)
│           ├── Hubs/                        # NotificationHub (/hubs/notifications)
│           ├── Middlewares/                 # ExceptionHandlingMiddleware, CorrelationIdMiddleware, AccountLockCheckMiddleware
│           ├── Filters/                     # HangfireAdminAuthorizationFilter
│           ├── Program.cs
│           └── appsettings.json
├── web/                                     # React + TypeScript + Vite + Ant Design
├── mobile/                                  # Flutter
├── docs/
│   ├── report/                              # Báo cáo Markdown từng chương
│   ├── diagrams/                            # Sơ đồ PlantUML (*.puml)
│   └── archive/                             # Tài liệu lưu trữ cũ
├── ai/
│   └── skills/                              # Skill làm việc với AI
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md