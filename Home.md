# MUK Sprint 29.01.24 - 12.02.24
Tüm modüllerin tüm kullanıcılarda aktif gelmesi için
```
.env
ENABLED_MODULES=wb-override,wb-proxy,wb-permission,bank-feeds,receipt,offline-payments,paypal-standard
MODULE_ACTIVATOR=\Modules\WbOverride\Utils\ModuleActivator
```

```
seeder
php artisan module:seed wb-override
```
