# Product Requirements Document: Question Practice App

## 1. Executive Summary
The **Question Practice App** is a high-performance, gamified mathematics practice platform for primary school students. It utilizes an "Arcade Neon" aesthetic to drive engagement while employing a sophisticated "7-of-10" mastery engine to calibrate and reinforce curriculum knowledge.

---

## 2. Technical Architecture
### 2.1 Technology Stack
- **Frontend**: Vanilla HTML5, CSS3 (Modern Flexbox/Grid), and JavaScript (ES6+).
- **Backend/Database**: **Supabase** (PostgreSQL) for user persistence, real-time progression tracking, and telemetry.
- **Interactions**: `SortableJS` for drag-and-drop; custom `AnswerValidator` for numeric/sequence parsing.
- **Hosting Strategy**: Lowercase directory naming (`questions/`) for case-sensitive environment compatibility (e.g., GitHub Pages).

### 2.2 Data Models
- **Question JSON**: Standardized objects containing `id`, `questionText`, `correctAnswer`, `visualType` (e.g., "number_line"), and `original_pundex` (1-4).
- **Telemetry (`user_adventure`)**: Logs `user_id`, `question_id`, `is_correct`, `time_served`, `time_submitted`, and `batch_id`.

---

## 3. Visual Identity & System
### 3.1 Primary Color Palette
| Category | Element | Specific Color / Gradient |
| :--- | :--- | :--- |
| **Core UI** | Background | `linear-gradient(135deg, #667eea 0%, #764ba2 100%)` |
| **Arcade UI** | Container Border | `5px solid #0f0` (Neon Green) |
| **Arcade UI** | Breadcrumbs | `#ff9800` (Orange) with `#c66900` shadow |
| **Navigation** | Titles | `#ff00ff` (Pink) with `text-shadow: 0 0 5px #ff00ff` |
| **Navigation** | Subtitles | `#0ff` (Cyan) with `text-shadow: 0 0 5px #0ff` |

### 3.2 Pundex Tier Colors & Effects
| Tier | Display Name | Color Code | Glow / Animation |
| :--- | :--- | :--- | :--- |
| **Tier 1** | Ignition | `#e53935` (Red) | `flashGlowRed` |
| **Tier 2** | Charging | `#ffb300` (Amber) | `flashGlowAmber` |
| **Tier 3** | Ready | `#43a047` (Green) | `flashGlowGreen` |
| **Tier 4** | Power Up | `#8e24aa` (Purple) | `flashGlowPurple` |

### 3.3 Typography
- **Arcade Elements**: `'Press Start 2P', cursive`.
- **Instructional UI**: `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif`.

### 3.4 Component Specs
- **Arcade Buttons**: 3D effect created via `box-shadow: 0 6px 0 #222` and a `linear-gradient(90deg, rgba(255,255,255,0.6) 0%, rgba(255,255,255,0) 100%)` top highlight.
- **Power Meter**: 20px border-radius lights; `opacity: 0.3` (off), `opacity: 1.0` (on), `animation: glow` (current).
- **Welcome Toast**: Floating pill with `#0f0` border and `0 0 12px rgba(0, 255, 0, 0.8)` box-shadow.

---

## 4. Mastery & Progression Engine
### 4.1 Initialise vs. Normal Logic
| Rule | Initialise (Calibration) | Normal (Standard) |
| :--- | :--- | :--- |
| **Promotion** | 5-in-a-row correct **OR** 7/10 score. | 7/10 score (overall or rolling). |
| **Demotion** | **Score ≤ 4/10** triggers "Power Down" to lower tier. | Locked progression (No demotion). |
| **Visual State** | Ignition/Charging marked as "Assumed" (25% opacity fill). | Tiers earned through active play only. |
| **Completion** | Permanent one-way gateway to main system. | Sequential Level/Mission unlocking. |

### 4.2 The "7-of-10" Mechanics
- **Horizontal Shift**: The 10-box progress indicator remains static for questions 1-10. On question 11, the window shifts left, keeping the active question in the 10th slot.
- **Partial Progress**: On dashboards, completed tiers are solid. In-progress tiers show a partial fill width calculated as `(rollingScore / 7) * 100%` at 50% opacity.

---

## 5. Quiz Interaction Logic
### 5.1 Dynamic Formatting
- **Thousands Separator**: Universal `formatNumber` function applies commas to all numbers ≥ 1,000.
- **Equation Detection**: Equations (e.g., `12 + 5 = ?`) are automatically centered in an `.equations-block` with `1.8` line-height.
- **Sequence Labels**: The engine parses `[tens], [ones]` from question text and renders them as specific labels above multi-box inputs.

### 5.2 Input Suppression
- **`inputmode="none"`**: Applied to all text/sequence inputs to prevent mobile OS keyboards from obstructing the custom arcade keypad.
- **Enter Key Multi-Logic**: The `Enter` key acts as "Submit" if the field is active, and "Next" after feedback is displayed.

---

## 6. Dashboard & Curriculum Hierarchy
### 6.1 Unlocking Gateway
- **CDR Mapping**: 56 Missions across 9 Worlds (Number, Calculations, FDP, Ratio, Algebra, Measurement, Shapes, Position, Statistics).
- **The "Frontier" Rule**: A mission at Level N is only unlocked if all prerequisite missions at Level N-1 have achieved "Power Up" status.
- **Unavailable Levels**: Marked with a "—" (dash) based on `availableLevels` dictionary derived from the National Curriculum.

### 6.2 Tooltip System
- Hovering/Tapping any cell pulls real-time module descriptions from the `moduleData` object.
- **Smart Positioning**: Tooltips automatically switch between `.above` and `.below` classes based on viewport height.

---

## 7. Viewport & Responsive Specifications
### 7.1 Breakpoints & Layout Strategies
| Device Class | Resolution | Layout Logic | Keypad Default |
| :--- | :--- | :--- | :--- |
| **Phone** | `< 768px` | **Stacked**: No-scroll container (`100vh`). Header rows collapse. | **Always ON** |
| **Tablet** | `768px - 1024px` | **Side-by-Side**: Keyboard pinned to left or right. | **Always ON** |
| **Laptop** | `> 1024px` | **Centered**: 800px max-width container. | **OFF** (User Toggle) |

### 7.2 Component Adaptation
- **Phone Header**: Abbreviates Pundex names to single initials (`I`, `C`, `R`, `PU`) inside 32px circles.
- **Tablet Handedness**: In "Left-Handed" mode, `flex-direction: row-reverse` is applied to the content wrapper, swapping the question card and keypad positions.
- **Laptop Header**: Displays full World > Realm > Mission breadcrumb path.

---

## 8. Keyboard & Input Systems
### 8.1 Custom On-Screen Keypad
- **Suppression**: All text fields use `inputmode="none"` to block the OS native keyboard.
- **Dynamic Targeting**: The keypad uses `focusin` events to track the `activeInput`. It automatically routes numbers and operators to the currently focused sequence box or answer field.
- **Operators**: Includes dedicated buttons for `+`, `-`, `×`, and `÷`.

### 8.2 Physical Keyboard Integration
- **Multiple Choice Logic**:
    - **Keys**: `0-9`, `.`, `+`, `-`, `*`, `/`, `x`.
    - **Mapping**: `*` or `x` maps to `×`; `/` maps to `÷`.
    - **Buffer**: An **800ms input buffer** allows for multi-digit answer selection (e.g., typing "1" then "0" selects option 10).
- **Global Actions**:
    - **Enter**: Acts as "Submit Answer" when typing, and "Next Question" after feedback is shown.
    - **Backspace (Arcade)**: In the Pathway Selector, `Backspace` navigates the user back to the "Worlds" page.
- **PIN Input**: Automatically advances focus to the next field upon digit entry and returns focus on `Backspace`.

---

## 9. Data Schema & Storage
### 9.1 Supabase Table: `user_profile`
| Column | Type | Description |
| :--- | :--- | :--- |
| `user_id` | `UUID` (PK) | Unique identifier for the student. |
| `first_name` | `TEXT` | Student's first name. |
| `last_name` | `TEXT` | Student's last name. |
| `gamertag` | `TEXT` (Unique) | Public handle for the student. |
| `pin` | `TEXT` (4 digits) | Authentication credential. |
| `date_of_birth` | `DATE` | Used for automatic year group calculation. |
| `handedness` | `TEXT` | 'left' or 'right'. Controls UI layout. |
| `initialisation_complete` | `BOOLEAN` | Gateway flag for calibration phase. |
| `progress` | `JSONB` | Persistent store for Pundex/Mission mastery. |

### 9.2 Supabase Table: `user_adventure`
| Column | Type | Description |
| :--- | :--- | :--- |
| `serve_id` | `BIGINT` (PK) | Auto-incrementing log ID. |
| `user_id` | `UUID` (FK) | Reference to `user_profile`. |
| `question_id` | `INT` | Reference to the unique question. |
| `is_correct` | `BOOLEAN` | Result of the attempt. |
| `user_answer` | `TEXT` | The exact string submitted by the user. |
| `time_served` | `TIMESTAMPTZ` | When the question was first shown. |
| `time_submitted` | `TIMESTAMPTZ` | When the answer was submitted. |
| `batch_id` | `INT` | Unix timestamp identifying the session. |

### 9.3 Local Logging (CSV Format)
The File System Access API writes to `user_adventure.csv` using the following header:
`serve_id, user_id, question_id, time_served, time_submitted, is_correct, user_answer, batch_id`

---

## 10. Sitemap & Navigation Flow
1. **Login (`index.html`)**:
   - User enters PIN -> System checks `initialisation_complete`.
2. **Gateway Logic**:
   - IF `initialisation_complete == false` AND `year >= 2`: Route to **Initialise Dashboard**.
   - ELSE: Route to **Pathway Selector**.
3. **Dashboards**:
   - **Pathway Selector (`Pathway_Selector.html`)**: Grid of 9 Worlds -> 56 Missions.
   - **Initialise Dashboard (`progress_dashboard_initialise.html`)**: List of Calibration missions.
4. **Quiz Engine (`Q_Server.html` / `Q_Server_initialise.html`)**:
   - Loads `?cdr=CODE&mission=NAME&level=N`.
   - On Tier Complete: Show **Power Up Overlay**.
   - On Level Complete: Show **Level Up Overlay** -> Redirect to Dashboard.
   - On Initialisation Final Complete: Show **System Unlock Overlay** -> Permanent Redirect to Main System.

---

## 12. Future Roadmap: Memory Decay Integration
The next architectural evolution is the transition from "Linear Mastery" to a "Spaced Repetition" model based on the **Memory Decay Model**.

### 12.1 The "Biology of Memory" Engine
- **Spaced Repetition (SR)**: Move from "completing" a mission to "maintaining" it. The system will manage the biological forgetting curve.
- **7-Day Safety Window**: Newly learned skills will have a 7-day "Consolidation Plateau" where memory strength is treated as 100% before decay begins.
- **The 75% "Brain Workout"**: Refresh sessions will be triggered when calculated memory strength hits **75%** (The "Desirable Difficulty" threshold).
- **Expansion Factor (f = 2.5)**: Every successful "Refresh" session will multiply the interval until the next session by 2.5x.

### 12.2 Adaptive Ability Paths
The system will implement three distinct "Stability Profiles" based on initial calibration:
1. **Support Path ("Tricky")**: Baseline Stability `S=2`. Refreshes are closer together to prevent gaps.
2. **Steady Path ("OK")**: Baseline Stability `S=4`. Balanced interval growth.
3. **Natural Path ("Easy")**: Baseline Stability `S=10`. Longer intervals; reaches the 52-day "Maintenance Cycle" faster to prevent boredom.

### 12.3 Technical Implementation Specs
- **Decay Function**: `M(a, b) = min(100, 100 * exp(-(a-7)/b))` where `a` is days since learning and `b` is the stability constant.
- **Mastery Loop**: Utilize the Modulo operator `mod(x - Tm, W)` to create infinite periodic maintenance sessions once a student reaches the "Mastery Point."
- **Telemetry Enhancements**: Supabase will need to track `last_refresh_date`, `current_stability_interval`, and `assigned_ability_index`.

---

## 13. Functional Checklist for Rebuild
- [ ] **Auth**: 4-digit PIN + Supabase Profile Sync.
- [ ] **Logic**: Dual-logic progression (Initialise vs. Normal).
- [ ] **Input**: `inputmode="none"` + Custom Numeric Keypad.
- [ ] **Visuals**: Neon Glows + 10-Box Rolling Progress Indicator.
- [ ] **Responsive**: Side-by-Side Tablet layout with Handedness toggle.
- [ ] **Data**: Lowercase `questions/` directory pathing.
- **Power Up Animation**: Diagonal staircase light-up; `0.5s` pulse glow; `stars` pop-in at 42px.
- **Level Up Animation**: Old level number shrinks (`scale 0.7`), new level grows (`scale 1.3`) with `#00ff88` text-shadow.
- **Mission Complete**: `trophyBounce` animation (`0.8s` loop) with a `135deg` linear-gradient background.
