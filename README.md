# CGPA Calculator

A lightweight, single-file web application for calculating Semester GPA and Cumulative GPA (CGPA) in real-time. Designed with a responsive interface and dark mode support.

## Features

- **Real-Time Calculation**: Updates instantly as you input grades or credits.
- **Dual Mode**: Calculates both current Semester GPA and overall CGPA (integrating previous academic history).
- **Dynamic Interface**: Add or remove course rows as needed.
- **Theme Support**: Native Light/Dark mode with local storage persistence.
- **Visual Feedback**: Color-coded status indicators based on academic standing (e.g., Dean's List, Probation).
- **Responsive Design**: Fully optimized for mobile and desktop using Tailwind CSS.
- **Zero Dependencies**: Runs entirely in the browser with no build step required.

## Grading Scale

The calculator uses a specific 11-point grading scale:

| Grade | Marks Range | Quality Points | Status |
|------|-------------|----------------|--------|
| A    | 80 - 100    | 4.00           | Excellent |
| A-   | 75 - 79     | 3.67           | Excellent |
| B+   | 70 - 74     | 3.33           | Very Good |
| B    | 65 - 69     | 3.00           | Good |
| B-   | 60 - 64     | 2.67           | Satisfactory |
| C+   | 55 - 59     | 2.33           | Satisfactory |
| C    | 50 - 54     | 2.00           | Pass |
| D    | 45 - 49     | 1.67           | Weak Pass |
| D-   | 40 - 44     | 1.33           | Weak Pass |
| E    | 35 - 39     | 1.00           | Fail (Conditional) |
| F    | 0 - 34      | 0.00           | Fail |

## Calculation Logic

The application follows standard academic formulas:

- **Quality Points (QP)**:  
  `Grade Value × Credit Hours`
- **Semester GPA**:  
  `Sum of Semester QPs / Sum of Semester Credits`
- **CGPA**:  
  `(Previous Total QPs + Current Semester QPs) / (Previous Total Credits + Current Semester Credits)`

## Usage

1. **Open**: Download `index.html` and open it in any modern web browser.
2. **Input Previous Data (Optional)**: Enter your current CGPA and total credits earned so far. Leave blank if this is your first semester.
3. **Add Courses**: Enter course names (optional), credits, and select grades for the current semester.
4. **View Results**: The dashboard updates automatically.

## Technical Stack

- **HTML5**: Structure and semantic markup.
- **Tailwind CSS (CDN)**: Utility-first styling for layout and dark mode.
- **Vanilla JavaScript**: Core logic and DOM manipulation (no frameworks).
- **FontAwesome (CDN)**: UI icons.
- **LocalStorage**: Persists the user's theme preference.

## File Structure

This project follows the **Single File Component** philosophy for portability:

```text
CGPA-Calculator/
└── index.html  # Contains all HTML, CSS (via CDN), and JavaScript logic
