# Design Document: AI-Driven Practical Exam Scheduler

## Overview

The Exam Scheduler is a web application that automates practical exam scheduling for engineering colleges. It consists of a Python/FastAPI backend that performs constraint-based allocation of register numbers to labs and time slots, and a React/Next.js frontend with Tailwind CSS for a professional university-style interface.

The system accepts user-provided inputs (exam metadata, dates, examiners, labs, register numbers) and algorithmically allocates students following strict constraints:
- 5 labs × 25 students/lab = 125 students/day maximum
- Each lab: 13 students (forenoon) + 12 students (afternoon)
- Automatic overflow to subsequent dates

## Architecture

```mermaid
flowchart TB
    subgraph Frontend["Frontend (Next.js + Tailwind)"]
        UI[Form Components]
        Preview[Schedule Preview]
        Export[Export Controls]
    end
    
    subgraph Backend["Backend (FastAPI)"]
        API[REST API Endpoints]
        Validator[Input Validator]
        Scheduler[Scheduling Algorithm]
        Formatter[Output Formatter]
    end
    
    UI --> API
    API --> Validator
    Validator --> Scheduler
    Scheduler --> Formatter
    Formatter --> Preview
    Preview --> Export
```

### System Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant Scheduler
    
    User->>Frontend: Enter inputs (register numbers, dates, examiners, labs)
    Frontend->>API: POST /api/schedule/generate
    API->>API: Validate inputs
    API->>Scheduler: Allocate students
    Scheduler->>Scheduler: Split into chunks of 25
    Scheduler->>Scheduler: Assign to labs (13+12 per slot)
    Scheduler->>Scheduler: Distribute across dates
    Scheduler->>API: Return schedule JSON
    API->>Frontend: Schedule response
    Frontend->>User: Display preview
    User->>Frontend: Request export
    Frontend->>User: Download PDF/JSON
```

## Components and Interfaces

### Backend Components

#### 1. Input Models (Pydantic)

```python
class Examiner(BaseModel):
    id: str
    name: str

class ExamMetadata(BaseModel):
    exam_name: str
    semester: str
    department: str
    academic_year: str

class ScheduleRequest(BaseModel):
    exam_metadata: ExamMetadata
    register_numbers: List[str]
    dates: List[str]  # DD-MM-YY format
    labs: List[str]  # Exactly 5 lab names
    internal_examiners: List[Examiner]  # Exactly 6
    external_examiners: List[Examiner]  # Exactly 5

class ValidationError(BaseModel):
    field: str
    message: str
```

#### 2. Output Models

```python
class TimeSlot(BaseModel):
    time: str  # "09:30 am - 12:30 pm" or "01:30 pm - 04:30 pm"
    session: str  # "forenoon" or "afternoon"
    capacity: int  # 13 or 12
    register_numbers: List[str]

class LabSchedule(BaseModel):
    date: str
    lab: str
    slots: List[TimeSlot]

class ScheduleResponse(BaseModel):
    exam_metadata: ExamMetadata
    examiners: Dict[str, List[Examiner]]
    schedule: List[LabSchedule]
```

#### 3. Scheduling Algorithm

```python
class SchedulingService:
    STUDENTS_PER_LAB = 25
    FORENOON_CAPACITY = 13
    AFTERNOON_CAPACITY = 12
    LABS_COUNT = 5
    DAILY_CAPACITY = 125  # 5 labs × 25 students
    
    def allocate(self, register_numbers: List[str], dates: List[str], labs: List[str]) -> List[LabSchedule]:
        """
        Core allocation algorithm:
        1. Split register numbers into chunks of 25
        2. Assign each chunk to a lab
        3. Split each chunk into 13 (forenoon) + 12 (afternoon)
        4. Distribute across dates (125 students per day)
        """
        pass
```

#### 4. API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/schedule/generate` | POST | Generate schedule from inputs |
| `/api/schedule/validate` | POST | Validate inputs without generating |
| `/api/upload/analyze-image` | POST | Extract register numbers from image using Groq AI |
| `/api/health` | GET | Health check |

#### 5. AI Image Analysis Component

The system uses Groq AI's vision-capable models to extract register numbers from uploaded images. The API key is stored server-side for security.

```python
# Environment configuration (.env file in backend/)
GROQ_API_KEY=your_groq_api_key_here

# Configuration loading
import os
from dotenv import load_dotenv

load_dotenv()
GROQ_API_KEY = os.getenv("GROQ_API_KEY")

# Vision model selection (in order of preference)
GROQ_VISION_MODELS = [
    "llama-4-scout-17b-16e-instruct",  # Primary: Latest vision model
    "llama-3.2-11b-vision-preview",     # Fallback: Smaller vision model
]
```

**Image Analysis Flow:**

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant GroqAI
    
    User->>Frontend: Upload image (PNG/JPG/JPEG)
    Frontend->>API: POST /api/upload/analyze-image (multipart/form-data)
    API->>API: Read GROQ_API_KEY from environment
    alt API key not configured
        API->>Frontend: Error: "Groq API key not configured on server"
    else API key available
        API->>API: Encode image to base64
        API->>GroqAI: Send image with extraction prompt
        GroqAI->>API: Return extracted text
        API->>API: Parse register numbers from response
        API->>Frontend: Return extracted register numbers
    end
    Frontend->>User: Display extracted numbers
```

**API Endpoint Specification:**

```python
@app.post("/api/upload/analyze-image")
async def analyze_image(file: UploadFile = File(...)):
    """
    Analyze an image using Groq AI to extract register numbers.
    
    The API key is read from GROQ_API_KEY environment variable.
    No API key input required from frontend.
    
    Returns:
        - success: bool
        - semesters: List of semester data with register numbers
        - total_students: Count of extracted register numbers
        - raw_response: Raw AI response for debugging
        - error: Error message if failed
    """
```

### Frontend Components

#### 1. Page Structure

```
/pages
  /index.tsx          # Main scheduler page
/components
  /forms
    RegisterNumberInput.tsx   # Textarea + CSV upload
    DatePicker.tsx            # Multi-date selection
    ExaminerForm.tsx          # Internal/External examiner inputs
    LabInput.tsx              # 5 lab name inputs
    MetadataForm.tsx          # Exam metadata fields
  /schedule
    SchedulePreview.tsx       # Table display
    ScheduleTable.tsx         # Individual date/lab table
  /export
    PDFExport.tsx             # PDF generation
    JSONExport.tsx            # JSON download
  /ui
    Button.tsx
    Input.tsx
    Alert.tsx
```

#### 2. State Management

```typescript
interface SchedulerState {
  // Inputs
  registerNumbers: string[];
  dates: string[];
  labs: string[];
  internalExaminers: Examiner[];
  externalExaminers: Examiner[];
  examMetadata: ExamMetadata;
  
  // Output
  schedule: ScheduleResponse | null;
  
  // UI State
  errors: ValidationError[];
  warnings: string[];
  isLoading: boolean;
}
```

## Data Models

### Schedule JSON Schema

```json
{
  "exam_metadata": {
    "exam_name": "string",
    "semester": "string",
    "department": "string",
    "academic_year": "string"
  },
  "examiners": {
    "internal": [
      { "id": "string", "name": "string" }
    ],
    "external": [
      { "id": "string", "name": "string" }
    ]
  },
  "schedule": [
    {
      "date": "DD-MM-YY",
      "lab": "string",
      "slots": [
        {
          "time": "09:30 am - 12:30 pm",
          "session": "forenoon",
          "capacity": 13,
          "register_numbers": ["REG001", "REG002", "..."]
        },
        {
          "time": "01:30 pm - 04:30 pm",
          "session": "afternoon",
          "capacity": 12,
          "register_numbers": ["REG014", "REG015", "..."]
        }
      ]
    }
  ]
}
```

### Allocation Example

For 200 students across 2 dates with 5 labs:

| Date | Lab | Forenoon (13) | Afternoon (12) | Total |
|------|-----|---------------|----------------|-------|
| Day 1 | Lab 1 | 1-13 | 14-25 | 25 |
| Day 1 | Lab 2 | 26-38 | 39-50 | 25 |
| Day 1 | Lab 3 | 51-63 | 64-75 | 25 |
| Day 1 | Lab 4 | 76-88 | 89-100 | 25 |
| Day 1 | Lab 5 | 101-113 | 114-125 | 25 |
| Day 2 | Lab 1 | 126-138 | 139-150 | 25 |
| Day 2 | Lab 2 | 151-163 | 164-175 | 25 |
| Day 2 | Lab 3 | 176-188 | 189-200 | 25 |



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Register Number Parsing Round-Trip
*For any* list of valid register numbers, formatting them as a string and parsing back should produce an equivalent list.
**Validates: Requirements 1.5**

### Property 2: CSV Parsing Round-Trip
*For any* list of valid register numbers, serializing to CSV format and parsing back should produce an equivalent list.
**Validates: Requirements 1.2**

### Property 3: Duplicate Removal Preserves Unique Values
*For any* list of register numbers (with or without duplicates), after deduplication: (1) the output contains no duplicates, (2) all unique values from input are present in output, (3) the count of removed duplicates equals input length minus output length.
**Validates: Requirements 1.3**

### Property 4: Dates Sorted Chronologically
*For any* list of valid dates provided as input, the output date list should be sorted in chronological order.
**Validates: Requirements 2.1**

### Property 5: Date Capacity Calculation
*For any* student count and date count, the system should correctly calculate additional dates needed as: max(0, ceil(students / 125) - dates).
**Validates: Requirements 2.2**

### Property 6: Examiner Data Round-Trip
*For any* list of examiner objects (with id and name), serializing and parsing back should produce equivalent examiner data.
**Validates: Requirements 3.4**

### Property 7: Maximum 25 Students Per Lab Per Day
*For any* generated schedule, every lab on every date should have at most 25 students assigned.
**Validates: Requirements 4.2, 5.1**

### Property 8: Slot Distribution 13+12
*For any* generated schedule with a full lab (25 students), the forenoon slot should have exactly 13 students and the afternoon slot should have exactly 12 students. For partial labs, forenoon fills first (up to 13), then afternoon (up to 12).
**Validates: Requirements 5.2**

### Property 9: Maximum 125 Students Per Day
*For any* generated schedule, no single date should have more than 125 students assigned across all labs.
**Validates: Requirements 5.3**

### Property 10: No Duplicate Register Numbers in Output
*For any* generated schedule, the set of all register numbers in the output should equal the set of input register numbers, and the total count should match (no duplicates, no missing).
**Validates: Requirements 5.5**

### Property 11: Input Order Preserved
*For any* generated schedule, flattening all register numbers in schedule order (by date, then lab, then slot) should produce the original input list in the same order.
**Validates: Requirements 5.6**

### Property 12: Schedule JSON Round-Trip
*For any* valid schedule object, serializing to JSON and parsing back should produce an equivalent schedule object.
**Validates: Requirements 6.3**

### Property 13: Schedule Schema Validation
*For any* generated schedule JSON, it should contain: exam_metadata object, examiners object with internal and external arrays, and schedule array where each entry has date, lab, and slots with time, session, capacity, and register_numbers.
**Validates: Requirements 6.1, 6.2**

### Property 14: Validation Errors for Invalid Inputs
*For any* input with missing required fields, the system should return a validation error identifying the specific missing field.
**Validates: Requirements 10.1, 10.2**

### Property 15: AI Response Register Number Extraction
*For any* text response containing register number patterns (format: 2-4 uppercase letters + 2 digits + 2-3 uppercase letters + 3 digits), the parser should extract all matching patterns and return them as a list with no duplicates.
**Validates: Requirements 12.5**

## Error Handling

### Input Validation Errors

| Error Condition | Error Message | HTTP Status |
|-----------------|---------------|-------------|
| Register numbers < 25 | "Minimum 25 register numbers required. Provided: {count}" | 400 |
| Duplicate register numbers | "Duplicate register numbers removed: {list}" | 200 (warning) |
| No dates provided | "At least one exam date is required" | 400 |
| Labs count ≠ 5 | "Exactly 5 labs are required. Provided: {count}" | 400 |
| Internal examiners ≠ 6 | "Exactly 6 internal examiners required. Provided: {count}" | 400 |
| External examiners ≠ 5 | "Exactly 5 external examiners required. Provided: {count}" | 400 |
| Insufficient dates | "Insufficient dates for {count} students. Need {required} dates, provided {given}" | 400 |

### Error Response Format

```json
{
  "success": false,
  "errors": [
    {
      "field": "register_numbers",
      "message": "Minimum 25 register numbers required. Provided: 20"
    }
  ],
  "warnings": [
    "Duplicate register numbers removed: REG001, REG002"
  ]
}
```

### AI Image Analysis Errors

| Error Condition | Error Message | HTTP Status |
|-----------------|---------------|-------------|
| GROQ_API_KEY not set | "Groq API key not configured on server. Please contact administrator." | 500 |
| Invalid image format | "Invalid image format. Supported formats: PNG, JPG, JPEG" | 400 |
| Groq API failure | "Failed to analyze image with Groq AI: {error_details}" | 502 |
| No register numbers found | "No register numbers found in image" | 200 (with empty results) |
| Image too large | "Image file too large. Maximum size: 10MB" | 400 |

## Testing Strategy

### Property-Based Testing

The system will use **Hypothesis** (Python) for property-based testing of the backend scheduling algorithm. Each correctness property will be implemented as a property-based test with a minimum of 100 iterations.

Property tests will be tagged with the format: `**Feature: exam-scheduler, Property {number}: {property_text}**`

### Unit Testing

Unit tests will cover:
- Individual validator functions
- Edge cases (exactly 25 students, exactly 125 students, etc.)
- Error message formatting
- Date parsing and formatting

### Test Organization

```
/backend
  /tests
    /unit
      test_validators.py
      test_formatters.py
    /property
      test_scheduling_properties.py
      test_parsing_properties.py
      test_validation_properties.py
```

### Frontend Testing

- Component tests using React Testing Library
- Form validation tests
- Export functionality tests

### Test Data Generation

For property-based tests, generators will produce:
- Random register numbers (alphanumeric strings)
- Random date lists (valid date strings in DD-MM-YY format)
- Random examiner data (name/ID pairs)
- Random lab names
- Various student counts (25-500 range)
