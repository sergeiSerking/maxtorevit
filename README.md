# MaxToRevit — 3ds Max to Autodesk Revit Batch Family Converter (.RFA)

**Official website & free trial (5 models):** https://sergeiserking.github.io/maxtorevit/

**MaxToRevit** is a commercial plugin for **Autodesk 3ds Max (2020–2027)** and **Autodesk Revit (2022–2027)** that converts heavy 3D furniture, lighting, plumbing, and decor models (from 3ddd, 3dsky, Evermotion, etc.) into clean, lightweight, native Revit families (`.rfa`) in 2 clicks.

---

## Key Features (EN)
- **Zero black triangulation lines:** Uses native C++ edge hiding and automatic Smart Chunking (safely splits 700,000+ polygon meshes under the 32,767-vertex DWG/DXF limit without export errors).
- **True 24-bit Corona & V-Ray color transfer:** Automatically evaluates diffuse colors, textures (average color with Gamma 2.2), and glass transparency, binding exact RGB materials to Revit subcategories without AutoCAD ACI color distortion.
- **Clean 2D floor plans & instant dimensioning (`DI` / `AL`):** Automatically adds 6 invisible bounding-box Reference Planes inside every family so curved sofas and decor snap effortlessly to dimensions and walls.
- **Baked world-space transforms (`snapshotAsMesh`):** Prevents detached parts caused by shifted pivots, negative scale, or nested groups.
- **Batch workflow:** Export and import 15–20 models at once with Revit category assignment (`Furniture`, `Lighting`, `Plumbing`, `Generic Models`, etc.).
- **Lifetime license & offline mode:** Free 5-model trial, then one-time lifetime license (Personal 1 PC / Studio 3 PCs).

---

## Возможности плагина (RU)
**MaxToRevit** решает главные проблемы ручного переноса моделей с **3ddd / 3dsky / Evermotion** из **3ds Max** в **Autodesk Revit**:
- **Ноль чёрной сетки треугольников** — чистые «Скрытые линии» и аккуратные планы этажей без триангуляции.
- **Умная оптимизация + Smart Chunking** — пресеты полигонажа (`20k / 40k / 80k / 150k / 100%`) и автоматическая нарезка сверхтяжёлых моделей (700 000+ полигонов) без ошибок лимита вершин DXF.
- **Точный перенос цветов из Corona и V-Ray** — корректная передача оттенков, текстур (Gamma 2.2) и прозрачности стекла без искажений палитры AutoCAD, плюс Белый режим для чертежей и переключатель «Чёрные грани».
- **Опорные плоскости для размеров (`DI`) и выравнивания (`AL`)** — 6 невидимых габаритных плоскостей внутри каждого семейства.
- **Пакетный режим** — перенос целой комнаты или сета из 16+ предметов декора за один проход.
- **Бесплатный триал на 5 моделей** — без регистрации и привязки карты.

### Совместимость
- **Autodesk 3ds Max:** 2020, 2021, 2022, 2023, 2024, 2025, 2026, 2027
- **Autodesk Revit:** 2022, 2023, 2024, 2025, 2026, 2027
- **ОС:** Windows 10 / 11 (64-bit)

### Ссылки
- Сайт и бесплатный триал: https://sergeiserking.github.io/maxtorevit/
- Поддержка: maxtorevit.support@gmail.com
