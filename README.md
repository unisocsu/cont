# Keyboard Addon – בועה צפה מעל שאר האפליקציות

אפליקציית Android ניסיונית (חבילה `com.example.keyboardaddon`) שמציגה **בועה צפה** (`FloatingBubbleService`) מעל שאר האפליקציות ומאפשרת להפעיל אותה כדוגמת שירות נגישות.

## מה האפליקציה עושה

- **MainActivity** – שני דברים עיקריים:
  - פתיחת מסך הגדרות הנגישות של המערכת, כדי להפעיל את האפליקציה כשירות נגישות (`BIND_ACCESSIBILITY_SERVICE`).
  - בקשת הרשאת הצגה מעל אפליקציות אחרות (`SYSTEM_ALERT_WINDOW`) והפעלת השירות.
- **FloatingBubbleService** – שירות רקע שמציג באמצעות `WindowManager` בועה צפה (`bubble_layout`) מעל כל האפליקציות.
- **הצהרת שירות נגישות** – `accessibility_service_config.xml` מגדיר את השירות כ-accessibility service, גם אם הלוגיקה בפועל היא של חלון צף.

## מבנה

| קובץ | תפקיד |
|---|---|
| `app/src/main/java/com/example/keyboardaddon/MainActivity.java` | מסך הבקרה ובקשות ההרשאה |
| `.../FloatingBubbleService.java` | הצגת הבועה הצפה |
| `app/src/main/res/layout/bubble_layout.xml` | עיצוב הבועה |
| `app/src/main/res/xml/accessibility_service_config.xml` | קונפיגורציית שירות הנגישות |
| `.github/workflows/main.yml` | בנייה עם Gradle 8.4 והעלאת APK כ-Artifact בשם `debug-apk` |

## בנייה

`Actions → Build Debug APK` או פתיחה ב-Android Studio.
