# Design Document
## edumerge Alumni Engagement Module

**Version:** 1.0  
**Date:** March 20, 2026  
**Design Lead:** Senior Product Manager  
**Brand Colors:** Navy Blue (#1E3A8A), Yellow (#FBBF24), Black (#000000)

---

## Design Philosophy

### Core Principles

**1. Friction is the Enemy**
Every additional tap, scroll, or form field reduces engagement. Design for micro-commitments, not marathons.

**2. Make Impact Visible**
Alumni need to *see* their help working. Students need to *see* the path from request to interview.

**3. Social Proof Over Instructions**
"2019 batch helped 24 students" > "Here's how to help students"

**4. Integration Over Isolation**
This lives inside the existing ERP, not as a separate destination.

**5. Mobile-First Reality**
50% of students access on phones. 70% of alumni check notifications on phones.

---

## Brand System

### Color Palette

**Primary Colors:**
```
Navy Blue (#1E3A8A) - Trust, professionalism, institutional
  - Primary CTAs
  - Headers
  - Important information

Yellow (#FBBF24) - Energy, achievement, celebration
  - Success states
  - Achievements & badges
  - Highlights & accents

Black (#000000) - Authority, clarity, hierarchy
  - Body text
  - Icons
  - Borders
```

**Supporting Colors:**
```
White (#FFFFFF) - Clean, spacious
  - Backgrounds
  - Cards
  - Negative space

Gray Scale:
  - #F9FAFB (Light background)
  - #E5E7EB (Borders)
  - #6B7280 (Secondary text)
  - #374151 (Tertiary elements)

Semantic Colors:
  - Success: #10B981 (Green)
  - Warning: #F59E0B (Orange)
  - Error: #EF4444 (Red)
  - Info: #3B82F6 (Blue)
```

### Typography

**Font Family:**
```
Primary: Inter (clean, professional, excellent on screens)
Fallback: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif
```

**Type Scale:**
```
H1: 32px / 40px line-height / Bold (700)
H2: 24px / 32px / Bold (700)
H3: 20px / 28px / Semibold (600)
H4: 16px / 24px / Semibold (600)

Body Large: 16px / 24px / Regular (400)
Body: 14px / 20px / Regular (400)
Body Small: 12px / 16px / Regular (400)

Button: 14px / 20px / Semibold (600)
Caption: 12px / 16px / Medium (500)
```

### Spacing System

**8px Base Grid:**
```
4px  - Tight (icon-text gaps)
8px  - Compact (related elements)
16px - Standard (card padding, section gaps)
24px - Comfortable (between distinct sections)
32px - Spacious (major page sections)
48px - Extra spacious (page-level separation)
```

### Component Library

#### Buttons

**Primary Button (Navy Blue)**
```
Background: #1E3A8A
Text: #FFFFFF
Padding: 12px 24px
Border Radius: 8px
Font: Semibold 14px

Hover: #1E40AF (lighter navy)
Active: #1E3A8A with shadow
Disabled: #E5E7EB with gray text
```

**Secondary Button (Yellow Accent)**
```
Background: #FBBF24
Text: #000000
Padding: 12px 24px
Border Radius: 8px
Font: Semibold 14px

Hover: #F59E0B (darker yellow)
Active: #FBBF24 with shadow
```

**Tertiary Button (Outline)**
```
Background: Transparent
Border: 2px solid #E5E7EB
Text: #1E3A8A
Padding: 10px 22px (account for border)
Border Radius: 8px

Hover: Border #1E3A8A, Background #F9FAFB
```

#### Cards

**Standard Card**
```
Background: #FFFFFF
Border: 1px solid #E5E7EB
Border Radius: 12px
Padding: 20px
Shadow: 0 1px 3px rgba(0,0,0,0.1)

Hover: Border #1E3A8A, Shadow 0 4px 6px rgba(0,0,0,0.1)
```

**Elevated Card (Featured Content)**
```
Background: #FFFFFF
Border: 2px solid #1E3A8A
Border Radius: 12px
Padding: 24px
Shadow: 0 4px 6px rgba(30,58,138,0.1)
```

#### Badges & Tags

**Tier Badges**
```
Gold Tier:
  Background: #FEF3C7 (light yellow)
  Border: 1px solid #FBBF24
  Text: #92400E (dark brown)
  Icon: Trophy #FBBF24

Silver Tier:
  Background: #F3F4F6
  Border: 1px solid #D1D5DB
  Text: #374151
  Icon: Star #9CA3AF

Bronze Tier:
  Background: #FEF2F2
  Border: 1px solid #FCA5A5
  Text: #991B1B
  Icon: Award #F87171
```

**Status Tags**
```
Active: Green background, dark green text
Pending: Yellow background, dark yellow text
Inactive: Gray background, dark gray text

Padding: 4px 12px
Border Radius: 12px (pill shape)
Font: 12px Semibold
```

#### Input Fields

**Text Input**
```
Border: 1px solid #E5E7EB
Border Radius: 8px
Padding: 10px 14px
Font: 14px Regular
Background: #FFFFFF

Focus: Border #1E3A8A, Shadow 0 0 0 3px rgba(30,58,138,0.1)
Error: Border #EF4444, Background #FEF2F2
Success: Border #10B981, Background #F0FDF4
```

**Select Dropdown**
```
Same as Text Input
Icon: Chevron down, #6B7280
```

#### Icons

**System Icons:**
```
Library: Lucide React (consistent, open-source)
Size: 20px standard, 16px small, 24px large
Color: Inherits from parent or #6B7280 (gray)
Stroke Width: 2px
```

**Commonly Used Icons:**
- Users: Group/team representation
- Briefcase: Career/job related
- Award/Trophy: Achievements
- TrendingUp: Progress/growth
- Send: Submit/send actions
- CheckCircle: Success states
- Clock: Time-sensitive
- Target: Goals/missions
- Zap: Urgent/priority
- Star: Favorites/featured

---

## Key Screens & Flows

### 1. Student Dashboard (Landing State)

**Layout:**
```
┌─────────────────────────────────────────┐
│ [Hero Banner - Navy Blue Gradient]     │
│   Welcome back, Priya Sharma           │
│   Placement season is here.            │
│   [3 Stat Cards - White/20% opacity]   │
│     Alumni Connections | Referrals | Days│
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ [Mission Mode Alert - Yellow Border]   │
│ 🎯 Active: Google Campus Drive         │
│ Connect with 3 Google alumni           │
│ [Progress Bar: 1/3 - Yellow fill]      │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ ⚡ Top Matches for Your Target Roles   │
│                                         │
│ ┌───────────────────────────────────┐  │
│ │ [Avatar] Rahul Verma              │  │
│ │ Product Manager at Google         │  │
│ │ Batch 2019 • CSE                  │  │
│ │ ✓ 95% response │👥 Helped 12      │  │
│ │ [🏆 Gold Badge]                    │  │
│ │                                    │  │
│ │ [Request Referral →] [View Profile]│  │
│ └───────────────────────────────────┘  │
│                                         │
│ [Repeat for 2-3 more alumni cards]     │
└─────────────────────────────────────────┘
```

**Visual Hierarchy:**
1. **Hero Banner** (Navy gradient, white text) - Immediate context
2. **Mission Mode** (Yellow accent, prominent) - Creates urgency
3. **Alumni Cards** (White cards, navy CTAs) - Core action

**Interactions:**
- Tap alumni card → Request flow
- Tap "View Profile" → Alumni detail modal
- Mission progress bar → Visual feedback on goal

**Micro-interactions:**
- Cards lift on hover (shadow + border change)
- Stats count up on page load (number animation)
- Progress bar fills with smooth animation

---

### 2. Alumni Card Component (Detailed)

**Visual Design:**
```
┌─────────────────────────────────────────────────┐
│  [RV]  Rahul Verma                    [🏆 Gold] │
│        Product Manager at Google                │
│        Batch 2019 • CSE                         │
│        ───────────────────────────────────      │
│        ✓ 95% response   👥 Helped 12 students   │
│        🕐 Last active: 2 hours ago              │
│                                                 │
│  [Request Referral →────]  [View Profile]      │
└─────────────────────────────────────────────────┘
```

**Component Breakdown:**

**Avatar:**
- Size: 56px circle
- Background: Navy to Purple gradient
- Initials: White, 18px Bold
- Border: 2px solid white (inside)

**Name & Title:**
- Name: 18px Bold, Black
- Role: 14px Regular, #6B7280
- Batch/Branch: 12px Regular, #9CA3AF

**Credibility Indicators:**
- Response rate: Green checkmark + percentage
- Students helped: Users icon + number
- Last active: Clock icon + time (if < 24h, show exact; if > 24h, show "X days ago")

**Tier Badge:**
- Position: Top right
- Gold: Yellow background, dark text, trophy icon
- Silver: Gray background, trophy icon
- Bronze: Orange tint, trophy icon

**CTAs:**
- Primary: "Request Referral" - Navy button, full width or 60%
- Secondary: "View Profile" - Outline button, 40%
- On mobile: Stack vertically

---

### 3. Request Flow (Multi-Step)

**Step 1: Choose Request Type**
```
┌─────────────────────────────────────────┐
│ ← Back to Dashboard                     │
│                                         │
│ [RV Avatar] Rahul Verma                 │
│ Product Manager at Google               │
│ 🟢 Usually responds within 24 hours     │
│                                         │
│ ─────────────────────────────────────   │
│                                         │
│ What do you need help with?             │
│                                         │
│ ┌─────────────────────────────────────┐│
│ │ ○ Referral for a role               ││
│ │   Get referred for a role at Google ││
│ └─────────────────────────────────────┘│
│                                         │
│ ┌─────────────────────────────────────┐│
│ │ ○ Resume review (5 min)             ││
│ │   Quick feedback on your resume     ││
│ └─────────────────────────────────────┘│
│                                         │
│ ┌─────────────────────────────────────┐│
│ │ ○ 15-min career chat                ││
│ │   Ask about their journey           ││
│ └─────────────────────────────────────┘│
│                                         │
│ ┌─────────────────────────────────────┐│
│ │ ○ Mock interview                    ││
│ │   Practice for a specific role      ││
│ └─────────────────────────────────────┘│
└─────────────────────────────────────────┘
```

**Design Details:**
- Radio buttons: Navy when selected, gray when not
- Cards: Border changes to navy when selected, background to light blue tint
- Hover state: Slight elevation, border preview

**Step 2: Additional Context (if Referral selected)**
```
┌─────────────────────────────────────────┐
│ Which role at Google?                   │
│                                         │
│ ┌─────────────────────────────────────┐│
│ │ e.g., Product Manager Intern        ││
│ └─────────────────────────────────────┘│
│                                         │
│ ℹ️ Your resume will be auto-attached   │
└─────────────────────────────────────────┘
```

**Step 3: Personal Note (Optional)**
```
┌─────────────────────────────────────────┐
│ Add a personal note (optional)          │
│                                         │
│ ┌─────────────────────────────────────┐│
│ │ Hi Rahul! I'm really interested in  ││
│ │ product roles and would love your   ││
│ │ help with a referral...             ││
│ │                                     ││
│ └─────────────────────────────────────┘│
│ 💡 Keep it brief - alumni appreciate   │
│    concise requests                     │
└─────────────────────────────────────────┘
```

**Step 4: Confirmation**
```
┌─────────────────────────────────────────┐
│              [Send Request]             │
└─────────────────────────────────────────┘
```
- Button: Full width, navy, bold
- Disabled state: Gray until request type selected

**Step 5: Success State**
```
┌─────────────────────────────────────────┐
│          [✓ Checkmark - Green]          │
│                                         │
│          Request Sent!                  │
│                                         │
│  Rahul typically responds within        │
│  24 hours. You'll get a notification.   │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │ While you wait...                │  │
│  │ Mission Progress: 2 of 3 🎯      │  │
│  └──────────────────────────────────┘  │
│                                         │
│        [Back to Dashboard]              │
└─────────────────────────────────────────┘
```

**Design Details:**
- Success icon: Large (64px), green circle background, white checkmark
- Yellow accent box: Light yellow background, dark text
- CTA: Navy button, centered

---

### 4. Alumni Dashboard

**Layout:**
```
┌─────────────────────────────────────────┐
│ [Hero - Navy Gradient]                  │
│   Welcome back, Rahul                   │
│   🏆 Gold Tier - Impact Score: 850      │
│   [3 Stats: Requests | Helped | Rate]   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ 🔥 Batch Leaderboard - Q4 2025          │
│                                         │
│ #1 2019 Batch (Your Batch) 🥇          │
│     24 students helped | 87% response   │
│                                         │
│ #2 2020 Batch                           │
│     18 students helped | 82% response   │
│                                         │
│ #3 2018 Batch                           │
│     15 students helped | 79% response   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ ⚡ Urgent Requests (18 hours left)      │
│                                         │
│ ┌──────────────────────────────────┐   │
│ │ Amit Patel • CSE Final Year      │   │
│ │ Needs: Referral for Google       │   │
│ │ ⏱️ 18 hours to respond            │   │
│ │                                   │   │
│ │ [Forward Resume] [Intro to Team]  │   │
│ └──────────────────────────────────┘   │
│                                         │
│ [Show 2-3 more pending requests]        │
└─────────────────────────────────────────┘
```

**Visual Hierarchy:**
1. **Hero** - Status, tier, achievement
2. **Leaderboard** - Social proof, competition
3. **Pending Requests** - Action required

**Interactions:**
- Tap request card → Expand to full details
- One-click actions: "Forward Resume" directly triggers email draft
- Leaderboard: Tap to see full rankings

---

### 5. Placement Cell Dashboard

**Layout:**
```
┌─────────────────────────────────────────┐
│ Campaign Performance - Placement 2025   │
│                                         │
│ ┌─────────┬─────────┬─────────┬───────┐│
│ │ Total   │ Active  │ Response│ Place-││
│ │ Requests│ Alumni  │ Rate    │ ments ││
│ │   142   │   87    │   64%   │  12   ││
│ └─────────┴─────────┴─────────┴───────┘│
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ [+ Create New Campaign]                 │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ Recent Campaigns                        │
│                                         │
│ Google SWE Drive - Nov 20               │
│ 12 alumni → 7 responded → 5 interviews  │
│ [View Details]                          │
│                                         │
│ Microsoft PM Referrals - Nov 10         │
│ 8 alumni → 6 responded → 3 interviews   │
│ [View Details]                          │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ Funnel Visualization                    │
│ [Chart: Requests → Responses →          │
│  Interviews → Offers]                   │
└─────────────────────────────────────────┘
```

**Design Details:**
- Stats cards: White background, navy numbers, gray labels
- Campaign cards: Show status badge (active/completed), engagement metrics
- Funnel chart: Navy → Yellow gradient showing conversion

---

## Responsive Design

### Mobile Breakpoints

**Small (< 640px):**
- Single column layout
- Cards full width
- Stack buttons vertically
- Reduce padding (16px → 12px)
- Hero stats: 2 columns instead of 3

**Medium (640px - 1024px):**
- 2 column layout for cards
- Side-by-side buttons (60/40 split)
- Standard padding

**Large (> 1024px):**
- 3 column layout for cards
- Sidebar for navigation
- Maximum content width: 1280px (centered)

### Touch Targets

**Minimum:** 44px × 44px (Apple Human Interface Guidelines)
**Preferred:** 48px × 48px

**Implementation:**
- Buttons: 48px height minimum
- Cards: Entire card tappable, not just button
- Icons: 24px visible, 44px tap area

---

## Animations & Transitions

### Micro-interactions

**Card Hover:**
```css
transition: all 0.2s ease-in-out;
hover: transform: translateY(-2px);
       box-shadow: 0 4px 12px rgba(30, 58, 138, 0.15);
```

**Button Click:**
```css
active: transform: scale(0.98);
        box-shadow: inset 0 2px 4px rgba(0,0,0,0.1);
```

**Progress Bar Fill:**
```css
animation: fill 0.8s ease-out;
@keyframes fill {
  from { width: 0%; }
  to { width: 33%; }
}
```

**Success State:**
```css
Checkmark: Draw animation (0.6s)
Text: Fade in with slight slide up (0.4s, delay 0.2s)
```

### Page Transitions

**Between Views:**
```
Fade out current (0.2s) → Fade in next (0.3s)
No slide animations (feel janky on mobile)
```

**Modal/Drawer:**
```
Background: Fade in (0.2s)
Content: Slide up from bottom on mobile, scale from center on desktop
```

---

## Accessibility

### WCAG 2.1 Level AA Compliance

**Color Contrast:**
- Navy (#1E3A8A) on White: 8.59:1 (AAA)
- Yellow (#FBBF24) on White: 1.83:1 (Fail - use for accents only, not text)
- Black on White: 21:1 (AAA)
- Gray (#6B7280) on White: 4.54:1 (AA)

**Text Sizing:**
- Minimum body text: 14px (0.875rem)
- Users can zoom to 200% without loss of functionality
- Relative units (rem, em) for all text

**Keyboard Navigation:**
- All interactive elements accessible via Tab
- Focus indicators: 2px navy outline, 4px offset
- Skip to main content link
- Modal traps focus until dismissed

**Screen Reader Support:**
- Semantic HTML (header, nav, main, section, article)
- ARIA labels for icons
- ARIA live regions for notifications
- Alt text for all images/avatars

**Testing:**
- Lighthouse accessibility score > 95
- Screen reader testing: NVDA (Windows), VoiceOver (iOS)
- Keyboard-only navigation testing

---

## Design System Implementation

### Component Documentation

Each component documented with:
- Visual examples (light/dark mode)
- Code snippets (React)
- Props/variants
- Accessibility notes
- Do's and Don'ts

**Example: Button Component**
```jsx
// Primary Button
<Button 
  variant="primary" 
  size="medium"
  icon={<Send />}
  onClick={handleSubmit}
  disabled={!isValid}
>
  Send Request
</Button>

// Props:
// variant: 'primary' | 'secondary' | 'tertiary'
// size: 'small' | 'medium' | 'large'
// icon: ReactNode (optional, left-aligned)
// disabled: boolean
// fullWidth: boolean
```

### Design Tokens (CSS Variables)

```css
:root {
  /* Colors */
  --color-navy: #1E3A8A;
  --color-navy-light: #1E40AF;
  --color-navy-dark: #1E3A8A;
  
  --color-yellow: #FBBF24;
  --color-yellow-light: #FCD34D;
  --color-yellow-dark: #F59E0B;
  
  --color-black: #000000;
  --color-white: #FFFFFF;
  
  --color-gray-50: #F9FAFB;
  --color-gray-200: #E5E7EB;
  --color-gray-400: #9CA3AF;
  --color-gray-600: #6B7280;
  --color-gray-800: #374151;
  
  /* Spacing */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  
  /* Border Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-full: 9999px;
  
  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
  --shadow-md: 0 1px 3px rgba(0,0,0,0.1);
  --shadow-lg: 0 4px 6px rgba(0,0,0,0.1);
  --shadow-xl: 0 10px 15px rgba(0,0,0,0.1);
}
```

---

## Motion Design Principles

### Purpose-Driven Animation

**Use animation to:**
1. **Direct attention** - Guide user to important changes
2. **Provide feedback** - Confirm actions happened
3. **Show relationships** - Connect cause and effect
4. **Add delight** - Humanize the interface (sparingly)

**Avoid animation for:**
- Decoration without purpose
- Slowing down user tasks
- Creating motion sickness (parallax, excessive transforms)

### Timing Functions

```css
/* Standard easing */
--ease-in-out: cubic-bezier(0.4, 0.0, 0.2, 1);

/* Snappy interactions */
--ease-out: cubic-bezier(0.0, 0.0, 0.2, 1);

/* Smooth entrances */
--ease-in: cubic-bezier(0.4, 0.0, 1, 1);
```

### Duration Scale

```
Instant: 0ms (state changes)
Quick: 100ms (hovers, simple transitions)
Standard: 200ms (page elements, modals)
Deliberate: 300ms (major state changes)
Slow: 500ms+ (use sparingly, e.g., success celebrations)
```

---

## Notification Design

### In-App Notifications

**Toast (Bottom-Right on Desktop, Top on Mobile):**
```
┌─────────────────────────────────────┐
│ [✓] Rahul accepted your request!   │
│     He'll send the referral today.  │
│                              [×]    │
└─────────────────────────────────────┘
```

**Styling:**
- Success: Green left border, white background, green icon
- Info: Navy left border, white background, info icon
- Warning: Yellow left border, white background, alert icon
- Error: Red left border, white background, error icon

**Behavior:**
- Auto-dismiss: 5 seconds
- User can dismiss: X button
- Max 3 toasts stacked
- Slide in from right (desktop) or top (mobile)

### Email Notifications

**Template Structure:**
```
[edumerge Logo - Navy]

Hi Rahul,

[Main Message - Black text, 16px]

[Call-to-Action Button - Navy background, yellow on hover]

[Secondary Info - Gray text, 14px]

[Footer - Gray text, 12px]
Unsubscribe | Preferences
```

**Branding:**
- Header: Navy bar with yellow accent
- Logo: edumerge wordmark + college name
- Signature: Navy text, "Team edumerge"

---

## Error States

### Empty States

**No Alumni Matches:**
```
┌─────────────────────────────────────────┐
│          [🔍 Search Icon - Gray]        │
│                                         │
│     No alumni found for your targets    │
│                                         │
│  Try adjusting your target companies    │
│  or roles in your placement profile.    │
│                                         │
│        [Update Preferences]             │
└─────────────────────────────────────────┘
```

**No Requests Yet (Alumni):**
```
┌─────────────────────────────────────────┐
│          [✉️ Mail Icon - Gray]          │
│                                         │
│      No requests yet this month         │
│                                         │
│  Students will reach out when they      │
│  need help. You'll be notified!         │
│                                         │
│        [View Impact Score]              │
└─────────────────────────────────────────┘
```

### Error Messages

**Form Validation:**
```
❌ Please select a request type before sending
[Appears below buttons, red text, 14px]
```

**Network Error:**
```
┌─────────────────────────────────────────┐
│  ⚠️ Couldn't send request               │
│                                         │
│  Please check your connection and       │
│  try again.                             │
│                                         │
│        [Try Again]                      │
└─────────────────────────────────────────┘
```

---

## Loading States

### Skeleton Screens

**Alumni Card Loading:**
```
┌─────────────────────────────────────────┐
│  [Gray Circle]  [Gray Bar - 60%]        │
│                 [Gray Bar - 40%]        │
│                 [Gray Bar - 30%]        │
│                                         │
│  [Gray Bar - 80%]                       │
│                                         │
│  [Gray Button] [Gray Button]            │
└─────────────────────────────────────────┘
```

**Implementation:**
- Pulse animation: Opacity 0.5 → 1.0 → 0.5 (1.5s loop)
- Same dimensions as actual content
- Graceful transition to real content (fade)

### Spinners

**Use sparingly:**
- Button loading: Small spinner (16px) replacing button text
- Page loading: Centered spinner (32px) with "Loading..." text below

**Navy spinner on white background, yellow on navy background**

---

## Iconography System

### Icon Usage Rules

**When to use icons:**
- To reinforce text labels (not replace them)
- For universal actions (search, settings, close)
- In tight spaces where text won't fit

**When NOT to use icons:**
- As sole labels for unfamiliar actions
- Decoratively without function
- When text is clearer

### Custom Icons

**Trophy (Tier Badges):**
- Gold: Filled trophy, yellow (#FBBF24)
- Silver: Outlined trophy, gray
- Bronze: Filled medal, orange tint

**Mission Target:**
- Bullseye icon, yellow center
- Used for Mission Mode indicators

---

## Data Visualization

### Charts (Placement Cell Dashboard)

**Funnel Chart:**
```
┌──────────────────────────────────────┐
│  Requests       142 ████████████████ │
│  Responses       91 ███████████      │
│  Interviews      34 ██████           │
│  Offers          12 ███              │
└──────────────────────────────────────┘
```

**Color Coding:**
- Bars: Navy gradient (dark to light)
- Hover: Yellow highlight
- Labels: Black, right-aligned

**Leaderboard Table:**
```
┌────┬─────────┬──────────┬───────────┐
│ #  │ Batch   │ Helped   │ Response  │
├────┼─────────┼──────────┼───────────┤
│ 🥇 │ 2019    │    24    │   87%     │
│ 🥈 │ 2020    │    18    │   82%     │
│ 🥉 │ 2018    │    15    │   79%     │
│ 4  │ 2021    │    12    │   75%     │
└────┴─────────┴──────────┴───────────┘
```

**Styling:**
- Header row: Navy background, white text
- Odd rows: White
- Even rows: Light gray (#F9FAFB)
- Borders: 1px solid #E5E7EB
- Top 3: Medal emoji instead of number

---

## Dark Mode Considerations

**Phase 1: Not implementing dark mode**
- Focus on core experience first
- 90% of college ERP usage is daytime

**Phase 2+: If implementing**

**Color Adjustments:**
```
Navy → Lighter blue (#3B82F6)
Yellow → Slightly desaturated (#F59E0B)
Black text → White (#FFFFFF)
White backgrounds → Dark gray (#1F2937)
Light grays → Medium grays
```

**Preserve:**
- Tier badge colors (still recognizable)
- Success/error semantics (green/red)
- Brand identity (navy + yellow still prominent)

---

## Prototype Requirements

### What to Build

**Scope:** Single high-fidelity flow showing core interaction

**User Journey:**
1. Student lands on dashboard (mission mode active)
2. Sees 3 matched alumni
3. Taps one alumni card
4. Goes through request flow (4 steps)
5. Sees success state
6. Returns to dashboard (mission progress updated)

**Alternate View:**
- Alumni dashboard with pending requests
- Shows batch leaderboard
- One-click response to student request

### Technical Stack

**Option 1: Lovable.dev**
- AI-assisted design tool
- Rapid prototyping
- Shareable links

**Option 2: Vercel + v0.dev**
- v0.dev for initial components
- Deploy on Vercel
- Custom domain

**Option 3: Plain HTML/CSS/JS**
- Single-page app
- Tailwind CSS for styling
- Vanilla JS for interactions
- Host on GitHub Pages

### Deliverables

1. **Live Link:** Functioning prototype accessible via URL
2. **Design Annotations:** PDF explaining design decisions
3. **Component Library:** Documented reusable components
4. **Accessibility Report:** WCAG compliance checklist

---

## Implementation Handoff

### For Developers

**File Structure:**
```
/src
  /components
    /Button
      Button.jsx
      Button.css
      Button.test.jsx
    /AlumniCard
    /RequestFlow
    /Dashboard
  /styles
    /tokens.css (design system variables)
    /global.css
  /utils
    /analytics.js
    /notifications.js
```

**Component Props Documentation:**
```jsx
/**
 * AlumniCard Component
 * 
 * @param {Object} alumni - Alumni data object
 * @param {string} alumni.name - Full name
 * @param {string} alumni.company - Current company
 * @param {string} alumni.role - Current role
 * @param {string} alumni.batch - Graduation year
 * @param {number} alumni.responseRate - Percentage (0-100)
 * @param {number} alumni.impactScore - Total impact score
 * @param {string} alumni.tier - 'Gold' | 'Silver' | 'Bronze'
 * @param {function} onRequestClick - Handler for request button
 * @param {function} onProfileClick - Handler for profile view
 */
```

### Design QA Checklist

**Before Launch:**
- [ ] All colors from brand palette
- [ ] Consistent spacing (8px grid)
- [ ] Typography scale followed
- [ ] Button states work (hover, active, disabled)
- [ ] Responsive on mobile (test 375px, 768px, 1024px)
- [ ] Accessibility audit passed
- [ ] Loading states implemented
- [ ] Error states handled
- [ ] Empty states designed
- [ ] Success animations smooth

---

## Future Enhancements

### Phase 2 Features

**Advanced Filtering:**
- Filter alumni by: location, company size, career path
- Save favorite alumni
- Block/unmatch if inappropriate

**Rich Profiles:**
- Alumni can add: career timeline, blog posts, office hours
- Students can see: common connections, shared interests

**Video Intros:**
- Alumni record 30-second intro videos
- Shows up in profile, increases trust

**Mentorship Programs:**
- Long-term matching (not one-off requests)
- Structured programs (6 months, quarterly check-ins)

---

## Appendix: Design Rationale

### Why Navy Blue + Yellow?

**Navy Blue (#1E3A8A):**
- **Trust:** Associated with education, institutions, reliability
- **Professionalism:** Serious enough for college administration
- **Contrast:** Works well on white, readable
- **Cultural:** Neutral across India, no regional associations

**Yellow (#FBBF24):**
- **Achievement:** Gold medals, trophies, success
- **Energy:** Motivational, action-oriented
- **Visibility:** High contrast, draws attention
- **Optimism:** Counterbalances serious navy

**Black (#000000):**
- **Clarity:** Maximum readability for body text
- **Authority:** Professional, no-nonsense
- **Hierarchy:** Strong contrast with navy and yellow

### Why This Layout?

**Dashboard-First Design:**
- Students check ERP daily → put value on landing page
- Alumni check infrequently → notifications bring them back
- Placement cells need overview → dashboard shows impact

**Card-Based UI:**
- Mobile-friendly (tappable, scrollable)
- Modular (easy to add/remove alumni)
- Familiar (LinkedIn, Twitter, Instagram all use cards)

**Mission Mode Prominence:**
- Creates urgency (placement drives are time-sensitive)
- Gamifies boring task (connect with alumni → game quest)
- Shows progress (humans love completion bars)

---

**Document Owner:** Senior Product Manager, edumerge  
**Collaborators:** UX Designer, Frontend Lead, Accessibility Specialist  
**Last Updated:** March 20, 2026  
**Next Review:** Post-prototype testing
