# edumerge Alumni Engagement Module

> **Product Strategy & Interactive Prototype**  
> Transforming alumni from passive database entries into active infrastructure for student placements

![Brand Colors](https://img.shields.io/badge/Navy%20Blue-%231E3A8A-blue)
![Brand Colors](https://img.shields.io/badge/Yellow-%23FBBF24-yellow)
![Status](https://img.shields.io/badge/Status-Assignment%20Submission-success)

---

## 📋 Overview

This repository contains a complete product strategy and working prototype for edumerge's Alumni Engagement Module—a solution designed to solve the chronic problem of dead alumni portals in Indian engineering colleges.

**The Core Insight:**  
Alumni become indispensable when they solve the college's #1 metric: **placements**. Not through vague networking, but through high-signal career intelligence that compounds daily.

---

## 📦 Repository Contents

```
.
├── Alumni_Module_Complete_Answers.docx    # Comprehensive answers to all 5 questions
├── alumni-prototype.jsx                    # Working React prototype
├── PRD_Alumni_Module.md                    # Full Product Requirements Document
├── DESIGN_DOC_Alumni_Module.md             # Complete Design System & Specifications
├── README.md                               # This file
├── LICENSE                                 # MIT License
└── .gitignore                              # Git ignore rules
```

---

## 🎯 The Five Questions (Answered)

### 1. The Opportunity
**Core Insight:** Alumni become infrastructure for placements when we design for micro-commitments (5-minute asks) that create measurable value for all stakeholders—students, alumni, and colleges.

**Why it works:**
- Students: Direct access to "how my senior got into Google" > generic training
- Alumni: Helping juniors takes 5 minutes + feels good > maintaining profiles for no reason  
- Colleges: Placement rates ↑ → admissions ↑ → revenue ↑

### 2. Product Positioning
**One-line pitch to skeptical principals:**
> "The alumni who got placed become the reason your next batch gets better offers—tracked, measured, and integrated into your placement cycle."

**Real competition:** LinkedIn + WhatsApp groups (not other ERPs)

**Our moat:** Structured data colleges can see + lower friction + integrated workflow

### 3. Gamification & UX
**Behavior incentivized:** Alumni responding to specific, low-effort student requests within 48 hours

**Cold-start solution:**
- Phase 1: Manual outreach to 50 recent alumni (2019-2023 batches)
- Phase 2: Micro-commitments via templated requests + one-click responses

**Gamification:**
- Batch Leaderboards (quarterly) → taps into class pride
- Individual Impact Scores → Bronze/Silver/Gold tiers with physical trophies
- Mission Mode for Students → personal campaign pages with progress bars

### 4. Monetization
**Three revenue streams:**

| Model | Who Pays | Revenue | Launch |
|-------|----------|---------|--------|
| **Recruiting-as-a-Service** | Companies | ₹15k-30k per hire | Primary |
| **Alumni Premium** | Alumni | ₹999/year | Month 6+ |
| **Data Licensing** | Ed-tech companies | TBD | Year 2+ |

### 5. Success Metrics
**North Star Metric:**  
Number of students who received actionable alumni help during placement season

**Leading Indicators:**
1. **Alumni Response Rate:** 60%+ within 48 hours
2. **Campaign Velocity:** 4+ placement cell campaigns/month

**Failure at 90 days:**
- <20% student engagement
- <10% alumni taking action  
- Placement cell hasn't sent a single campaign

---

## 🚀 Interactive Prototype

### Features Demonstrated

#### Student Flow
- ✅ Dashboard with Mission Mode active (Google drive in 12 days)
- ✅ Alumni discovery with credibility indicators (response rate, impact score)
- ✅ 4-step request flow (Referral / Resume Review / Career Chat / Mock Interview)
- ✅ Success state with mission progress update
- ✅ Smooth animations and micro-interactions

#### Alumni Flow
- ✅ Dashboard with Gold tier status & impact score
- ✅ Batch leaderboard showing competitive rankings
- ✅ Urgent requests with countdown timers
- ✅ One-click response options (Forward Resume / Intro to Team)

### Tech Stack
- **Framework:** React 18+
- **Icons:** Lucide React
- **Styling:** Tailwind CSS (inline styles for portability)
- **Brand Colors:**
  - Navy Blue: `#1E3A8A`
  - Yellow: `#FBBF24`
  - Black: `#000000`

### Running the Prototype

```bash
# If you want to run it locally (requires Node.js)
npx create-react-app alumni-demo
cd alumni-demo

# Replace src/App.js with alumni-prototype.jsx content
cp alumni-prototype.jsx src/App.js

# Start development server
npm start
```

**Alternative:** Copy the JSX code into [CodeSandbox](https://codesandbox.io/) or [StackBlitz](https://stackblitz.com/) for instant preview.

---

## 📖 Documentation

### Product Requirements Document (PRD)
65+ pages covering:
- User personas (Student, Alumni, Placement Cell Coordinator)
- Core user flows with decision trees
- Functional requirements for 6 modules
- Technical architecture & data models
- Implementation phases (0-4)
- Go-to-market strategy
- Risk mitigation

### Design Document
45+ pages covering:
- Complete design system (colors, typography, spacing)
- Component library with variants
- Screen-by-screen specifications
- Responsive design breakpoints
- Accessibility compliance (WCAG 2.1 AA)
- Animation & micro-interaction specs
- Dark mode considerations

---

## 🎨 Brand Identity

### Color System
```css
/* Primary Colors */
--navy-blue: #1E3A8A;    /* Trust, professionalism, authority */
--yellow: #FBBF24;        /* Achievement, energy, celebration */
--black: #000000;         /* Clarity, hierarchy */

/* Supporting Colors */
--white: #FFFFFF;
--gray-50: #F9FAFB;
--gray-200: #E5E7EB;
--gray-600: #6B7280;

/* Semantic Colors */
--success: #10B981;
--warning: #F59E0B;
--error: #EF4444;
```

### Typography
- **Font Family:** Inter, Arial, sans-serif
- **Headings:** Bold (700), Navy Blue
- **Body:** Regular (400), Black
- **CTAs:** Semibold (600), White on Navy or Black on Yellow

---

## 🔑 Key Assumptions

1. **Placement pressure is universal** across tier-2/3 engineering colleges
2. **Alumni have goodwill** but lack low-friction mechanisms
3. **Students are motivated** to reach out for placement help
4. **Placement cells are open** to tools with proven ROI
5. **LinkedIn is insufficient** due to noise and lack of structure
6. **Batch pride is strong** enough to drive competition
7. **Referrals materially improve** interview conversion (5-10x industry standard)

---

## 📊 Success Criteria

### Phase 1 (90 days, 5 pilot colleges)
- [ ] 50 alumni onboarded per college
- [ ] 60%+ alumni response rate within 48 hours
- [ ] 30% of final-year students receive alumni help
- [ ] Placement cells run 4+ campaigns during season

### Phase 2 (Year 1, 20 colleges)
- [ ] 50% of final-year students receive alumni help
- [ ] 15% improvement in placement rates
- [ ] ₹5L revenue per college (Recruiting-as-a-Service)
- [ ] 3 testimonials from placement coordinators

### Phase 3 (Year 2+)
- [ ] 70%+ of final-year students receive alumni help
- [ ] Alumni Premium: 100+ subscribers
- [ ] Cross-college network: 50,000+ alumni
- [ ] Measurable placement rate lift (before/after analysis)

---

## 🛠️ Technical Implementation

### Architecture (High-Level)
```
Frontend (React + Tailwind)
    ↓
Backend API (Node.js + Express)
    ↓
Database (PostgreSQL)
    ↓
External Integrations:
    - LinkedIn OAuth (profile import)
    - SendGrid (email notifications)
    - Twilio (SMS for urgent requests)
    - Mixpanel (analytics)
```

### Data Models (Simplified)
```sql
alumni {
  id, college_id, name, email, batch, branch,
  current_company, current_role,
  impact_score, tier, response_rate_48h
}

students {
  id, college_id, name, email, branch, year,
  target_companies[], target_roles[],
  resume_url, placement_status
}

requests {
  id, student_id, alumni_id,
  request_type, status,
  created_at, responded_at, outcome
}
```

---

## 🚧 Implementation Roadmap

### Phase 0: Discovery (Weeks 1-2)
- User interviews: 10 placement cells, 20 students, 10 alumni
- Validate assumptions
- Finalize feature set

### Phase 1: MVP (Weeks 3-10)
- Alumni onboarding (manual + LinkedIn)
- Student discovery with filtering
- 4 request types
- Email notifications
- Basic impact score

### Phase 2: Gamification (Weeks 11-16)
- Tier system (Bronze → Gold)
- Batch leaderboard
- Mission Mode
- In-app + SMS notifications

### Phase 3: Placement Cell Tools (Weeks 17-22)
- Campaign builder
- Automated outreach
- Analytics dashboard
- Manual matching override

### Phase 4: Monetization (Month 6+)
- Recruiting-as-a-Service portal
- Alumni Premium tier
- Payment integration
- Advanced analytics

---

## 🤝 Contributing

This is an assignment submission for edumerge APM hiring. However, feedback and suggestions are welcome:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Senior Product Manager**  
edumerge Alumni Module Assignment  
March 2026

---

## 🙏 Acknowledgments

- **edumerge team** for the thoughtful assignment brief
- **Indian engineering colleges** for the placement challenges that inspired this solution
- **Alumni & students** whose pain points shaped the product strategy

---

## 📧 Contact

For questions about this assignment submission:
- Open an issue in this repository
- Or contact through the edumerge hiring portal

---

## 🎓 Assignment Context

**Objective:** Design an Alumni module that becomes indispensable—to the college, the alumni, and the students.

**Deliverables:**
1. ✅ Answers to 5 strategic questions
2. ✅ Working clickable prototype
3. ✅ Comprehensive written documentation

**Status:** Complete and ready for evaluation

---

**Built with ❤️ for edumerge**
