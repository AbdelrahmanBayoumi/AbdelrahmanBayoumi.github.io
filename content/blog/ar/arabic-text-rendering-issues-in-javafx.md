# مشكلات عرض النص العربي في JavaFX

_نُشر في 28 يونيو 2023_

قد تظهر الحروف العربية منفصلة في بعض تطبيقات JavaFX. لوحظت مشكلة العرض هذه على JDK 8u221، واختُبر الحل الموضح أدناه على هذا الإصدار.

## مثال:
تُظهر الصورة التالية الحروف العربية منفصلة قبل الإصلاح:

![عرض غير صحيح للنص العربي مع مسافات بين الحروف](/images/blog/arabic-text-rendering-javafx-incorrect.png)

بعد تطبيق الحل المقترح، تظهر الحروف متصلة على النحو الصحيح. وتعرض الصورة التالية النتيجة بعد الإصلاح:

![عرض صحيح للنص العربي](/images/blog/arabic-text-rendering-javafx-correct.png)

## الحل:
لمعالجة مشكلة عرض النص العربي في JavaFX، اتبع الخطوات التالية:

### 1- معالجة أشكال الحروف العربية (Text Shaping):
لإصلاح هذه المشكلة على JDK 8u221، اضبط خاصية النظام `prism.text` على القيمة `t2k` قبل بدء JavaFX، كما في المقطع التالي:

```java
System.setProperty("prism.text", "t2k");
```

### 2- ضبط إعدادات عرض الخطوط:
يعطّل هذا الإعداد تنعيم النص بطريقة LCD (وحدات البكسل الفرعية) ويستخدم التنعيم الرمادي بدلًا منه. التنعيم نفسه لا يتوقف.

```java
System.setProperty("prism.lcdtext", "false");
System.setProperty("prism.text", "t2k");
```


طبّق هذه الإعدادات قبل تشغيل تطبيق JavaFX.

### أين نضع هذه الإعدادات؟
اضبط هذه الخصائص قبل تهيئة JavaFX. يوضح المثال وضعها داخل `main` قبل استدعاء `launch(args)`.

```java
public static void main(String[] args) {
    // Fix Arabic letters in JavaFX
    System.setProperty("prism.lcdtext", "false");
    System.setProperty("prism.text", "t2k");
    // Launch the JavaFX application
    launch(args);
}
```

------

### مثال كامل للكلاس `Main`
```java
import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.geometry.Pos;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;

public class Main extends Application {

    @Override
    public void start(Stage primaryStage) {
        // Create a label
        Label labelArabic = new Label("هذا نص عربي للتجربة");
        labelArabic.setStyle("-fx-font-size: 70px;-fx-font-weight: bold;");

        // Create a VBox as the root node
        VBox vBox = new VBox(labelArabic);
        vBox.setAlignment(Pos.CENTER);
        vBox.setPadding(new Insets(50));
        vBox.setSpacing(20);
        // Create a scene and place it in the stage
        primaryStage.setScene(new Scene(vBox));
        // show the stage
        primaryStage.show();
    }

    public static void main(String[] args) {
        // Fix Arabic letters in JavaFX
        System.setProperty("prism.lcdtext", "false");
        System.setProperty("prism.text", "t2k");
        // Launch the JavaFX application
        launch(args);
    }

}
```
