# Tolaram Digital Workflow Prototype - Feature Overview

## 🎯 What This Prototype Does

This is a fully functional web application that digitizes the Tolaram Digital Marketing Campaign Workflow into an interactive system. It's ready to deploy on Netlify and can be accessed from any device.

## ✨ NEW FEATURES (Version 2.0)

### 🔍 Campaign Detail View & Approval System
- **Click any campaign** in the dashboard or workflow view to see full details
- **Interactive modal** showing complete campaign information
- **Document preview** - see uploaded files with download option
- **Stage progression** - visual workflow stage indicator
- **Smart action buttons** that change based on campaign stage:
  - Stage 1: "Review & Forward" → Moves to Stage 2 (Under Review)
  - Stage 2: "Approve Campaign" → Moves to Stage 3 (Approved)
  - Stage 3: "Start Execution" → Moves to Stage 4 (Ongoing)
  - Stage 4-5: "Move to Next Stage" → Advances workflow

### 📎 Document Upload System
- **File upload widget** in campaign creation form
- **Drag & drop interface** with visual feedback
- **Multiple format support**: PDF, DOC, DOCX, PPT, PPTX, XLS, XLSX, JPG, PNG, ZIP
- **File preview** showing name, size, and type
- **Document indicator** - paperclip icon shows which campaigns have documents
- **Download functionality** in campaign detail view

### ✅ Approval & Rejection Workflow
- **Approve button** - moves campaign to next workflow stage
- **Reject button** - allows rejection with mandatory reason
- **Rejection tracking** - stores and displays rejection reasons
- **Status updates** - automatic status changes based on stage:
  - Pending Approval → Under Review → Approved → Ongoing → Completed
- **Visual feedback** - color-coded status badges throughout

### 🎨 Enhanced UI/UX
- **Clickable campaigns** everywhere (dashboard table, workflow cards)
- **Hover effects** - clear visual feedback for interactive elements
- **Status colors**:
  - 🟢 Green: Completed
  - 🟡 Yellow: Ongoing
  - 🔵 Blue: Approved
  - 🟣 Purple: Under Review
  - 🔴 Red: Rejected
  - ⚪ Gray: Pending Approval
- **Document indicators** - see which campaigns have attachments at a glance

## 📱 Key Features

### 1. Dashboard View
- **Campaign Overview Cards**: Shows total campaigns, active campaigns, total budget, and total spend
- **Interactive Campaign Tracker Table**: Complete view of all campaigns with:
  - Brand name
  - Campaign name and objective
  - Platform (Meta, TikTok, YouTube, etc.)
  - Budget tracking with spend monitoring
  - Current status with color coding
  - Assigned owner
  - Workflow stage progress
  - Document attachment indicators
- **Click any row** to view full campaign details

### 2. Workflow Visualization
- **Interactive 5-Stage Workflow**: Click on any stage to see details
  - Stage 1 (Red): Briefing
  - Stage 2 (Gray): Team Response
  - Stage 3 (Red): Approval
  - Stage 4 (Gray): Execution
  - Stage 5 (Red): Reporting
- **Stage Details Panel**: Shows:
  - Actors involved
  - Process steps
  - Campaigns currently in that stage
  - Click campaigns for details and actions
- **Visual Flow Diagram**: Matches your uploaded workflow image

### 3. Campaign Creation Form
- **Complete Brief Capture**:
  - Brand selection (Addmie, Colgate, Lush Hair, Hypo)
  - Campaign name and objective
  - Platform selection
  - Start and end dates
  - Budget input
  - Target audience description
  - Creative assets notes
  - **Document upload** (NEW!)
- **Auto-Assignment**: Automatically assigns campaigns to digital reps:
  - Addmie → Tomiwa
  - Colgate → Lafe
  - Lush Hair → Oyin
- **File validation**: Visual confirmation when document is uploaded

### 4. Campaign Detail Modal (NEW!)
- **Comprehensive Information Display**:
  - Campaign status with visual indicator
  - Current workflow stage (X of 5)
  - All campaign details in organized grid
  - Budget vs. spend breakdown
  - Remaining budget calculation
  - Target audience description
  - Creative assets notes
  - Uploaded document with download option
  - Rejection reason (if applicable)

- **Action Buttons**:
  - Close - return to previous view
  - Reject - open rejection form with reason
  - Approve/Progress - move to next stage (context-aware text)

### 5. Sample Data
Comes pre-loaded with 2 sample campaigns:
- Addmie "Back-to-School" campaign (Stage 5 - Completed)
- Colgate "Whitening Boost" campaign (Stage 4 - Ongoing)

## 🎨 Design Features

- **Responsive Design**: Works on desktop, tablet, and mobile
- **Brand Colors**: Uses Tolaram's red (#DC2626) and gray scheme
- **Modern UI**: Clean, professional interface with Tailwind CSS
- **Icons**: Font Awesome icons throughout
- **Interactive Elements**: 
  - Hover effects on clickable items
  - Smooth transitions
  - Visual feedback for all actions
  - Loading states
- **Accessibility**: 
  - Clear visual hierarchy
  - Keyboard navigation support
  - Screen reader friendly

## 💼 Business Value

### Aligns with Your Workflow Document
The prototype implements all 5 stages from your workflow with full interactivity:
1. ✅ Campaign Request (Initiation) - with document upload
2. ✅ Digital Marketing Rep Review - clickable review and forward
3. ✅ Central Team Review & Approval - approve or reject with reasons
4. ✅ Execution & Optimization - track ongoing campaigns
5. ✅ Reporting & Insights - view completed campaigns

### Real Workflow Management
- **Document Management**: Upload briefs, creative assets, and supporting docs
- **Approval Gates**: Each stage requires explicit approval before progression
- **Rejection Tracking**: Capture why campaigns don't move forward
- **Status Visibility**: Everyone can see where campaigns are in the process
- **Audit Trail**: Track campaign history through workflow stages

### Ready for Enhancement
The prototype is built to be easily extended with:
- Backend database integration (save data permanently)
- User authentication (role-based access)
- Email notifications (automatic alerts at each stage)
- File storage service (actual document storage)
- Real-time collaboration (multiple users)
- API integrations with Meta, TikTok, Google Ads
- Analytics dashboard (performance metrics)
- Comments and feedback system
- Version control for campaign iterations

## 🚀 Deployment Options

### Immediate (2 minutes)
- Netlify Drop: Just drag and drop

### Professional (5 minutes)
- GitHub + Netlify: Version control and automatic deployments

### Development (1 minute)
- Open index.html in browser for local testing

## 📊 Technical Stack

- **Frontend**: React 18 (loaded via CDN)
- **Styling**: Tailwind CSS
- **Icons**: Font Awesome 6
- **State Management**: React Hooks (useState for local state)
- **File Handling**: HTML5 File API
- **Deployment**: Netlify (static hosting)

## 🔄 Data Flow

1. User creates campaign → Form validation → File upload → Data stored in state
2. Campaign appears in dashboard with "Pending Approval" status at Stage 1
3. User clicks campaign → Modal opens with full details
4. Digital rep reviews → Clicks "Review & Forward" → Stage 2
5. Central team reviews → Clicks "Approve Campaign" → Stage 3
6. Ads ops team → Clicks "Start Execution" → Stage 4 (Ongoing)
7. Campaign completes → Moves to Stage 5 (Completed)

OR at any stage before Stage 4:
- User clicks "Reject" → Enters reason → Campaign marked as Rejected

## 💡 Usage Scenarios

### For Brand Teams
- Submit new campaign requests with documents
- Track campaign status through workflow
- View budget allocation and spend
- See rejection reasons if campaign not approved

### For Digital Representatives (Stage 1-2)
- View assigned campaigns
- Review campaign briefs and documents
- Forward to central team for approval
- Reject campaigns with feedback

### For Central Team (Stage 2-3)
- Review all incoming campaigns
- Download and review attached documents
- Approve campaigns to move to execution
- Reject campaigns with detailed reasons
- Monitor budget allocation

### For Ads Operations Team (Stage 3-4)
- See approved campaigns ready for execution
- Start campaign execution
- Track spend vs budget
- Move completed campaigns to reporting

### For Management (All Stages)
- Overview of all campaigns across all stages
- Budget tracking across brands
- Workflow stage visibility
- Identify bottlenecks (campaigns stuck in one stage)

## 🎯 Workflow Stage Actions

| Stage | Status | Actions Available | Next Status |
|-------|--------|------------------|-------------|
| 1 - Briefing | Pending Approval | Review & Forward, Reject | Under Review |
| 2 - Team Response | Under Review | Approve Campaign, Reject | Approved |
| 3 - Approval | Approved | Start Execution | Ongoing |
| 4 - Execution | Ongoing | Move to Next Stage | Completed |
| 5 - Reporting | Completed | None | Final Stage |

## 🎓 Learning Resources

If you want to enhance the prototype:
- React Documentation: https://react.dev
- Tailwind CSS: https://tailwindcss.com
- Netlify Docs: https://docs.netlify.com
- File API: https://developer.mozilla.org/en-US/docs/Web/API/File

---

**This prototype transforms your PDF workflow into a living, interactive application with full approval and document management capabilities!**
