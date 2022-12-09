// Import the necessary Java libraries
import java.awt.*;
import javax.swing.*;

public class LoginForm {
    // Create a new frame
    JFrame frame = new JFrame("Kullanıcı Giriş Sayfası");

    // Create two text fields for username and password
    JTextField usernameField = new JTextField();
    JTextField passwordField = new JPasswordField();

    // Create a label for each text field
    JLabel usernameLabel = new JLabel("Kullanıcı Adı:");
    JLabel passwordLabel = new JLabel("Şifre:");

    // Create a login button
    JButton loginButton = new JButton("Giriş");

    public LoginForm() {
        // Set the frame's layout to GridLayout
        frame.setLayout(new GridLayout(3, 2));

        // Add the labels and text fields to the frame
        frame.add(usernameLabel);
        frame.add(usernameField);
        frame.add(passwordLabel);
        frame.add(passwordField);

        // Add the login button to the frame
        frame.add(loginButton);

        // Set the size of the frame and make it visible
        frame.setSize(300, 100);
        frame.setVisible(true);
    }

    public static void main(String[] args) {
        new LoginForm();
    }
}
//Bu kod parçacığı, bir JFrame oluşturur ve içine bir kullanıcı adı ve şifre giriş alanı ekler. 
//Daha sonra, bu alanları etiketleyen birkaç etiket ve bir "Giriş" düğmesi ekler.
