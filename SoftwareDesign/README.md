<div align="center">

# 🏛️ Software Modeling & UML Architecture Hub
### Modern Interactive Visualizer & Specification Suite for Object-Oriented Software Engineering

[![Live Demo](https://img.shields.io/badge/GitHub%20Pages-Live%20Demo-6366f1?style=for-the-badge&logo=github&logoColor=white)](https://Mohit-65-islam.github.io/SoftwareDesign/)
[![Author](https://img.shields.io/badge/Author-MOHITUL%20ISLAM-06b6d4?style=for-the-badge&logo=codeforces&logoColor=white)](https://github.com/Mohit-65-islam)
[![Student ID](https://img.shields.io/badge/ID-IT24065-10b981?style=for-the-badge&logo=v&logoColor=white)]()
[![Institution](https://img.shields.io/badge/MBSTU-Dept.%20of%20ICT-f59e0b?style=for-the-badge&logo=google-classroom&logoColor=white)](https://mbstu.ac.bd)

<p align="center">
  <b>A comprehensive, interactive web portal presenting Unified Modeling Language (UML) specifications, architectural design patterns, dynamic collaboration models, and formal use case specifications.</b>
</p>

[Explore Live Demo](https://Mohit-65-islam.github.io/SoftwareDesign/) • [Key Features](#-key-features) • [UML Modules](#-covered-uml-modules) • [Deployment](#-github-pages-deployment-guide) • [Academic Context](#-academic--curricular-context)

</div>

---

## 👨‍💻 Academic & Curricular Context

| Attribute | Details |
| :--- | :--- |
| **Developer / Author** | **MOHITUL ISLAM** |
| **Student ID** | **IT24065** |
| **Academic Session** | 2023–24 |
| **Department** | Department of Information and Communication Technology (ICT) |
| **Faculty & University** | Faculty of Science, Mawlana Bhashani Science and Technology University (MBSTU) |
| **Course Title** | **Software Engineering and Project Management** |
| **Supervised By** | **Dr. Ziaur Rahman**, Professor, Department of ICT, MBSTU |
| **Textbook Reference** | Lethbridge & Laganière, *Object-Oriented Software Engineering: Practical Software Development using UML and Java*, McGraw-Hill, 2005 |
| **Slide Material Source** | Prof. Vassilios Zarras, *Software Engineering Resource Base*, University of Ioannina |

---

## 🌟 Key Features & What Makes This Project Stand Out

Unlike standard static HTML pages or slide decks, this project was developed as a modern, production-grade portfolio application:

1. **🎨 High-End Design System:**
   - **Persistent Dual Theme:** Instant dark / light theme switcher powered by CSS custom properties and saved to `localStorage`.
   - **Glassmorphic Navigation Bar:** Frosted glass topbar with instant real-time search filtering across all 7 modules.
   - **Specimen Showcase Architecture:** Eliminates awkward diagram overlapping by presenting associations in clean, dedicated cards with horizontal `direction LR` alignment.

2. **⚡ Bulletproof Mermaid 10+ Rendering Engine:**
   - Interactive SVG diagrams with custom pill-badge edge labels and rounded class compartments.
   - **Off-Screen Layout Mechanics:** Prevents SVG zero-width bugs by replacing `display: none` with non-blocking CSS visibility.
   - Per-diagram utility controls: **Copy Mermaid Source**, **Toggle Code View**, and **Fullscreen Modal Preview**.

3. **☕ Production Java OOP Implementation Mappings:**
   - Direct side-by-side Java code showing how Aggregation (shared reference), Composition (exclusive ownership), Interface contracts, and Sequence method dispatches translate into robust Java source.

4. **🏆 Interactive UML Knowledge Self-Check Quiz:**
   - Built-in 8-question interactive assessment with dynamic score tracking, instant validation, and explanatory feedback.

---

## 📚 Covered UML Modules

The hub thoroughly covers the complete curriculum across 7 core structural and behavioral UML diagram types:

### 1. 🎯 Use Case Diagrams (Requirements Engineering)
- **Core Elements:** Actors, System Boundary, Use Cases, Communication Relationships.
- **Mail Order System Case Study (Figure 4.6):** `Customer`, `Shipping Company`, and `Dispatcher` interacting with `PlaceOrder`, `CancelOrder`, `CheckOrderStatus`, `SendCatalog`, and `ShipProduct`.
- **Formal Use Case Specifications:** Structured table templates for `PayVAT (UC1)` and `ManageBasket (UC10)`.
- **Branching in Two Ways:**
  - *Normal Process Branching:* Inline decision diamonds (e.g. empty shopping basket check in `DisplayBasket`).
  - *Alternative Flows:* Asynchronous/exceptional exits that can trigger at any moment (user abandons basket / logs out).
- **Loops in Use Cases:** Rare `for` (iterating over search results in `FindProduct`) and `while` constructs (`ShowCompanyDetails`).

### 2. 📦 Package Diagrams (Architectural Modeling)
- **Subsystem Decomposition:** Grouping classes and components into cohesive architectural layers.
- **AddressBook MVC Architecture (Slide 8):**
  - `«subsystem» AddressBookView`
  - `«subsystem» AddressBookControl`
  - `«subsystem» AddressBookModel`
- **Dependency Semantics (`A ..> B`):** Explicit modeling of how changes in provider package `B` impact consumer package `A`.

### 3. 🧩 Class Diagrams & OOP Foundations
- **3-Compartment Class Anatomy:** `Name`, `Attributes`, and `Operations` with visibility modifiers (`+`, `-`, `#`, `~`) and formal signatures (`operationName(param: type): returnType`).
- **Specimen Showcase Grid for Associations & Multiplicities (Slides 11–14):**
  - `Employee [*] -- worksFor -- [1] Company` (Many-to-One)
  - `AdministrativeAssistant [*] -- supervisor -- [1..*] Manager` (One-or-More)
  - `Office [0..1] -- allocatedTo -- [*] Employee` (Optional Zero-or-One)
  - `Person [0,3..8] -- boardMember -- [*] BoardOfDirectors` (Discrete Range Set)
  - `Course [*] -- prerequisite -- [*] Course` (Reflexive Association)
  - `Day [1] --> [*] Note` (Directionality / Uni-directional Navigation)
- **Aggregation vs. Composition Deep Dive:**
  - **Aggregation (`o--` White Diamond):** Weak part-whole (`isPartOf`) with shared parts (e.g., `Order` and `Company` sharing an `Address`).
  - **Composition (`*--` Black Diamond):** Strong exclusive ownership with bound lifecycle (e.g., `Building` creating its own `Room` instances).
- **Generalization & Interfaces:**
  - Discriminator labels (e.g. `habitat` -> `AquaticAnimal` vs. `LandAnimal`).
  - Interface contracts (unrelated entities `Employee` and `ATM` realizing `Cashier`).

### 4. ⏱️ Sequence Diagrams (Temporal Collaboration)
- **Lifelines & Activations:** Chronological message exchanges with activation rectangles indicating method execution duration.
- **Course Registration Scenario (`requestToRegister`):** Verification of prerequisites between `:GUI`, `:CourseSection`, `:Course`, `aStudent:Student`, and `:Registration`.
- **Interaction Frames / Combined Fragments:**
  - `opt [guard]`: Optional execution when `hasPrerequisite == true`.
  - `alt [condition1] / [condition2] / [else]`: Mutually exclusive alternative branches.
  - `loop [0..numPurchases]`: Repetitive execution in `computeTotal()`.

### 5. ⚡ Advanced Use Cases (Specialization, Include & Extend)
- **Specialization (Inheritance):**
  - Actor Specialization: `System Administrator` specializes `Ordinary User`.
  - Use Case Specialization: `Open file by typing name` and `Open file by browsing` specialize `Open file`.
- **«include» vs. «extend» Semantics:**
  - `«include»`: Mandatory, extracted reusable subroutine (Base UC points to Included UC, e.g. UC4 includes UC5 `Browse for file`).
  - `«extend»`: Optional, conditional, or exceptional branch (**Extension UC points back to Base UC**, e.g. UC3 `Attempt to open file that does not exist` extends UC2). Reconnects at Step 4 of the main flow.

### 6. 🔄 State Machine Diagrams (Reactive Automata)
- **Transition Syntax:** `[trigger] [guard] / [action]`.
- **Internal State Behaviors:**
  - `entry /`: Executes on entering state.
  - `exit /`: Executes immediately before exit.
  - `do /`: Interruptible background process running while in state.
- **Real-World Case Studies:**
  - *Traffic Light Controller:* Timed event transitions (`after(30s)`, `after(25s)`, `after(5s)`) with vehicle detector triggers.
  - *Tic-Tac-Toe Automaton:* Turn-based game state machine with terminal win/tie conditions.

### 7. 🔀 Activity Diagrams & Concurrency
- **Workflow & Algorithm Modeling:**
  - **Fork (Heavy Bar):** 1 incoming path splits into concurrent parallel threads.
  - **Join (Barrier):** Synchronizes multiple parallel threads into 1 outgoing transition.
  - **Rendezvous:** Synchronizes multiple incoming threads and emits multiple outgoing transitions.
- **Swimlanes (Partitions):** Responsibilities partitioned across columns between the `Student` actor and the `CourseSection` subsystem.

---

## 💻 Java OOP Implementation Mappings

The project includes idiomatic Java code patterns demonstrating how UML relationships are directly implemented:

```java
// ==========================================
// 1. Aggregation (Weak Part-Whole / Shared)
// ==========================================
public class Address {
    private String city;
    public Address(String city) { this.city = city; }
}

public class Order {
    private Address shippingAddress; // Injected from caller
    public Order(Address address) { this.shippingAddress = address; }
}

// Client Usage: Multiple orders share the same address
Address sharedAddr = new Address("MBSTU ICT Dept, Tangail");
Order o1 = new Order(sharedAddr);
Order o2 = new Order(sharedAddr);

// ==========================================
// 2. Composition (Exclusive Lifecycle)
// ==========================================
public class Building {
    private final Room livingRoom; // Exclusive ownership

    public Building() {
        // Created strictly inside the container
        this.livingRoom = new Room("Living Room");
    }
}
```

---

## 📁 Repository Structure

```
SoftwareDesign/
├── index.html       # Complete self-contained single-page application (~120 KB)
│                    # Contains HTML5 markup, responsive CSS3 design system,
│                    # Mermaid 10+ initialization engine, quiz logic & theme manager.
└── README.md        # Comprehensive repository documentation & deployment guide
```

---

## 🚀 Local Setup & Execution

Since the project is completely self-contained with CDN-based assets and inline SVGs, no complex build tools or `npm install` steps are required.

```bash
# 1. Clone the repository
git clone https://github.com/Mohit-65-islam/SoftwareDesign.git

# 2. Enter the directory
cd SoftwareDesign

# 3. Open index.html in your preferred browser
# On Windows (PowerShell):
start index.html

# On macOS:
open index.html

# On Linux:
xdg-open index.html
```

---

## 🌐 GitHub Pages Deployment Guide

To deploy this project to your live portfolio URL (`https://Mohit-65-islam.github.io/SoftwareDesign/`):

### Step 1: Initialize Git and Push to GitHub
```bash
cd C:\Users\imohi\.gemini\antigravity\scratch\SoftwareDesign
git init
git add .
git commit -m "feat: complete software modeling & UML architecture hub"
git branch -M main
git remote add origin https://github.com/Mohit-65-islam/SoftwareDesign.git
git push -u origin main
```

### Step 2: Configure GitHub Pages
1. Go to your repository at **`https://github.com/Mohit-65-islam/SoftwareDesign`**.
2. Click on the **Settings** tab.
3. In the left sidebar, click on **Pages** (under the "Code and automation" section).
4. Under **Build and deployment > Source**, ensure **Deploy from a branch** is selected.
5. Under **Branch**, select `main` and set the folder to `/ (root)`.
6. Click **Save**.
7. Wait 1–2 minutes, and your site will be live at:
   👉 **`https://Mohit-65-islam.github.io/SoftwareDesign/`**

---

## 📜 Academic References & Citations

1. **Lethbridge, T. C., & Laganière, R. (2005).**  
   *Object-Oriented Software Engineering: Practical Software Development using UML and Java* (2nd ed.). McGraw-Hill. ISBN: 0-07-710908-2.
2. **Prof. Vassilios Zarras.**  
   *Software Engineering Lecture Series*, Department of Computer Science & Engineering, University of Ioannina.
3. **Object Management Group (OMG).**  
   *OMG Unified Modeling Language (OMG UML), Version 2.5.1 Specification*.

---

<div align="center">

Crafted with dedication by **[MOHITUL ISLAM](https://github.com/Mohit-65-islam)**  
**Student ID: IT24065** • Session: 2023–24  
**Department of Information and Communication Technology**  
**Mawlana Bhashani Science and Technology University (MBSTU)**

</div>
