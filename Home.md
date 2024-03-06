# MUK Sprint 29.01.24 - 12.02.24
- Tüm modüllerin tüm kullanıcılarda aktif gelmesi için aşağıdaki eklenmelidir. Aktif olmamasını istenilen modül kaldırılır, aktif olması istenilen eklenilebilir.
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
