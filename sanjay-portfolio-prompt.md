# Master Prompt — Sanjay's Portfolio Website

Copy everything below into your AI website builder (Claude, v0, Lovable, Bolt, Cursor, etc.) in one shot.

---

Create a **premium, modern, production-ready personal portfolio website** for **Sanjay**, a Software Developer, Web Developer, and affordable coding-course creator. The site must feel like a premium technology startup / editorial design studio site — not a basic student portfolio template.

## VISUAL DIRECTION (this is the most important part — match this exactly)

Blend two references:

1. **Dark tech editorial photo reference** — deep charcoal/black background, the subject lit softly against it, minimal thin-line icon badges with small uppercase labels floating around them in muted teal/white, generous negative space, a quiet "profile card" energy rather than a busy dashboard.
2. **"DC — Elegant Aesthetic Metal Portfolio" (LAIN UI/UX, Dribbble)** — minimalist, high-contrast black-and-white editorial layout, oversized bold sans-serif headings, tight professional grid, restrained color, materials/craft treated like hero imagery, lots of breathing room, confident typography-led hierarchy over decoration.

Fuse these into: **dark charcoal/black canvas + oversized confident typography + restrained metallic/teal accent + thin-line iconography + generous whitespace + editorial grid**, rather than a busy, colorful "developer template" look.

Specifics:
- Background: black / deep charcoal (#0A0A0B–#121214 range), never pure flat black — use subtle gradients and noise/grid texture
- Accent: one restrained metallic or teal-glow accent color, used sparingly (glows, underlines, icon strokes, gradient text) — not everywhere
- Typography: large, confident, editorial sans-serif headings (think 64–96px hero type on desktop), tight letter-spacing, strong hierarchy between headline / subhead / body
- Iconography: thin-line, monochrome-with-accent-stroke icons (matching the floating skill-badge style in the photo), not filled cartoon icons
- Cards: glassmorphism, rounded corners, minimal 1px borders, soft glow on hover — never boxy or cluttered
- Motion: subtle scroll-reveal, fade-ins, magnetic buttons, floating badges — restrained, never busy
- Overall mood: **quiet confidence and craft**, like a design studio site, applied to a developer/educator brand

Avoid: cheap templates, excessive color, cartoonish UI, crowded layouts, generic stock-photo look.

## BRAND

- **Name:** Sanjay
- **Title:** Software Developer | Web Developer | Coding Educator
- **Brand message:** "Build Skills. Build Projects. Build Your Future."
- **Intro line:** "I build modern digital experiences and help students learn practical software development through affordable, project-based courses."
- Communicate: technology, innovation, practical learning, affordable education, professional growth, student-friendly teaching, career growth.

## TECH STACK

React + TypeScript + Tailwind CSS, modern component architecture. Reusable components: `Navbar, Hero, TechStack, About, Mission, Skills, Projects, Courses, Benefits, Roadmap, Services, Philosophy, GitHub, Testimonials, Contact, Footer`. Store all personal content in one centralized config/data file for easy editing later.

## NAVIGATION

Sticky navbar, logo **SANJAY.DEV**. Links: Home, About, Skills, Projects, Courses, Services, Contact. Right CTA: **Start Learning**. Collapses to a clean hamburger menu on mobile; stays visible on scroll.

## HERO SECTION

- Badge: **AVAILABLE FOR PROJECTS & COLLABORATIONS**
- Heading: **"I Build Digital Experiences & Teach the Skills Behind Them."** — highlight "Digital Experiences" with a premium gradient
- Subtext: "Hi, I'm Sanjay — a software developer and web development educator focused on building modern applications and helping students learn practical coding skills through affordable courses."
- Primary CTA: **Explore My Work** · Secondary CTA: **Explore Courses**
- Availability indicator: 🟢 Available for opportunities
- Right side: floating code-editor window with:
```javascript
const developer = {
  name: "Sanjay",
  role: "Software Developer",
  focus: ["Web Development", "Projects", "Teaching"],
  mission: "Build. Learn. Share."
};
```
plus floating tech badges (HTML, CSS, JavaScript, React, Node.js, Firebase, Git, GitHub) with subtle float animation — styled like the thin-line labeled badges in the photo reference.

## TECH STRIP

"TECHNOLOGIES I WORK WITH" — smooth horizontal auto-scroll of logos: HTML, CSS, JavaScript, React, Node.js, Python, Firebase, MongoDB, Git, GitHub.

## ABOUT

Heading: **More Than Just Code.**
Paragraph: "I'm passionate about software development, modern web technologies, and practical education. I enjoy turning ideas into useful digital products and breaking complex technical concepts into simple, understandable lessons."
Two columns: left = intro text; right = stat cards with **editable placeholders** (do not invent numbers): `XX+ Projects Built`, `XX+ Students Reached`, `XX+ Technologies`, `XX Courses`.

## MISSION

Heading: **My Mission** — "Technology should be accessible to everyone. My goal is to make software development easier to understand and more affordable for students who want to build real skills."
Three pillars: **Build** (create useful real-world applications) · **Learn** (continuously improve technical knowledge) · **Share** (help others learn through affordable practical courses).

## SKILLS — "My Technical Arsenal"

Interactive cards with icon + name + short description, grouped:
- **Frontend:** HTML5, CSS3, JavaScript, React, Tailwind CSS, Responsive Design
- **Backend:** Node.js, Express.js, REST APIs, Firebase
- **Database:** Firebase Firestore, MongoDB, MySQL
- **Programming:** JavaScript, Python, Java, Data Structures & Algorithms
- **Tools:** Git, GitHub, VS Code, Figma

## PROJECTS — "Things I've Built"

Subhead: "Turning ideas into functional digital experiences." Large cards, each with image, title, description, tech stack, GitHub button, Live Demo button.

1. **College Leave Management System** — "A digital leave-management solution designed to simplify student leave requests and administrative workflows." · HTML • CSS • JavaScript • Firebase · Web Application
2. **College Bus Tracking System** — "A web-based transportation solution concept designed to provide students with easier access to college bus tracking and transportation information." · HTML • CSS • JavaScript • Maps API · Web Application
3. **Fitness & Nutrition Application** — "A fitness-focused application concept featuring BMI tracking, calorie tracking, macro tracking, food search, weight tracking, and nutrition-related tools." · Flutter • Firebase • APIs · Mobile Application
4. **Autonomous Plastic Waste Collector** — "An environmental technology project concept focused on using autonomous technology to help collect plastic waste from water surfaces." · Robotics • IoT • Automation · Innovation

CTA: **View All Projects →**

## COURSES — "Learn. Build. Launch."

Subhead: "Affordable courses designed to help beginners turn coding knowledge into real-world projects." Badge: **AFFORDABLE • PRACTICAL • PROJECT-BASED**

1. **Web Development — Beginner to Advanced** — HTML, CSS, JavaScript, Responsive Design, Git & GitHub, Real-world Projects
2. **Frontend Development** — HTML, CSS, JavaScript, React, UI Development, Responsive Design, Projects
3. **Full Stack Web Development** — Frontend, Backend, APIs, Authentication, Databases, Deployment, Full Stack Projects
4. **Programming & DSA** — Programming Fundamentals, Arrays, Linked Lists, Stack, Queue, Trees, Graphs, Sorting, Searching, Problem Solving

Each card: CTA **View Course**, editable price **Starting from ₹XXX**.

## WHY LEARN WITH ME

Six cards: **Affordable · Practical · Beginner Friendly · Project Based · Career Focused · Continuous Learning** (one line of description each, as in the brief).

## ROADMAP — "Your Journey From Beginner to Developer"

Animated vertical/horizontal timeline: Programming Fundamentals → HTML & CSS → JavaScript → Frontend Development → Backend Development → Databases & APIs → Git & GitHub → Real-World Projects → Deployment → Full Stack Developer. Vertical on mobile.

## SERVICES — "What I Can Help You Build"

Website Development · Web Applications · Student Projects · Portfolio Websites · Frontend Development · Coding Training (one-line description each).

## PHILOSOPHY

Large quote: **"Don't just learn to code. Learn to build."** Supporting line: "Every concept becomes more valuable when you can use it to solve a real problem." Animated code snippets faintly in the background.

## GITHUB

Heading: **Open Source & Code** — "Explore my projects, experiments, and development journey." Link: **View GitHub Profile →** (editable URL). Include a GitHub-style contribution graph as a visual element — pull real data via the GitHub API if integrated; never fabricate stats.

## TESTIMONIALS

"What Students Say" — premium carousel, each card with name, course, feedback, rating — **clearly marked as editable placeholder content** until real testimonials exist. Never present fabricated testimonials as real.

## CONTACT

Heading: **Have an Idea? Let's Build It.** — "Whether you want to learn web development, build a project, or collaborate on an idea, I'd love to hear from you." Form: Name, Email, Phone (optional), Purpose dropdown (Course Inquiry, Website Development, Student Project, Collaboration, Freelance Work, Other), Message. Button: **Send Message**. Include validation and clear success/error states.

## SOCIAL & FOOTER

Social links: GitHub, LinkedIn, Instagram, YouTube, Email — editable placeholder URLs, don't invent real ones. Footer: logo **SANJAY.DEV**, tagline "Software Developer • Web Developer • Educator", nav links repeated, social icons, **© 2026 Sanjay. All rights reserved.**

## MOTION & INTERACTION

Smooth scrolling, scroll reveal, fade-ins, hover effects, magnetic CTA buttons, animated gradients, floating tech badges, project/course card hover states, number counter animations, mobile menu animation, page transitions — subtle and performance-first, never excessive.

## RESPONSIVE

Fully responsive at 320 / 375 / 768 / 1024 / 1440 / 1920px. Mobile: single column, hamburger nav, large tap targets, stacked cards, vertical roadmap. Tablet: two-column where sensible. Desktop: spacious, large visual elements.

## SEO & ACCESSIBILITY

Semantic HTML, proper heading hierarchy, meta title/description, Open Graph tags, favicon, descriptive alt text, clean URLs, fast load. Meta title: **"Sanjay | Software Developer & Web Development Educator."** Meta description: **"Sanjay is a software developer and web development educator building modern digital experiences and affordable practical coding courses."** Full keyboard navigation, visible focus states, good contrast, screen-reader-friendly structure.

## CONTENT RULES — DO NOT INVENT

Never fabricate: job experience, company names, student numbers, revenue, enrollment numbers, client names, awards, testimonials, certifications, or GitHub stats. Use clearly marked editable placeholders wherever real data isn't provided.

## FINAL QUALITY BAR

The result should read as a **premium personal tech brand + education platform**, communicating: *"Sanjay is a developer who builds real projects and teaches others how to build them affordably."* Feel: Premium, Modern, Minimal, Developer-focused, Educational, Trustworthy, Responsive — production-quality code, not a template.
