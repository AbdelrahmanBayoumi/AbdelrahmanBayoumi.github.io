# Arabic Text Rendering Issues in JavaFX

_Published on June 28, 2023_

Arabic text can appear disconnected in some JavaFX applications. This rendering problem was observed on JDK 8u221; the fix shown below was tested on that version.

## Example:
To illustrate the impact of these changes, let's consider an example where Arabic text is rendered incorrectly with spaces between the characters. Here is an image demonstrating the incorrect rendering:

![Incorrect rendering of Arabic text with spaces](/images/blog/arabic-text-rendering-javafx-incorrect.png)

After applying the suggested solution, the Arabic text will be rendered correctly. Here is an image showcasing the corrected rendering:


![Correct rendering of Arabic text](/images/blog/arabic-text-rendering-javafx-correct.png)

## Solution:
To resolve Arabic text rendering issues in JavaFX, we can follow these steps:

### 1- Enable Arabic text shaping:
To fix this issue on JDK 8u221, set the system property `prism.text` to `t2k` before JavaFX starts, as shown here:

```java
System.setProperty("prism.text", "t2k");
```

### 2- Configure font rendering settings:
This turns off LCD (subpixel) text smoothing and switches to grayscale anti-aliasing. Anti-aliasing itself stays on.

```java
System.setProperty("prism.lcdtext", "false");
System.setProperty("prism.text", "t2k");
```


It's important to note that these settings need to be applied before launching your JavaFX application.


### Where to put these configurations
Remember to apply these settings before launching your JavaFX application to ensure the desired rendering behavior. With these changes in place, you can provide a better user experience for Arabic-speaking users and enhance the localization capabilities of your JavaFX applications.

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

### This is a full example of the Main Class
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
