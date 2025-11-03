Online Voting System - Project Report Details
1. Project Overview
Project Name: Online Voting System
Type: Desktop GUI Application
Platform: Java Swing
Purpose: Manage voter registration, candidate registration, voting, and result tracking with an audit log
2. Technology Stack
Programming Language: Java
GUI Framework: Java Swing (javax.swing)
UI Components: JFrame, JTabbedPane, JPanel, JTextField, JComboBox, JTextArea, JButton, JLabel, JScrollPane
Collections: HashMap, HashSet, ArrayList
Concurrency: synchronized keyword for thread-safe voting
3. Architecture & Design
Design Pattern: Object-Oriented Programming (OOP)
Class Structure:
Main Class: OnlineVotingSystem (extends JFrame)
Inner Classes: Voter, Candidate, VoteLog
Data Storage: In-memory (uses Java Collections)
UI Layout: Tabbed interface with 4 main tabs
4. Data Models
4.1 Voter Class
Attributes:
id (String): Unique voter identifier
name (String): Voter's name
verified (boolean): Verification status (default: true)
Purpose: Stores voter registration information
4.2 Candidate Class
Attributes:
id (String): Unique candidate identifier
name (String): Candidate's name
votes (int): Vote count (default: 0)
Purpose: Stores candidate information and vote count
4.3 VoteLog Class
Attributes:
voterId (String): ID of voter who cast the vote
candidateId (String): ID of candidate voted for
timestamp (Date): When the vote was cast
Purpose: Audit trail for all votes
5. Core Data Structures
Map<String, Voter> voters: Stores registered voters (key: voter ID)
Map<String, Candidate> candidates: Stores registered candidates (key: candidate ID)
Set<String> votedVoterIds: Tracks voters who have already voted
List<VoteLog> auditLog: Complete history of all votes with timestamps
6. Features & Functionality
6.1 Voter Registration
Register new voters with unique ID and name
Prevents duplicate voter IDs
Input validation for empty fields
Updates voting dropdown automatically
6.2 Candidate Registration
Register candidates with unique ID and name
Prevents duplicate candidate IDs
Input validation
Auto-refreshes results panel
6.3 Voting System
Cast votes by selecting voter and candidate
Validation checks:
Voter must be registered and verified
Voter cannot vote twice (one vote per voter)
Candidate must exist
Thread-safe voting (synchronized method)
Automatically updates results and audit log
6.4 Results Display
Shows all candidates with vote counts
Results sorted in descending order by votes
Identifies winner(s)
Handles ties (shows all tied winners)
Refresh button for manual updates
6.5 Audit Log
Complete voting history
Each entry includes:
Voter ID
Candidate ID
Timestamp (formatted as "yyyy-MM-dd HH:mm:ss")
Chronological listing of all votes
Refresh button for manual updates
7. User Interface Components
7.1 Registration Tab
Two sections:
Voter Registration: ID and Name input fields
Candidate Registration: ID and Name input fields
Layout: GridBagLayout
Buttons: "Register Voter" and "Register Candidate"
7.2 Vote Tab
Dropdown menus (JComboBox):
Voter selection (shows only voters who haven't voted)
Candidate selection
"Cast Vote" button
Status messages via dialog boxes
7.3 Results Tab
Scrollable text area showing:
All candidates with vote counts
Winner(s) highlighted
"Refresh Results" button
Monospace font (Consolas) for formatting
7.4 Audit Log Tab
Scrollable text area showing vote history
"Refresh Log" button
Chronological listing format
7.5 Status Bar
Bottom status label
Shows current system status
Updates with operation results
8. Key Methods
8.1 Business Logic Methods
registerVoter(String voterId, String name): Registers a new voter
registerCandidate(String candidateId, String name): Registers a new candidate
castVote(String voterId, String candidateId): Processes a vote (synchronized)
getResults(): Returns candidates sorted by vote count (descending)
getWinners(): Returns list of winning candidate(s)
8.2 GUI Methods
initializeGUI(): Sets up main window and tabs
createRegistrationPanel(): Creates registration UI
createVotingPanel(): Creates voting UI
createResultsPanel(): Creates results display UI
createAuditLogPanel(): Creates audit log display UI
updateComboBoxes(): Refreshes dropdown menus
updateResults(): Refreshes results display
updateAuditLog(): Refreshes audit log display
9. Security Features
One vote per voter (tracks voted voters in HashSet)
Voter verification check before voting
Duplicate ID prevention (both voters and candidates)
Thread-safe voting mechanism (synchronized method)
10. Sample Data
The system initializes with:
3 Voters: V1 (Alice), V2 (Bob), V3 (Charlie)
2 Candidates: C1 (Candidate One), C2 (Candidate Two)
11. System Requirements
Java Runtime Environment (JRE) 8 or higher
Java Development Kit (JDK) 8 or higher (for compilation)
Operating System: Windows, Linux, or macOS (cross-platform)
12. Compilation & Execution
javac OnlineVotingSystem.javajava OnlineVotingSystem
13. Limitations (as noted in code comments)
Learning/demo purpose only, not production-ready
In-memory storage (data lost on application close)
No database persistence
No network connectivity
Simple verification system (boolean flag only)
No encryption or advanced security features
14. Code Statistics
Total Lines of Code: 482
Classes: 1 main class + 3 inner classes
Methods: ~15 methods
GUI Components: ~20+ Swing components
15. Future Enhancement Possibilities
Database integration for data persistence
Network support for remote voting
Advanced authentication and encryption
Email notifications
Graphical charts for results visualization
Export results to PDF/Excel
Admin panel for system management
Multi-election support
