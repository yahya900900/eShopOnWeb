# وثيقة SRS مختصرة — متجر eShopOnWeb

## 1. نظرة عامة (`Overview`)
**eShopOnWeb** هو متجر إلكتروني بسيط مبني بـ **C# / ASP.NET Core 8.0** وفق معمارية **Clean Architecture** وقاعدة بيانات **SQL Server (LocalDB)**.

## 2. المستخدمون (`Users`)
- **زائر (`Guest`):** تصفح المنتجات، التصفية، وإضافة عناصر للسلة.
- **عميل (`Customer`):** تسجيل الدخول، إتمام الطلب (`Checkout`)، عرض طلباته، وإدارة حسابه.
- **مسؤول (`Admin`):** إدارة المنتجات (إضافة / تعديل / حذف) عبر لوحة `/admin`.

## 3. المتطلبات الوظيفية (`Functional Requirements`)
1. **الكتالوج (`Catalog`):** عرض المنتجات مع التصفية حسب `Brand` و `Type` والتنقل بين الصفحات (`Pagination`).
2. **السلة (`Basket`):** إضافة منتجات، تعديل الكمية، الحذف، ونقل سلة الزائر عند تسجيل الدخول.
3. **الطلبات (`Orders`):** إتمام الطلب (`Checkout`)، تفريغ السلة، وعرض سجل وتفاصيل الطلبات.
4. **الحساب (`Identity`):** إنشاء حساب (`Register`)، تسجيل الدخول/الخروج، وتعديل الحساب وكلمة المرور.
5. **الإدارة (`BlazorAdmin`):** لوحة تحكم للمسؤول لإدارة المنتجات (`CRUD`) عبر `PublicApi`.

## 4. المتطلبات غير الوظيفية (`Non-Functional Requirements`)
- **الأمان (`Security`):** تشفير كلمات المرور وحماية الصلاحيات بـ `ASP.NET Core Identity` و `JWT`.
- **الأداء (`Performance`):** استخدام `Caching` و `Pagination` و `async/await`.
- **قابلية الصيانة (`Maintainability`):** فصل الطبقات (`ApplicationCore`, `Infrastructure`, `Web`, `PublicApi`).
- **قاعدة البيانات (`Database`):** استخدام `EF Core` مع `CatalogDb` و `IdentityDb` (أو `In-Memory`).

## 5. القيود (`Limitations`)
- المشروع تعليمي/مرجعي، لذلك لا يحتوي على بوابة دفع حقيقية (`Payment Gateway`) أو حساب شحن فعلي.
