# MUK Sprint 29.01.24 - 12.02.24
- Tüm modüllerin tüm kullanıcılarda aktif gelmesi için aşağıdaki eklenmelidir. Aktif olmaması istenilen modüller kaldırılabilir.
- MODULE_ACTIVATOR override edilmiştir.
```
.env
ENABLED_MODULES=wb-override,wb-proxy,wb-permission,bank-feeds,receipt,offline-payments,paypal-standard
MODULE_ACTIVATOR=\Modules\WbOverride\Utils\ModuleActivator
```

```
seeder
php artisan module:seed wb-override
```

MUKELLEF_API_URL=https://mukellef-backend.test/
MUKELLEF_API_CLIENT_ID=13
MUKELLEF_API_CLIENT_SECRET=XdvAquCUihVjmADUWApPji0nLtJIDVyG6Ov0O9iI