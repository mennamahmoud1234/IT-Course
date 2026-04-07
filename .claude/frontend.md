# Frontend Skill — HTML & CSS

## قواعد الكود

### Structure
- ملف واحد بالإفتراضي: HTML + CSS + JS كلهم في نفس الملف
- ابدأ دايمًا بـ:
```html
<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
```

### CSS Variables
استخدم دايمًا CSS variables:
```css
:root {
  --primary: #...;
  --bg: #...;
  --text: #...;
  --radius: 12px;
  --spacing: 1rem;
}
```

### Typography
- استخدم Google Fonts دايمًا — مش Arial أو system fonts
- Pair خطين: واحد للعناوين + واحد للنص
- مثال: `Playfair Display` + `DM Sans`

### Responsive
- Mobile-first بالأساس
- Breakpoints:
```css
@media (min-width: 768px)  { /* Tablet  */ }
@media (min-width: 1200px) { /* Desktop */ }
```

### Animations
- Hover effects على الأزرار والـ cards
- Entrance animations بـ `@keyframes` + `animation-delay`
- لا تبالغ — animation واحدة مضبوطة أحسن من كتير

## Design Thinking
قبل ما تكتب كود، فكّر في:
- **الهدف**: إيه الغرض من الصفحة؟
- **الـ Aesthetic**: اختار اتجاه واضح (minimal / bold / glassmorphism / editorial...)
- **اللي هيخليها مميزة**: حاجة واحدة الزائر هيفضل فاكرها

## ❌ تجنب
- Generic fonts: Arial, Roboto, Inter
- Purple gradients على white backgrounds
- Layouts تقليدية بدون طابع خاص
