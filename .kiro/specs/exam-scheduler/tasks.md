# Implementation Plan

- [x] 1. Set up project structure and dependencies




  - [ ] 1.1 Initialize backend with FastAPI and dependencies
    - Create `/backend` directory with `main.py`, `requirements.txt`
    - Install FastAPI, uvicorn, pydantic, hypothesis


    - Set up CORS for frontend communication
    - _Requirements: 6.1_
  - [x] 1.2 Initialize frontend with Next.js and Tailwind CSS




    - Create `/frontend` directory with Next.js app
    - Configure Tailwind CSS with professional university theme


    - Set up API client for backend communication


    - _Requirements: 11.1_

- [x] 2. Implement input models and validators


  - [x] 2.1 Create Pydantic models for all inputs

    - Implement `Examiner`, `ExamMetadata`, `ScheduleRequest` models
    - Implement `TimeSlot`, `LabSchedule`, `ScheduleResponse` models

    - _Requirements: 3.1, 3.2, 4.1, 6.1, 6.2_
  - [ ] 2.2 Write property test for examiner data round-trip
    - **Property 6: Examiner Data Round-Trip**

    - **Validates: Requirements 3.4**
  - [x] 2.3 Implement register number parser

    - Parse from textarea (newline/comma separated)
    - Parse from CSV content
    - Preserve input order

    - _Requirements: 1.1, 1.2_
  - [x] 2.4 Write property test for register number parsing round-trip




    - **Property 1: Register Number Parsing Round-Trip**
    - **Validates: Requirements 1.5**
  - [ ] 2.5 Write property test for CSV parsing round-trip
    - **Property 2: CSV Parsing Round-Trip**
    - **Validates: Requirements 1.2**


  - [ ] 2.6 Implement duplicate detection and removal
    - Detect duplicates while preserving first occurrence


    - Return list of removed duplicates for warning

    - _Requirements: 1.3_
  - [x] 2.7 Write property test for duplicate removal


    - **Property 3: Duplicate Removal Preserves Unique Values**




    - **Validates: Requirements 1.3**
  - [ ] 2.8 Implement date parser and sorter
    - Parse DD-MM-YY format dates
    - Sort dates chronologically
    - _Requirements: 2.1_

  - [-] 2.9 Write property test for date sorting


    - **Property 4: Dates Sorted Chronologically**
    - **Validates: Requirements 2.1**


- [x] 3. Implement input validation

  - [ ] 3.1 Create validation service
    - Validate minimum 25 register numbers

    - Validate exactly 5 labs
    - Validate exactly 6 internal examiners





    - Validate exactly 5 external examiners

    - Validate at least 1 date


    - _Requirements: 1.4, 3.3, 4.3, 10.1, 10.2_
  - [x] 3.2 Implement date capacity calculator


    - Calculate required dates: ceil(students / 125)

    - Return additional dates needed if insufficient



    - _Requirements: 2.2, 10.3_
  - [ ] 3.3 Write property test for date capacity calculation
    - **Property 5: Date Capacity Calculation**

    - **Validates: Requirements 2.2**
  - [ ] 3.4 Write property test for validation errors
    - **Property 14: Validation Errors for Invalid Inputs**

    - **Validates: Requirements 10.1, 10.2**






- [ ] 4. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 5. Implement core scheduling algorithm
  - [ ] 5.1 Create scheduling service
    - Split register numbers into chunks of 25
    - Assign chunks to labs in order
    - Split each chunk into 13 (forenoon) + 12 (afternoon)

    - Distribute across dates (125 per day max)
    - Handle partial fills on final date
    - _Requirements: 5.1, 5.2, 5.3, 5.4_
  - [ ] 5.2 Write property test for max 25 students per lab
    - **Property 7: Maximum 25 Students Per Lab Per Day**

    - **Validates: Requirements 4.2, 5.1**
  - [ ] 5.3 Write property test for slot distribution
    - **Property 8: Slot Distribution 13+12**




    - **Validates: Requirements 5.2**


  - [ ] 5.4 Write property test for max 125 students per day
    - **Property 9: Maximum 125 Students Per Day**
    - **Validates: Requirements 5.3**
  - [x] 5.5 Write property test for no duplicates in output



    - **Property 10: No Duplicate Register Numbers in Output**

    - **Validates: Requirements 5.5**

  - [ ] 5.6 Write property test for input order preservation
    - **Property 11: Input Order Preserved**



    - **Validates: Requirements 5.6**


- [ ] 6. Implement schedule output generation
  - [ ] 6.1 Create output formatter
    - Format schedule as JSON with exam_metadata, examiners, schedule



    - Ensure each entry has date, lab, slots with required fields
    - _Requirements: 6.1, 6.2_
  - [ ] 6.2 Write property test for JSON round-trip
    - **Property 12: Schedule JSON Round-Trip**
    - **Validates: Requirements 6.3**
  - [ ] 6.3 Write property test for schema validation
    - **Property 13: Schedule Schema Validation**
    - **Validates: Requirements 6.1, 6.2**

- [ ] 7. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 8. Implement API endpoints
  - [ ] 8.1 Create POST /api/schedule/generate endpoint
    - Accept ScheduleRequest body
    - Run validation, return errors if invalid
    - Run scheduling algorithm
    - Return ScheduleResponse
    - _Requirements: 6.1, 10.1, 10.2_
  - [ ] 8.2 Create POST /api/schedule/validate endpoint
    - Accept ScheduleRequest body
    - Run validation only, return errors/warnings
    - _Requirements: 10.1, 10.2_
  - [ ] 8.3 Create GET /api/health endpoint
    - Return health status
    - _Requirements: N/A (infrastructure)_

- [ ] 9. Implement frontend form components
  - [ ] 9.1 Create RegisterNumberInput component
    - Textarea for bulk input
    - CSV file upload button
    - Display parsed count and duplicates warning
    - _Requirements: 1.1, 1.2, 1.3_
  - [ ] 9.2 Create DatePicker component
    - Multi-date selection
    - Display selected dates
    - Show required dates calculation
    - _Requirements: 2.1, 2.2_
  - [ ] 9.3 Create ExaminerForm component
    - 6 internal examiner inputs (name + ID)
    - 5 external examiner inputs (name + ID)
    - Validation feedback
    - _Requirements: 3.1, 3.2, 3.3_
  - [ ] 9.4 Create LabInput component
    - 5 lab name inputs
    - Validation feedback
    - _Requirements: 4.1, 4.3_
  - [ ] 9.5 Create MetadataForm component
    - Exam name, semester, department, academic year inputs
    - _Requirements: 6.1_

- [ ] 10. Implement schedule preview and display
  - [ ] 10.1 Create SchedulePreview component
    - Display schedule grouped by date
    - Show lab tables with slots
    - _Requirements: 7.1, 7.2_
  - [ ] 10.2 Create ScheduleTable component
    - Render individual date/lab table
    - Show time, session, capacity, register numbers
    - Professional university-style formatting
    - _Requirements: 7.2, 11.2_

- [ ] 11. Implement export functionality
  - [ ] 11.1 Create JSONExport component
    - Download button for raw JSON
    - _Requirements: 9.1_
  - [ ] 11.2 Create PDFExport component
    - Generate printable PDF with exam metadata, examiners, schedule tables
    - Match official exam schedule format
    - _Requirements: 8.1, 8.2_

- [ ] 12. Integrate main page
  - [ ] 12.1 Create main scheduler page
    - Combine all form components
    - Add generate schedule button
    - Display validation errors
    - Show schedule preview on success
    - Add export buttons
    - _Requirements: 11.1, 11.3_

- [x] 13. Implement AI-powered image analysis





  - [ ] 13.1 Set up backend environment configuration
    - Create `.env` file in backend directory
    - Add `python-dotenv` to requirements.txt


    - Load GROQ_API_KEY from environment variable in main.py
    - _Requirements: 12.3_
  - [ ] 13.2 Update Groq AI image analysis endpoint
    - Modify `/api/upload/analyze-image` to read API key from environment


    - Remove `api_key` parameter from endpoint signature
    - Return error if GROQ_API_KEY is not configured
    - Use vision-capable model (llama-4-scout-17b-16e-instruct or fallback)


    - _Requirements: 12.1, 12.2, 12.3, 12.7_
  - [ ] 13.3 Update AI response parser
    - Parse register numbers from Groq AI response text


    - Validate extracted numbers against standard format
    - Remove duplicates from extracted list
    - _Requirements: 12.5_
  - [ ] 13.4 Write property test for AI response parsing
    - **Property 15: AI Response Register Number Extraction**
    - **Validates: Requirements 12.5**
  - [ ] 13.5 Update frontend to remove API key input
    - Remove API key input field from SemesterInput component
    - Update `analyzeImageWithAI` function to not send API key
    - Display appropriate error messages from backend
    - _Requirements: 12.4, 12.6_

- [ ] 14. Final Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.
