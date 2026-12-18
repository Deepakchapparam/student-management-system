import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.Scanner;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

/**
 * Student Management System - single file application.
 *
 * Run with:  java StudentManagementSystem.java      (Java 11 or later)
 * Data is saved to students.csv in the folder you run it from.
 */
public class StudentManagementSystem {

    public static void main(String[] args) {
        Path dataFile = Path.of("students.csv");
        StudentService service = new StudentService(new FileStudentRepository(dataFile));
        new ConsoleMenu(service).run();
    }

    // =====================================================================
    // MODEL
    // =====================================================================

    static class Student {
        private final String id;
        private String name;
        private String email;
        private String phone;
        private String course;
        private int marks;

        Student(String id, String name, String email, String phone, String course, int marks) {
            this.id = id;
            this.name = name;
            this.email = email;
            this.phone = phone;
            this.course = course;
            this.marks = marks;
        }

        String getId() { return id; }
        String getName() { return name; }
        String getEmail() { return email; }
        String getPhone() { return phone; }
        String getCourse() { return course; }
        int getMarks() { return marks; }

        String getGrade() {
            if (marks >= 90) return "A";
            if (marks >= 75) return "B";
            if (marks >= 60) return "C";
            if (marks >= 40) return "D";
            return "F";
        }

        String toCsv() {
            return String.join(",", id, name, email, phone, course, String.valueOf(marks));
        }

        static Student fromCsv(String line) {
            String[] p = line.split(",", -1);
            if (p.length != 6) {
                throw new IllegalArgumentException("Corrupted record in data file: " + line);
            }
            return new Student(p[0], p[1], p[2], p[3], p[4], Integer.parseInt(p[5].trim()));
        }

        @Override
        public String toString() {
            return String.format("%-8s %-20s %-25s %-12s %-15s %5d  %s",
                    id, name, email, phone, course, marks, getGrade());
        }
    }

    // =====================================================================
    // REPOSITORY (storage)
    // =====================================================================

    interface StudentRepository {
        void save(Student student);
        Optional<Student> findById(String id);
        List<Student> findAll();
        boolean deleteById(String id);
    }

    /** Stores students in a CSV file. Loads on startup and rewrites the file on every change. */
    static class FileStudentRepository implements StudentRepository {
        private final Path file;
        private final Map<String, Student> students = new LinkedHashMap<>();

        FileStudentRepository(Path file) {
            this.file = file;
            load();
        }

        private void load() {
            if (!Files.exists(file)) return;
            try (BufferedReader reader = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
                String line;
                while ((line = reader.readLine()) != null) {
                    if (line.isBlank()) continue;
                    Student s = Student.fromCsv(line);
                    students.put(s.getId(), s);
                }
            } catch (IOException e) {
                throw new UncheckedIOException("Could not read " + file, e);
            }
        }

        private void persist() {
            try (BufferedWriter writer = Files.newBufferedWriter(file, StandardCharsets.UTF_8)) {
                for (Student s : students.values()) {
                    writer.write(s.toCsv());
                    writer.newLine();
                }
            } catch (IOException e) {
                throw new UncheckedIOException("Could not write " + file, e);
            }
        }

        @Override
        public void save(Student student) {
            students.put(student.getId(), student);
            persist();
        }

        @Override
        public Optional<Student> findById(String id) {
            return Optional.ofNullable(students.get(id));
        }

        @Override
        public List<Student> findAll() {
            return new ArrayList<>(students.values());
        }

        @Override
        public boolean deleteById(String id) {
            if (students.remove(id) != null) {
                persist();
                return true;
            }
            return false;
        }
    }

    // =====================================================================
    // SERVICE (business rules)
    // =====================================================================

    static class StudentService {
        private static final Pattern ID = Pattern.compile("[A-Za-z0-9]{1,10}");
        private static final Pattern NAME = Pattern.compile("[A-Za-z][A-Za-z .'-]{1,49}");
        private static final Pattern EMAIL = Pattern.compile("^[\\w.+-]+@[\\w-]+\\.[\\w.-]+$");
        private static final Pattern PHONE = Pattern.compile("\\d{10}");

        private final StudentRepository repository;

        StudentService(StudentRepository repository) {
            this.repository = repository;
        }

        void addStudent(String id, String name, String email, String phone, String course, int marks) {
            validate(id, name, email, phone, course, marks);
            if (repository.findById(id).isPresent()) {
                throw new IllegalArgumentException("A student with ID " + id + " already exists.");
            }
            repository.save(new Student(id, name, email, phone, course, marks));
        }

        void updateStudent(String id, String name, String email, String phone, String course, int marks) {
            validate(id, name, email, phone, course, marks);
            if (repository.findById(id).isEmpty()) {
                throw new IllegalArgumentException("No student found with ID " + id + ".");
            }
            repository.save(new Student(id, name, email, phone, course, marks));
        }

        void deleteStudent(String id) {
            if (!repository.deleteById(id)) {
                throw new IllegalArgumentException("No student found with ID " + id + ".");
            }
        }

        Optional<Student> getStudent(String id) {
            return repository.findById(id);
        }

        List<Student> listStudents() {
            return repository.findAll();
        }

        List<Student> searchByName(String keyword) {
            String k = keyword.trim().toLowerCase();
            return repository.findAll().stream()
                    .filter(s -> s.getName().toLowerCase().contains(k))
                    .collect(Collectors.toList());
        }

        private void validate(String id, String name, String email, String phone, String course, int marks) {
            if (id == null || !ID.matcher(id).matches())
                throw new IllegalArgumentException("ID must be 1-10 letters or digits.");
            if (name == null || !NAME.matcher(name).matches())
                throw new IllegalArgumentException("Name must be 2-50 characters and start with a letter.");
            if (email == null || !EMAIL.matcher(email).matches())
                throw new IllegalArgumentException("Email format is invalid.");
            if (phone == null || !PHONE.matcher(phone).matches())
                throw new IllegalArgumentException("Phone must be exactly 10 digits.");
            if (course == null || course.isBlank() || course.contains(","))
                throw new IllegalArgumentException("Course is required and cannot contain commas.");
            if (marks < 0 || marks > 100)
                throw new IllegalArgumentException("Marks must be between 0 and 100.");
        }
    }

    // =====================================================================
    // UI (console menu)
    // =====================================================================

    static class ConsoleMenu {
        private final StudentService service;
        private final Scanner scanner = new Scanner(System.in);

        ConsoleMenu(StudentService service) {
            this.service = service;
        }

        void run() {
            System.out.println("=== Student Management System ===");
            boolean running = true;
            while (running) {
                printMenu();
                String choice = prompt("Choose an option: ");
                try {
                    switch (choice) {
                        case "1" -> addStudent();
                        case "2" -> updateStudent();
                        case "3" -> deleteStudent();
                        case "4" -> viewStudent();
                        case "5" -> printList(service.listStudents());
                        case "6" -> searchStudents();
                        case "0" -> running = false;
                        default -> System.out.println("Invalid option, try again.");
                    }
                } catch (IllegalArgumentException e) {
                    System.out.println("Error: " + e.getMessage());
                }
                System.out.println();
            }
            System.out.println("Goodbye!");
        }

        private void printMenu() {
            System.out.println("1. Add student");
            System.out.println("2. Update student");
            System.out.println("3. Delete student");
            System.out.println("4. View student");
            System.out.println("5. List all students");
            System.out.println("6. Search by name");
            System.out.println("0. Exit");
        }

        private void addStudent() {
            String[] f = readFields(null);
            service.addStudent(f[0], f[1], f[2], f[3], f[4], parseMarks(f[5]));
            System.out.println("Student added.");
        }

        private void updateStudent() {
            String id = prompt("Enter student ID to update: ");
            if (service.getStudent(id).isEmpty()) {
                throw new IllegalArgumentException("No student found with ID " + id + ".");
            }
            String[] f = readFields(id);
            service.updateStudent(f[0], f[1], f[2], f[3], f[4], parseMarks(f[5]));
            System.out.println("Student updated.");
        }

        private void deleteStudent() {
            String id = prompt("Enter student ID to delete: ");
            service.deleteStudent(id);
            System.out.println("Student deleted.");
        }

        private void viewStudent() {
            String id = prompt("Enter student ID: ");
            Student s = service.getStudent(id)
                    .orElseThrow(() -> new IllegalArgumentException("No student found with ID " + id + "."));
            printList(List.of(s));
        }

        private void searchStudents() {
            printList(service.searchByName(prompt("Enter name keyword: ")));
        }

        private String[] readFields(String fixedId) {
            String id = fixedId != null ? fixedId : prompt("ID: ");
            String name = prompt("Name: ");
            String email = prompt("Email: ");
            String phone = prompt("Phone (10 digits): ");
            String course = prompt("Course: ");
            String marks = prompt("Marks (0-100): ");
            return new String[]{id, name, email, phone, course, marks};
        }

        private int parseMarks(String text) {
            try {
                return Integer.parseInt(text);
            } catch (NumberFormatException e) {
                throw new IllegalArgumentException("Marks must be a whole number.");
            }
        }

        private String prompt(String message) {
            System.out.print(message);
            return scanner.nextLine().trim();
        }

        private void printList(List<Student> students) {
            if (students.isEmpty()) {
                System.out.println("No students found.");
                return;
            }
            System.out.printf("%-8s %-20s %-25s %-12s %-15s %5s  %s%n",
                    "ID", "Name", "Email", "Phone", "Course", "Marks", "Grade");
            students.forEach(System.out::println);
        }
    }
}
