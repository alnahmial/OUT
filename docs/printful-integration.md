# Printful Integration Guide

دليل التكامل مع Printful لاختبار ونشر المنتجات من خلال لوحة تحكم OUT.

## 1. التجهيز
- احصل على Printful API Key من حسابك.
- استخدم بيئة الـ Sandbox للتجارب إن أمكن.

## 2. Endpoints مهمة
- Create product: POST https://api.printful.com/store/products
- Upload file: POST https://api.printful.com/files
- Get shipping rates: GET https://api.printful.com/shipping
- Webhooks: تكوين webhook في Printful لإرسال تحديثات الشحن/الطلبات

## 3. خطوات النموذجية لإنشاء منتج
1. Upload design file -> /files
2. Create mockup / sync variant
3. Create store product linked to mockups
4. On order: Printful sends order status via webhook -> Map to Shopify order

## 4. ملاحظات
- راجع قيود أبعاد الصورة وأنواع الملفات المطلوبة
- تخزين file_id من Printful لربط المنتج
- تأكد من التعامل مع الأخطاء (rate-limits, 4xx/5xx)

