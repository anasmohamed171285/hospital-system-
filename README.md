/*
    Hospital Management System
    --------------------------
    A simple C++ console application (OOP) for managing patients and doctors.

    Features:
      1. Add Patient
      2. Display All Patients
      3. Search Patient (by name or ID)
      4. Assign Doctor (based on illness/department)
      5. Delete Patient Record
      6. Exit

    Compile:
      g++ -std=c++17 -o hms HospitalManagementSystem.cpp
    Run:
      ./hms
*/

#include <iostream>
#include <vector>
#include <string>
#include <algorithm>
#include <limits>

using namespace std;

// ------------------------------------------------------------
// Class: Patient
// Represents a single patient with ID, name, age, gender,
// illness, and assigned doctor (if any).
// ------------------------------------------------------------
class Patient {
private:
    int id;
    string name;
    int age;
    string gender;
    string illness;
    string assignedDoctor; // empty if none assigned

public:
    Patient(int id, const string& name, int age, const string& gender, const string& illness)
        : id(id), name(name), age(age), gender(gender), illness(illness), assignedDoctor("") {}

    int getId() const { return id; }
    string getName() const { return name; }
    int getAge() const { return age; }
    string getGender() const { return gender; }
    string getIllness() const { return illness; }
    string getAssignedDoctor() const { return assignedDoctor; }

    void assignDoctor(const string& doctorName) {
        assignedDoctor = doctorName;
    }

    static bool equalsIgnoreCase(const string& a, const string& b) {
        if (a.size() != b.size()) return false;
        for (size_t i = 0; i < a.size(); ++i) {
            if (tolower(a[i]) != tolower(b[i])) return false;
        }
        return true;
    }

    void display() const {
        cout << "ID: " << id
             << " | Name: " << name
             << " | Age: " << age
             << " | Gender: " << gender
             << " | Illness: " << illness
             << " | Doctor: " << (assignedDoctor.empty() ? "Not Assigned" : assignedDoctor)
             << endl;
    }
};

// ------------------------------------------------------------
// Class: Doctor
// Represents a doctor with a name and department/specialty.
// Used as a simple lookup to suggest doctors based on illness.
// ------------------------------------------------------------
class Doctor {
private:
    string name;
    string department; // e.g., Cardiology, General, Orthopedics

public:
    Doctor(const string& name, const string& department)
        : name(name), department(department) {}

    string getName() const { return name; }
    string getDepartment() const { return department; }

    void display() const {
        cout << "Dr. " << name << " | Department: " << department << endl;
    }
};

// ------------------------------------------------------------
// Class: Hospital
// Manages patients and doctors: add, search, display, assign, delete.
// ------------------------------------------------------------
class Hospital {
private:
    vector<Patient> patients;
    vector<Doctor> doctors;
    int nextId;

public:
    Hospital() : nextId(1) {
        // Pre-populate a small roster of doctors for assignment lookups.
        doctors.push_back(Doctor("Ahmed Hassan", "General Medicine"));
        doctors.push_back(Doctor("Sara Mostafa", "Cardiology"));
        doctors.push_back(Doctor("Omar Khaled", "Orthopedics"));
        doctors.push_back(Doctor("Mona Adel", "Pediatrics"));
        doctors.push_back(Doctor("Youssef Ibrahim", "Neurology"));
        doctors.push_back(Doctor("Laila Tarek", "Dermatology"));
    }

    // ---- Add Patient ----
    void addPatient() {
        string name, gender, illness;
        int age;

        cout << "Enter patient name: ";
        getline(cin, name);
        if (name.empty()) {
            cout << "Name cannot be empty. Patient not added.\n";
            return;
        }

        cout << "Enter patient age: ";
        while (!(cin >> age) || age <= 0) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid age. Please enter a positive number: ";
        }
        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        cout << "Enter patient gender: ";
        getline(cin, gender);
        if (gender.empty()) gender = "Not specified";

        cout << "Enter patient illness: ";
        getline(cin, illness);
        if (illness.empty()) illness = "Not specified";

        Patient newPatient(nextId, name, age, gender, illness);
        patients.push_back(newPatient);
        cout << "Patient added successfully! Assigned ID: " << nextId << endl;
        nextId++;
    }

    // ---- Find patient by ID ----
    Patient* findById(int id) {
        for (auto& p : patients) {
            if (p.getId() == id) return &p;
        }
        return nullptr;
    }

    // ---- Find patient(s) by name (case-insensitive) ----
    vector<int> findByName(const string& name) {
        vector<int> matches;
        for (size_t i = 0; i < patients.size(); ++i) {
            if (Patient::equalsIgnoreCase(patients[i].getName(), name)) {
                matches.push_back((int)i);
            }
        }
        return matches;
    }

    // ---- Helper: let user select a patient by ID or Name ----
    Patient* selectPatient() {
        if (patients.empty()) {
            cout << "No patients registered in the system.\n";
            return nullptr;
        }

        cout << "Search patient by (1) ID or (2) Name? ";
        int choice;
        if (!(cin >> choice)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid input.\n";
            return nullptr;
        }
        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        if (choice == 1) {
            cout << "Enter patient ID: ";
            int id;
            if (!(cin >> id)) {
                cin.clear();
                cin.ignore(numeric_limits<streamsize>::max(), '\n');
                cout << "Invalid ID.\n";
                return nullptr;
            }
            cin.ignore(numeric_limits<streamsize>::max(), '\n');

            Patient* p = findById(id);
            if (!p) cout << "No patient found with ID " << id << ".\n";
            return p;
        } else if (choice == 2) {
            cout << "Enter patient name: ";
            string name;
            getline(cin, name);

            vector<int> matches = findByName(name);
            if (matches.empty()) {
                cout << "No patient found with name \"" << name << "\".\n";
                return nullptr;
            } else if (matches.size() == 1) {
                return &patients[matches[0]];
            } else {
                cout << "Multiple patients found with that name:\n";
                for (int idx : matches) {
                    patients[idx].display();
                }
                cout << "Please enter the exact ID of the patient you mean: ";
                int id;
                if (!(cin >> id)) {
                    cin.clear();
                    cin.ignore(numeric_limits<streamsize>::max(), '\n');
                    cout << "Invalid ID.\n";
                    return nullptr;
                }
                cin.ignore(numeric_limits<streamsize>::max(), '\n');
                Patient* p = findById(id);
                if (!p) cout << "No patient found with that ID.\n";
                return p;
            }
        } else {
            cout << "Invalid choice.\n";
            return nullptr;
        }
    }

    // ---- Display All Patients ----
    void displayAllPatients() const {
        if (patients.empty()) {
            cout << "No patients registered in the system.\n";
            return;
        }
        cout << "\n================== Patient List ==================\n";
        for (const auto& p : patients) {
            p.display();
        }
        cout << "====================================================\n";
    }

    // ---- Search Patient ----
    void searchPatient() {
        Patient* p = selectPatient();
        if (!p) return;

        cout << "\n----- Patient Record Found -----\n";
        p->display();
    }

    // ---- Assign Doctor to Patient ----
    void assignDoctorToPatient() {
        Patient* p = selectPatient();
        if (!p) return;

        // Suggest doctors based on a simple keyword match against illness/department.
        cout << "\nPatient's illness: " << p->getIllness() << endl;
        cout << "Available doctors:\n";
        for (size_t i = 0; i < doctors.size(); ++i) {
            cout << (i + 1) << ". ";
            doctors[i].display();
        }

        // Simple suggestion: look for a department name contained in the illness text.
        int suggestedIdx = -1;
        for (size_t i = 0; i < doctors.size(); ++i) {
            string dept = doctors[i].getDepartment();
            string illnessLower = p->getIllness();
            string deptLower = dept;
            transform(illnessLower.begin(), illnessLower.end(), illnessLower.begin(), ::tolower);
            transform(deptLower.begin(), deptLower.end(), deptLower.begin(), ::tolower);
            if (illnessLower.find(deptLower) != string::npos) {
                suggestedIdx = (int)i;
                break;
            }
        }
        if (suggestedIdx != -1) {
            cout << "Suggested doctor based on illness: ";
            doctors[suggestedIdx].display();
        }

        cout << "Enter the number of the doctor to assign (or 0 to cancel): ";
        int choice;
        if (!(cin >> choice)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid input.\n";
            return;
        }
        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        if (choice == 0) {
            cout << "Assignment cancelled.\n";
            return;
        }
        if (choice < 1 || choice > (int)doctors.size()) {
            cout << "Invalid doctor selection.\n";
            return;
        }

        p->assignDoctor(doctors[choice - 1].getName());
        cout << "Dr. " << doctors[choice - 1].getName() << " has been assigned to "
             << p->getName() << ".\n";
    }

    // ---- Delete Patient Record ----
    void deletePatient() {
        if (patients.empty()) {
            cout << "No patients registered in the system.\n";
            return;
        }

        cout << "Search patient to delete by (1) ID or (2) Name? ";
        int choice;
        if (!(cin >> choice)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid input.\n";
            return;
        }
        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        if (choice == 1) {
            cout << "Enter patient ID: ";
            int id;
            if (!(cin >> id)) {
                cin.clear();
                cin.ignore(numeric_limits<streamsize>::max(), '\n');
                cout << "Invalid ID.\n";
                return;
            }
            cin.ignore(numeric_limits<streamsize>::max(), '\n');

            auto it = find_if(patients.begin(), patients.end(), [&](const Patient& p) {
                return p.getId() == id;
            });
            if (it == patients.end()) {
                cout << "No patient found with ID " << id << ".\n";
                return;
            }
            cout << "Deleted patient record: " << it->getName() << " (ID: " << it->getId() << ")\n";
            patients.erase(it);
        } else if (choice == 2) {
            cout << "Enter patient name: ";
            string name;
            getline(cin, name);

            vector<int> matches = findByName(name);
            if (matches.empty()) {
                cout << "No patient found with name \"" << name << "\".\n";
                return;
            } else if (matches.size() == 1) {
                cout << "Deleted patient record: " << patients[matches[0]].getName()
                     << " (ID: " << patients[matches[0]].getId() << ")\n";
                patients.erase(patients.begin() + matches[0]);
            } else {
                cout << "Multiple patients found with that name:\n";
                for (int idx : matches) {
                    patients[idx].display();
                }
                cout << "Please enter the exact ID of the patient to delete: ";
                int id;
                if (!(cin >> id)) {
                    cin.clear();
                    cin.ignore(numeric_limits<streamsize>::max(), '\n');
                    cout << "Invalid ID.\n";
                    return;
                }
                cin.ignore(numeric_limits<streamsize>::max(), '\n');

                auto it = find_if(patients.begin(), patients.end(), [&](const Patient& p) {
                    return p.getId() == id;
                });
                if (it == patients.end()) {
                    cout << "No patient found with that ID.\n";
                    return;
                }
                cout << "Deleted patient record: " << it->getName() << " (ID: " << it->getId() << ")\n";
                patients.erase(it);
            }
        } else {
            cout << "Invalid choice.\n";
        }
    }
};

// ------------------------------------------------------------
// Helper: Display the main menu
// ------------------------------------------------------------
void displayMenu() {
    cout << "\n========== Hospital Management System ==========\n";
    cout << "1. Add Patient\n";
    cout << "2. Display All Patients\n";
    cout << "3. Search Patient\n";
    cout << "4. Assign Doctor\n";
    cout << "5. Delete Patient Record\n";
    cout << "6. Exit\n";
    cout << "==================================================\n";
    cout << "Enter your choice: ";
}

// ------------------------------------------------------------
// Main Program
// ------------------------------------------------------------
int main() {
    Hospital hospital;
    int choice;
    bool running = true;

    cout << "Welcome to the Hospital Management System!\n";

    while (running) {
        displayMenu();

        if (!(cin >> choice)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid input. Please enter a number between 1 and 6.\n";
            continue;
        }
        cin.ignore(numeric_limits<streamsize>::max(), '\n'); // clear leftover newline

        switch (choice) {
            case 1:
                hospital.addPatient();
                break;
            case 2:
                hospital.displayAllPatients();
                break;
            case 3:
                hospital.searchPatient();
                break;
            case 4:
                hospital.assignDoctorToPatient();
                break;
            case 5:
                hospital.deletePatient();
                break;
            case 6:
                cout << "Exiting program. Goodbye!\n";
                running = false;
                break;
            default:
                cout << "Invalid choice. Please select an option between 1 and 6.\n";
        }
    }

    return 0;
}
