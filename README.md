import java.util.*;

class User {
    String username;
    String password;
    String fullName;

    User(String username, String password, String fullName) {
        this.username = username;
        this.password = password;
        this.fullName = fullName;
    }
}

class OnlineExamSystem {

    Scanner sc = new Scanner(System.in);
    User user;

    // Sample MCQs
    String[] questions = {
        "1. Which of the following is a Java keyword?",
        "2. Java is:",
        "3. Which OOP concept is used to hide internal details?",
        "4. Which of these is not a Java feature?"
    };

    String[][] options = {
        {"A. class", "B. then", "C. goto", "D. if"},
        {"A. Platform dependent", "B. Platform independent", "C. Not secure", "D. Low level"},
        {"A. Abstraction", "B. Inheritance", "C. Polymorphism", "D. Overloading"},
        {"A. Architectural Neutral", "B. Dynamic", "C. Use of pointers", "D. Object Oriented"}
    };

    char[] answers = {'A', 'B', 'A', 'C'};

    char[] userAnswers = new char[questions.length];

    int examTime = 60; // 60 seconds timer

    // LOGIN FUNCTION
    public boolean login() {
        System.out.print("Enter Username: ");
        String u = sc.nextLine();

        System.out.print("Enter Password: ");
        String p = sc.nextLine();

        if (u.equals(user.username) && p.equals(user.password)) {
            System.out.println("\nLogin Successful!");
            return true;
        } else {
            System.out.println("\nInvalid Login Credentials!");
            return false;
        }
    }

    // UPDATE PROFILE
    public void updateProfile() {
        System.out.print("\nEnter new full name: ");
        user.fullName = sc.nextLine();

        System.out.print("Enter new password: ");
        user.password = sc.nextLine();

        System.out.println("\nProfile Updated Successfully!");
    }

    // EXAM WITH TIMER + AUTO SUBMIT
    public void startExam() {
        System.out.println("\nExam Started. You have " + examTime + " seconds.");

        Timer timer = new Timer();
        timer.schedule(new TimerTask() {
            public void run() {
                System.out.println("\n\n⏰ TIME UP! Auto-submitting your exam...");
                showResult();
                System.exit(0);
            }
        }, examTime * 1000);

        for (int i = 0; i < questions.length; i++) {
            System.out.println("\n" + questions[i]);
            for (String opt : options[i]) {
                System.out.println(opt);
            }

            System.out.print("Enter your answer (A/B/C/D): ");
            userAnswers[i] = Character.toUpperCase(sc.next().charAt(0));
        }

        timer.cancel();
        showResult();
    }

    // RESULT CALCULATION
    public void showResult() {
        int score = 0;

        for (int i = 0; i < answers.length; i++) {
            if (userAnswers[i] == answers[i]) {
                score++;
            }
        }

        System.out.println("\n===== EXAM RESULT =====");
        System.out.println("Correct Answers: " + score + "/" + answers.length);
        System.out.println("Your Score: " + (score * 25) + "%");
        System.out.println("=======================");
    }

    // MAIN MENU
    public void menu() {
        while (true) {
            System.out.println("\n===== ONLINE EXAM MENU =====");
            System.out.println("1. Update Profile");
            System.out.println("2. Start Exam");
            System.out.println("3. Logout");
            System.out.print("Choose an option: ");

            int choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {
                case 1: updateProfile(); break;
                case 2: startExam(); break;
                case 3:
                    System.out.println("Logged Out Successfully.");
                    return;
                default:
                    System.out.println("Invalid Option!");
            }
        }
    }
}

public class OnlineExamination {
    public static void main(String[] args) {

        OnlineExamSystem exam = new OnlineExamSystem();

        // Create default user
        exam.user = new User("student", "1234", "Default User");

        System.out.println("===== ONLINE EXAMINATION SYSTEM =====");

        if (exam.login()) {
            exam.menu();
        }
    }
}
