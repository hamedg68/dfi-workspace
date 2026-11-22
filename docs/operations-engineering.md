# مهندسی عملیات در DFI

منوی «مهندسی عملیات» مسیر دسترسی به صورت مواد و شماتیک روش ساخت، ایستگاه‌ها و عملکردها، و انبارها و تجهیزات تولید است. «عملکرد» در فهرست ایستگاه کاری همان موجودیت `Operation` است که در ویرایشگر شماتیک با عنوان «عملیات» انتخاب می‌شود.

## مسیرهای دسترسی

| گزینهٔ منو | مسیر در DFI | دسترسی مرتبط |
| --- | --- | --- |
| صورت مواد | `/BOM` | از ردیف محصول یا نیم‌ساخته، روش‌های ساخت و شماتیک آن را باز کنید. |
| واحد سنجش دوم | `/secondaryUnitOfMeasure` | صفحهٔ واحد سنجش دوم |
| مراکز هزینه | `/costCenters` | از ردیف مرکز هزینه، ایستگاه‌های کاری همان مرکز را باز کنید. |
| ایستگاه‌های کاری | `/workStations` | جست‌وجو بر اساس نام ایستگاه و فیلتر بر اساس مرکز هزینهٔ راهکاران در سربرگ جدول در دسترس‌اند. نوار ابزار امکان بارگذاری مجدد و افزودن ایستگاه با انتخاب مرکز هزینهٔ فعال راهکاران را می‌دهد. دکمهٔ چرخ‌دندهٔ هر ایستگاه، فهرست عملکردهای آن را باز می‌کند. |
| عملکردها | `/operations` | فهرست همهٔ عملکردها با نمایش و فیلتر ایستگاه کاری و مرکز هزینهٔ راهکاران. مرکز هزینه از ایستگاه هر عملکرد خوانده می‌شود. برای افزودن عملکرد از این صفحه، ایستگاه را در فرم انتخاب کنید. از فهرست عملکردهای یک ایستگاه، همان ایستگاه برای عملکرد جدید استفاده می‌شود. |
| انبارها | `/warehouses` | دکمهٔ «خطوط تولید» در ردیف انبار، خطوط همان انبار را نشان می‌دهد. |
| خطوط تولید | `/productionLines` | دکمهٔ «ماشین‌ها» در ردیف خط، ماشین‌های همان خط را نشان می‌دهد. |
| ماشین‌ها | `/machines` | فهرست ماشین‌ها و خط تولید هر ماشین |

[تعریف منوی مهندسی عملیات](../dfi-web/src/components/general/menuConfig.js) · [صفحهٔ صورت مواد](../dfi-web/src/components/engineering/parts/parts.jsx) · [صفحهٔ ایستگاه‌های کاری](../dfi-web/src/components/engineering/workStations/workStations.jsx)

صفحهٔ «عملکردها» مجوز `EngineeringOperations` دارد. migration این مجوز را به کاربران دارای دسترسی فعال `Workstations` هم می‌دهد. پس از اعمال migration، ورود مجدد مجوز جدید را به نشست کاربر اضافه می‌کند.

## روابط و مالکیت داده

در روابط یک‌به‌چندِ زیر، هر والد می‌تواند صفر تا چند زیرمجموعه داشته باشد.

| والد | زیرمجموعه | رابطه | ستون ارتباط در پایگاه دادهٔ DFI |
| --- | --- | --- | --- |
| انبار | خط تولید | یک‌به‌چند | `prd.ProductionLine.WareHouseId` به `eng.WareHouses.Id` |
| خط تولید | ماشین | یک‌به‌چند | `prd.Machine.ProductionLineId` به `prd.ProductionLine.Id` |
| مرکز هزینه | ایستگاه کاری | یک‌به‌چند | `eng.WorkStations.CostCenterId` |
| ایستگاه کاری | عملکرد | یک‌به‌چند | `eng.Operations.WorkStationId` به `eng.WorkStations.Id` |
| مرکز هزینه | انبار | یک‌به‌چند با والد اختیاری | `eng.WareHouses.CostCenterId` |

مرجع مراکز هزینه، جدول `GNR3.CostCenter` در راهکاران است. DFI شناسهٔ مرکز هزینه را در ایستگاه یا انبار ذخیره می‌کند و برنامه پیوند بین دو پایگاه داده را با همین شناسه برقرار می‌کند. مقدار `CostCenterId` در ایستگاه اجباری و در انبار اختیاری است. [مدل مرکز هزینه](../dfi-api/Models/Rahkaran/DrajeContext.cs) · [فیلتر ایستگاه‌ها بر اساس مرکز هزینه](../dfi-api/Controllers/Engineering/WorkstationController.cs) · [خواندن مرکز هزینهٔ انبار](../dfi-api/Controllers/Engineering/WareHouseController.cs)

اتصال انبار به خط تولید، خط تولید به ماشین و ایستگاه کاری به عملکرد با کلید خارجی در پایگاه دادهٔ DFI برقرار است. [مدل خط تولید](../dfi-api/Models/Production/ProductionLine.cs) · [مدل ماشین](../dfi-api/Models/Production/Machine.cs) · [مدل عملکرد](../dfi-api/Models/Engineering/Operation.cs)

## شماتیک و عملکرد

شماتیک در فیلد `Scheme` از رکورد روش ساخت (`eng.Methods`) به‌صورت JSON ذخیره می‌شود. رابطهٔ روش ساخت و عملکرد **چندبه‌چند** است. هر روش ساخت می‌تواند چند عملکرد داشته باشد و یک عملکرد می‌تواند در چند روش ساخت استفاده شود. جدول واسط `eng.MethodOperation` هر ارتباط را با `MethodId` و `OperationId` ثبت می‌کند. [مدل روش ساخت](../dfi-api/Models/Engineering/Method.cs) · [مدل جدول واسط](../dfi-api/Models/Engineering/MethodOperation.cs)

برای افزودن گره «ایستگاه کاری» در شماتیک، ابتدا مرکز هزینه، سپس ایستگاه و بعد عملیات را انتخاب کنید. در JSON، گره از نوع `workStation` است و `itemId` آن شناسهٔ عملیات انتخابی را نگه می‌دارد. هنگام ذخیرهٔ ویرایش شماتیک، بک‌اند شناسه‌های متمایز عملیات را از گراف استخراج می‌کند و جدول واسط را با آن‌ها همگام می‌کند. [فرم انتخاب عملیات](../dfi-web/src/components/mxGraphGridEditor/component/CreateTaskNode.jsx) · [ذخیره و همگام‌سازی](../dfi-api/Controllers/Engineering/MethodsController.cs)

شماتیک می‌تواند گره «انبار» هم داشته باشد. این گره با نوع `wareHouse` و شناسهٔ انبار DFI ذخیره می‌شود. قواعد استخراج انبار نگهداری محصول از گره خروجی در راهنمای مربوط آمده است. [ویرایشگر شماتیک](../dfi-web/src/components/mxGraphGridEditor/mxGraphGridEditor.jsx) · [تشخیص انبار نگهداری محصول](product-storage-warehouse.md)

## کاربرد رابطهٔ عملکرد و ایستگاه کاری

`Operation.WorkStationId` ایستگاهی را مشخص می‌کند که عملکرد زیر آن تعریف شده است. `MethodOperation` مشخص می‌کند کدام روش‌های ساخت از آن عملکرد استفاده می‌کنند. عملکرد هنگام تعریف به ایستگاه متصل می‌شود و می‌تواند بعداً در یک یا چند شماتیک انتخاب شود.

| بخش | کاربرد `WorkStationId` |
| --- | --- |
| فهرست عملکردهای ایستگاه | دکمهٔ چرخ‌دنده در ردیف ایستگاه، مودال «فهرست عملکردهای …» را باز می‌کند. `GET /api/Engineering/Operations/GetOperations/{workStationId}` فهرست را با همین شناسه فیلتر می‌کند. هنگام ثبت عملکرد جدید، فرم شناسهٔ ایستگاه بازشده را همراه مشخصات عملکرد می‌فرستد. [مودال عملکردها](../dfi-web/src/components/engineering/operations/operations.jsx) · [کنترلر عملکردها](../dfi-api/Controllers/Engineering/OperationsController.cs) |
| انتخاب عملیات در شماتیک | بعد از انتخاب ایستگاه، `GET /api/Engineering/Operations/GetOperationsSelectList/{workStationId}` شناسه و نام عملیات‌های همان ایستگاه را برمی‌گرداند. گره پس از انتخاب، شناسهٔ عملیات را در `itemId` ذخیره می‌کند و ایستگاه از رکورد عملیات قابل بازیابی است. [فرم گره](../dfi-web/src/components/mxGraphGridEditor/component/CreateTaskNode.jsx) · [کنترلر عملکردها](../dfi-api/Controllers/Engineering/OperationsController.cs) |
| اکسل «فهرست عملیات‌های هر روش ساخت» در صورت مواد | `GET /api/Engineering/Methods/GetOperations` عملیات‌ها را از گراف روش ساختِ اصلی و فعال می‌خواند. سپس از `Operation.WorkStationId` به ایستگاه و از `WorkStation.CostCenterId` به مرکز هزینهٔ راهکاران می‌رسد. اکسل با این داده‌ها ستون‌های «نام ایستگاه»، «شماره مرکز هزینه» و «نام مرکز هزینه» را پر می‌کند. [تولید خروجی اکسل](../dfi-web/src/components/engineering/engineering.jsx) · [پرس‌وجوی گزارش](../dfi-api/Controllers/Engineering/MethodsController.cs) |

در مسیرهای بررسی‌شدهٔ محاسبهٔ دستمزد، بک‌اند عملکرد را با شناسهٔ عملیات در شماتیک یا جدول `MethodOperation` پیدا می‌کند و از زمان دستمزد، تعداد نفرات و وضعیت ماشین‌بر بودن استفاده می‌کند. در SQL نیز تابع `eng.TopOperationsOrderedByWageTime` برای هر روش ساخت عملکرد با بیشترین `WageTime` را انتخاب می‌کند. `WorkStationId` یکی از ستون‌های خروجی تابع است و تابع مصرف‌کنندهٔ `prd.PartTimesAndQuantities` زمان و تعداد نفرات را از عملکرد منتخب می‌خواند. [انتخاب عملیات برای دستمزد](../dfi-api/Controllers/CostOfGoodsSold/ComputingController.cs)

در پایگاه دادهٔ DFI، کلیدهای خارجی ایستگاه به عملکرد و عملکرد به `MethodOperation` هر دو حذف آبشاری دارند. حذف ایستگاه، عملکردهای آن و سپس ردیف‌های وابسته در جدول واسط را حذف می‌کند. ارجاع‌های عملیات داخل JSON شماتیک در فیلد `Scheme` ذخیره می‌شوند و خارج از این زنجیرهٔ حذف قرار دارند. [مسیر حذف ایستگاه](../dfi-api/Controllers/Engineering/WorkstationController.cs) · [تعریف روابط در مدل EF](../dfi-api/Migrations/Production/ProductionContextModelSnapshot.cs)
