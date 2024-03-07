# MUK Sprint 29.01.24 - 12.02.24
- Tüm modüllerin tüm kullanıcılarda aktif gelmesi için aşağıdaki eklenmelidir. Aktif olmaması istenilen modüller kaldırılabilir.
- MODULE_ACTIVATOR override edilmiştir.
```
.env
ENABLED_MODULES=wb-override,wb-proxy,wb-permission,bank-feeds,receipt,offline-payments,paypal-standard
MODULE_ACTIVATOR=\Modules\WbOverride\Utils\ModuleActivator
```

Override edilen endpointlerin izinleri için çalıştırılmalıdır.
```
seeder
php artisan module:seed wb-override
```

Sentos entegresinin çalışabilmesi için aşağıdakiler eklenmelidir.

```
.env
MUKELLEF_API_URL=
MUKELLEF_API_CLIENT_ID=
MUKELLEF_API_CLIENT_SECRET=
```

User token için expires_at sütunu ve sentos_status için çalıştırılmalıdır.
```
migration
php artisan module:migrate wb-proxy
php artisan module:migrate wb-override
```