# Execution Logs - Format and UI

تحدد هذه الوثيقة صيغة سجلات التنفيذ وكيفية عرضها في اللوحة.

## Format (JSON per event)
- timestamp (ISO8601)
- task_id (string)
- step (enum)
- status (pending | success | error)
- message (string)
- metadata (object) optional

Example:
{
  "timestamp": "2026-08-13T04:00:00Z",
  "task_id": "task_abc123",
  "step": "ai_generated",
  "status": "success",
  "message": "AI returned metadata",
  "metadata": {"title":"OUT Hoodie","priceUSD":49.99}
}

## UI Behaviour
- عرض زمني للخطوات مع ألوان حالة (رمادي=pending, أخضر=success, أحمر=error)
- إمكانية توسيع كل خطوة لعرض raw payload
- زر "Retry" عند حدوث خطأ في خطوة معينة
- سجل قابل للفلترة حسب التاريخ، الحالة، أو task_id

