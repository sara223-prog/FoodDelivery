# Food Delivery App - Project Structure

## مشروع تطبيق طلبات الطعام

### المجلدات الرئيسية:

```
app/src/main/
├── java/com/example/fooddelivery/
│   ├── MainActivity.kt                    # الشاشة الرئيسية
│   ├── navigation/
│   │   └── AppNavigation.kt              # إدارة التنقل بين الشاشات
│   ├── screens/
│   │   ├── SplashScreen.kt               # شاشة البداية (Splash)
│   │   ├── LoginScreen.kt                # شاشة تسجيل الدخول
│   │   ├── SignUpScreen.kt               # شاشة إنشاء حساب
│   │   └── HomeScreen.kt                 # الشاشة الرئيسية مع البحث
│   ├── ui/theme/
│   │   ├── Color.kt                      # تعريف الألوان
│   │   ├── Theme.kt                      # إعدادات الثيم (Material 3)
│   │   └── Type.kt                       # أنماط الخطوط
│   ├── data/
│   │   └── FoodRepository.kt             # مستودع بيانات الأطعمة
│   └── model/
│       └── Food.kt                       # نموذج بيانات الطعام
├── res/
│   └── values/
│       ├── strings.xml                   # جميع النصوص (بدون hardcode)
│       └── styles.xml                    # أنماط إضافية
```

## المميزات الرئيسية:

✅ **Splash Screen** - شاشة بداية متحركة تنتقل تلقائياً
✅ **Authentication** - تسجيل دخول وإنشاء حساب احترافي
✅ **Navigation** - نظام تنقل احترافي بين الشاشات
✅ **Search Feature** - بحث حي عن الأطباق (الميزة المبتكرة)
✅ **Material 3 Design** - واجهة حديثة وسلسة
✅ **No Hardcoding** - جميع النصوص من strings.xml
✅ **Jetpack Compose** - واجهة رسومية حديثة

## كيفية التشغيل:

1. استنسخ المشروع: `git clone https://github.com/sara223-prog/FoodDelivery.git`
2. افتح المشروع في Android Studio
3. اضغط Ctrl+F9 لبناء المشروع
4. اضغط Shift+F10 للتشغيل على محاكي أو جهاز

## الشروط المستوفاة:

- ✅ تصميم معماري احترافي (Architecture)
- ✅ استخدام res بشكل صحيح
- ✅ عدم كتابة النصوص مباشرة
- ✅ استخدام Color.kt و Theme.kt
- ✅ تطبيق مفاهيم Jetpack Compose
- ✅ ميزة خاصة (البحث الحي)
- ✅ واجهة احترافية وسلسة
