# لوحة التحكم الذكية - AI-Powered Dashboard (مواصفات)

هذه الوثيقة تحدد المواصفات التفصيلية للوحة التحكم الذكية في مشروع OUT. اللوحة تحتوي على مساعد ذكي (AI Agent) قادر على تنفيذ أوامر كتابية وصوتية، ربط التصاميم تلقائياً بمنصات الطباعة عند الطلب، ونشر المنتجات على المتجر مع تقارير تنفيذية فورية.

## 1. المتطلبات العامة
- منصة: Shopify (Storefront + Admin API)
- POD Platforms: Printful, Printify, Gelato (عبر APIs)
- نموذج الذكاء الاصطناعي: واجهة إلى نموذج GPT/LLM عبر OpenAI أو مزود مماثل
- لغة الواجهة: إنجليزي (أساسي) + عربي (دعم لاحق في واجهة المشرف)
- تصميم: Mobile-First، responsive

## 2. سيناريو الاستخدام (User Flow)
1. المستخدم (Admin) يرفع ملف التصميم (PNG شفاف، DPI عالي) عبر لوحة التحكم.
2. يكتب أمرًا نصيًّا أو يتحدث شفهياً (Voice-to-Text) مثل: "هذا التصميم مخصص لهوديز وتيشيرتات رجالية باللونين الأسود والأبيض، قم بتسعيره بشكل مناسب وانشره".
3. الوِحدة الخلفية (AI Worker) تستقبل الملف والأمر، وتنفذ الخطوات:
   - تحليل التصميم (تحقق من الأبعاد والألوان والشفافية والحقوق).
   - استدعاء نموذج الذكاء الاصطناعي لتوليد: العنوان، الوصف (SEO-optimized)، الكلمات المفتاحية، اقتراحات السعر، واقتراح المنتجات (مثلاً: Hoodie، T-Shirt، Poster).
   - اختبار مطابقة التصميم لكل منتج بحسب متطلبات POD (layout/mask).
   - استدعاء APIs للمنصات (Printful/Printify/Gelato) للحصول على خيارات المنتجات المتاحة وأسعار الطباعة والشحن.
   - اختيار أفضل مورد/سعر أو نشر المنتج على عدة منصات (fallback/priority logic).
   - إنشاء المنتج في Shopify (متغيرات Color/Size، صور Mockups، الأسعار، المخزون، الشحن).
4. اللوحة تعرض Execution Log فوري مفصل خطوة بخطوة.

## 3. واجهة المستخدم (Admin UI)
- صفحة Upload: رفع التصميم، اختيار اللغة، إدخال وصف مبدئي (اختياري).
- حقل أو زر "Ask AI" لكتابة/التحدث بالأمر.
- عرض اقتراحات AI قبل النشر (Preview): عنوان، وصف، الأسعار، منتجات مقترحة، mockups.
- زر "Publish" أو "Auto-publish" (إذا اختار المستخدم النشر التلقائي).
- لوحة Execution Logs: تُعرض السجلات الزمنية (timestamps) وحالة كل خطوة (pending/success/error) مع إمكانية تحميل الشهادات (raw API responses).
- Notifications: إشعارات بريدية أو داخل اللوحة عند انتهاء النشر أو عند حدوث خطأ.

## 4. واجهات برمجة التطبيقات (APIs & Webhooks)
- Endpoints داخل النظام:
  - POST /api/upload-design  --> رفع الملف وبدء المعالجة
  - POST /api/ai-command     --> إرسال أمر نصي أو صوتي (مع reference لملف)
  - GET /api/logs/:taskId    --> استرجاع Execution Log
  - WS /ws/tasks             --> WebSocket للبث الفوري لحالة المهمة
  - POST /webhook/printful   --> استقبال تحديثات الطلبات من Printful (map to shop orders)
- Webhook security: تحقق HMAC أو header secret

## 5. منطق الاختيار متعدد المنصات (Multi-POD Selection)
- لكل منصّة تنفيذ Checker يقوم بـ:
  - اختبار توافق التصميم (الأبعاد، مضاعفات DPI، مناطق الطباعة)
  - طلب تفاصيل المنتج (variants, base cost, shipping rates)
- Decision Engine (simple rule-based + scoring):
  - score = f(price, shipping_time, quality_rank, region_availability)
  - يسمح بنشر المنتج على منصة واحدة مُفضلة أو عدة منصات (multi-sync)

## 6. توليد المحتوى الآلي (AI Content Generation)
- مطلوب: prompts مُعدّة مسبقاً (prompt templates) باللغة الإنجليزية مع متغيرات (brand name, product type, colors, target audience)
- الناتج المطلوب:
  - Title (short, SEO-optimized)
  - Description (detailed, features, care instructions, SEO keywords)
  - Tags / Keywords (10-20)
  - Suggested Price (currency conversion handled later)

## 7. التسعير والعملات
- الأسعار تحفظ كوحدة أساسية (USD) ثم تُحول تلقائياً للعرض حسب موقع العميل.
- Decision Engine يقترح سعر التجزئة بناءً على: base_cost (from POD), shipping_estimate, margin_percent (قابل للتعديل في الإعدادات)

## 8. تقارير ومتابعة تنفيذية (Execution Logs)
- كل خطوة تُسجّل كـ event JSON:
  {
    "timestamp": "...",
    "task_id": "...",
    "step": "upload_received|ai_generated|printed_options_fetched|shopify_created",
    "status": "pending|success|error",
    "message": "...",
    "metadata": {...}
  }
- Logs تُبث عبر WebSocket وفي نفس الوقت تُخزن في DB (ليستعرضها المستخدم لاحقاً).

## 9. الأمان والتخزين
- ملفات التصميم تُخزن مؤقتاً في S3 (أو storage provider) مع صلاحية مؤقتة.
- المفاتيح السرية (API Keys) في Secrets Manager / ENV vars.
- صلاحيات الواجهة: Auth via Shopify Admin + إضافة حسابات للمستخدمين بمستويات (Admin, Editor)

## 10. اختبارات وCI
- اختبارات وحدة للـ Decision Engine وParser
- اختبار تكامل مع Printful/Printify sandbox
- اختبار E2E للنشر في متجر Shopify test store

---

المستند أعلاه جاهز للتنفيذ. سأضيف الآن ملفات السكربتات والقوالب المطلوبة في المستودع لتبدأ المرحلة التطويرية.