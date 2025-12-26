# Requirements Document

## Introduction

This document specifies the requirements for an AI-Driven Practical Exam Scheduler web application used by engineering colleges to automatically generate practical exam schedules. The system accepts user-provided inputs (exam dates, time slots, examiner names/IDs, lab names) and bulk register numbers. The core algorithmic function is limited to classifying and allocating register numbers into labs and time slots—all other data is explicitly provided by the user. The output matches official KTU lab exam schedule formats.

## Glossary

- **Register Number**: A unique identifier assigned to each student
- **Lab**: A physical examination room with fixed capacity of 25 students per day
- **Time Slot**: A fixed examination period (Forenoon: 09:30-12:30 or Afternoon: 01:30-04:30)
- **Session**: Either "forenoon" (13 students) or "afternoon" (12 students)
- **Internal Examiner**: A faculty member from the institution (6 total)
- **External Examiner**: A faculty member from outside the institution (5 total)
- **Schedule**: The complete allocation of students to labs, dates, and time slots
- **Exam Metadata**: Descriptive information about the examination (name, semester, etc.)
- **Groq AI**: A cloud-based AI service providing vision-capable language models for image analysis
- **GROQ_API_KEY**: Server-side environment variable storing the Groq API authentication key

## Requirements

### Requirement 1: Bulk Register Number Input

**User Story:** As a faculty coordinator, I want to input a bulk list of register numbers, so that I can schedule exams for all students without manual per-student entry.

#### Acceptance Criteria

1. WHEN a user enters register numbers via textarea THEN the Exam_Scheduler SHALL accept and parse all valid register numbers preserving input order
2. WHEN a user uploads a CSV file containing register numbers THEN the Exam_Scheduler SHALL extract and validate all register numbers from the file
3. WHEN duplicate register numbers are detected THEN the Exam_Scheduler SHALL remove duplicates automatically and display a warning message listing the removed duplicates
4. WHEN fewer than 25 register numbers are provided THEN the Exam_Scheduler SHALL display an error message indicating minimum 25 students required
5. WHEN register numbers are parsed THEN the Exam_Scheduler SHALL produce a formatted list suitable for display and further processing (pretty printing)

### Requirement 2: Exam Date Input

**User Story:** As a faculty coordinator, I want to input one or more exam dates, so that the system can distribute students across the examination days I specify.

#### Acceptance Criteria

1. WHEN a user inputs exam dates THEN the Exam_Scheduler SHALL accept and store all user-provided dates in chronological order
2. WHEN the number of students exceeds capacity for user-provided dates THEN the Exam_Scheduler SHALL calculate and display the minimum number of additional dates required
3. WHEN dates are submitted THEN the Exam_Scheduler SHALL validate that at least one date is provided before schedule generation
4. WHEN dates are parsed THEN the Exam_Scheduler SHALL produce a formatted date list suitable for display (pretty printing)

### Requirement 3: Examiner Input

**User Story:** As a faculty coordinator, I want to input examiner names and IDs, so that the schedule includes the examiner assignments I specify.

#### Acceptance Criteria

1. WHEN a user enters internal examiner details THEN the Exam_Scheduler SHALL accept exactly 6 internal examiners with user-provided name and ID
2. WHEN a user enters external examiner details THEN the Exam_Scheduler SHALL accept exactly 5 external examiners with user-provided name and ID
3. WHEN examiner count does not match requirements THEN the Exam_Scheduler SHALL display a validation error specifying the required count
4. WHEN examiner data is parsed THEN the Exam_Scheduler SHALL produce a formatted examiner list suitable for display (pretty printing)

### Requirement 4: Lab Configuration

**User Story:** As a faculty coordinator, I want to input lab names for exactly 5 labs, so that scheduling matches our institution's physical infrastructure.

#### Acceptance Criteria

1. WHEN a user enters lab names THEN the Exam_Scheduler SHALL accept exactly 5 user-provided lab names
2. WHEN allocating students THEN the Exam_Scheduler SHALL assign a maximum of 25 students per lab per day
3. WHEN lab count does not equal 5 THEN the Exam_Scheduler SHALL display a validation error specifying exactly 5 labs are required

### Requirement 5: Automatic Register Number Allocation

**User Story:** As a faculty coordinator, I want the system to automatically classify and allocate register numbers to labs and time slots, so that I do not need to manually assign each student.

#### Acceptance Criteria

1. WHEN schedule generation is triggered THEN the Exam_Scheduler SHALL split register numbers into chunks of 25 and assign each chunk to a user-provided lab
2. WHEN assigning students to a lab THEN the Exam_Scheduler SHALL allocate exactly 13 students to the forenoon slot (09:30-12:30) and exactly 12 students to the afternoon slot (01:30-04:30)
3. WHEN students exceed 125 per day THEN the Exam_Scheduler SHALL automatically allocate overflow students to subsequent user-provided dates
4. WHEN the final date has fewer than 125 students THEN the Exam_Scheduler SHALL partially fill labs while maintaining the 13+12 slot distribution per lab
5. WHEN allocation is complete THEN the Exam_Scheduler SHALL ensure each register number appears exactly once in the schedule
6. WHEN allocation is complete THEN the Exam_Scheduler SHALL preserve the original input order of register numbers unless explicitly shuffled

### Requirement 6: Schedule Output Generation

**User Story:** As a faculty coordinator, I want the system to generate a structured JSON schedule, so that the frontend can render tables and export documents.

#### Acceptance Criteria

1. WHEN schedule generation completes THEN the Exam_Scheduler SHALL output JSON containing exam_metadata, examiners, and schedule arrays
2. WHEN outputting schedule data THEN the Exam_Scheduler SHALL format each entry with date, lab, and slots containing time, session, capacity, and register_numbers
3. WHEN JSON is generated THEN the Exam_Scheduler SHALL parse and validate the output against the defined schema (round-trip validation)

### Requirement 7: Schedule Preview

**User Story:** As a faculty coordinator, I want to preview the generated schedule in a table format, so that I can verify the allocation before exporting.

#### Acceptance Criteria

1. WHEN a schedule is generated THEN the Exam_Scheduler SHALL display the schedule in a table format grouped by date and lab
2. WHEN displaying the schedule THEN the Exam_Scheduler SHALL show time slots, session names, capacity, and assigned register numbers for each lab

### Requirement 8: PDF Export

**User Story:** As a faculty coordinator, I want to export the schedule as a PDF, so that I can print official faculty copies matching university formats.

#### Acceptance Criteria

1. WHEN a user requests PDF export THEN the Exam_Scheduler SHALL generate a printable PDF matching official exam schedule formats
2. WHEN generating PDF THEN the Exam_Scheduler SHALL include exam metadata, examiner details, and complete schedule tables

### Requirement 9: JSON Export

**User Story:** As a faculty coordinator, I want to export the raw schedule data as JSON, so that I can use it for integration with other systems.

#### Acceptance Criteria

1. WHEN a user requests JSON export THEN the Exam_Scheduler SHALL provide the complete schedule JSON for download

### Requirement 10: Input Validation and Error Handling

**User Story:** As a faculty coordinator, I want clear validation messages, so that I can correct input errors before generating the schedule.

#### Acceptance Criteria

1. WHEN any required input is missing THEN the Exam_Scheduler SHALL display a specific error message identifying the missing field
2. WHEN validation fails THEN the Exam_Scheduler SHALL prevent schedule generation and highlight the invalid inputs
3. WHEN insufficient dates are provided for the student count THEN the Exam_Scheduler SHALL calculate and suggest the minimum required dates
4. WHEN validation errors occur THEN the Exam_Scheduler SHALL produce formatted error messages suitable for display (pretty printing)

### Requirement 11: User Interface Design

**User Story:** As a faculty coordinator, I want a professional university-style interface, so that the application feels appropriate for academic use.

#### Acceptance Criteria

1. WHEN the application loads THEN the Exam_Scheduler SHALL display a clean, professional layout suitable for university administration
2. WHEN displaying outputs THEN the Exam_Scheduler SHALL render tables in a printable format matching official exam schedule styles
3. WHEN users interact with forms THEN the Exam_Scheduler SHALL provide accessible controls following WCAG guidelines

### Requirement 12: AI-Powered Image Analysis for Register Number Extraction

**User Story:** As a faculty coordinator, I want to upload images containing register numbers and have the system automatically extract them using AI, so that I can quickly digitize printed or handwritten student lists.

#### Acceptance Criteria

1. WHEN a user uploads an image file (PNG, JPG, JPEG) THEN the Exam_Scheduler SHALL send the image to Groq AI vision model for analysis
2. WHEN the Groq AI analyzes an image THEN the Exam_Scheduler SHALL use a vision-capable model (llama-4-scout-17b-16e-instruct or equivalent) to extract register numbers
3. WHEN the backend processes image analysis requests THEN the Exam_Scheduler SHALL read the Groq API key from a server-side environment variable (GROQ_API_KEY)
4. WHEN the frontend displays the image upload interface THEN the Exam_Scheduler SHALL NOT require users to input an API key
5. WHEN register numbers are extracted from an image THEN the Exam_Scheduler SHALL parse and validate them against the standard register number format
6. WHEN image analysis fails THEN the Exam_Scheduler SHALL display a clear error message indicating the failure reason
7. WHEN the GROQ_API_KEY environment variable is not configured THEN the Exam_Scheduler SHALL return an error indicating the API key is not configured on the server
