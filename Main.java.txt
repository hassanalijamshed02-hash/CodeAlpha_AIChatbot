
import java.util.Scanner;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.println("================================");
        System.out.println("       JAVA AI CHATBOT");
        System.out.println("================================");
        System.out.println("Bot: Hello! Welcome to Java Chatbot.");
        System.out.println("Bot: My name is CodeBot.");
        System.out.println("Bot: Type 'bye' to exit.");

        while (true) {

            System.out.print("\nYou: ");
            String message = sc.nextLine().toLowerCase().trim();

            if (message.equals("bye") || message.equals("exit")) {
                System.out.println("Bot: Goodbye! Have a nice day.");
                break;
            }

            else if (message.contains("hello") ||
                     message.contains("hi") ||
                     message.contains("hey")) {
                System.out.println("Bot: Hello! How can I help you?");
            }

            else if (message.contains("your name")) {
                System.out.println("Bot: My name is CodeBot.");
            }

            else if (message.contains("how are you")) {
                System.out.println("Bot: I am fine! Thank you for asking.");
            }

            else if (message.contains("time")) {
                LocalDateTime now = LocalDateTime.now();
                DateTimeFormatter format =
                        DateTimeFormatter.ofPattern("hh:mm a");
                System.out.println("Bot: Current time is " + now.format(format));
            }

            else if (message.contains("date") ||
                     message.contains("today")) {
                LocalDateTime now = LocalDateTime.now();
                DateTimeFormatter format =
                        DateTimeFormatter.ofPattern("dd-MM-yyyy");
                System.out.println("Bot: Today's date is " + now.format(format));
            }

            else if (message.contains("java")) {
                System.out.println("Bot: Java is a popular programming language.");
            }

            else if (message.contains("thank")) {
                System.out.println("Bot: You're welcome!");
            }

            else if (message.contains("help")) {
                System.out.println("Bot: You can ask me about:");
                System.out.println("- My name");
                System.out.println("- Time and date");
                System.out.println("- Java");
                System.out.println("- Greetings");
            }

            else {
                System.out.println("Bot: Sorry, I don't understand that.");
                System.out.println("Bot: Type 'help' to see what I can answer.");
            }
        }

        sc.close();
    }
}
