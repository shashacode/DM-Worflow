# Tolaram Digital Workflow - Campaign Management System

An interactive prototype for managing digital marketing campaigns through a structured workflow process.

## Features

✅ **Dashboard View**
- Overview of all campaigns with key metrics
- Real-time tracking of budget and spend
- Campaign status monitoring

✅ **Workflow Visualization**
- Interactive 5-stage workflow process
- Stage-by-stage breakdown with detailed descriptions
- Campaign tracking at each workflow stage

✅ **Campaign Creation**
- Easy-to-use form for new campaign requests
- Brand-specific assignment to digital representatives
- Complete campaign brief capture

✅ **Campaign Tracker**
- Comprehensive table view of all campaigns
- Budget vs. spend tracking
- Platform and objective categorization

## Workflow Stages

1. **Briefing** - Brand team provides detailed campaign brief
2. **Team Response** - Digital team reviews and validates request
3. **Approval** - Central team approves campaign strategy
4. **Execution** - Campaign execution with continuous monitoring
5. **Reporting** - Performance analysis and insights sharing

## Deploying to Netlify

### Method 1: Drag and Drop (Easiest)

1. Visit [Netlify Drop](https://app.netlify.com/drop)
2. Drag the entire project folder (containing `index.html` and `netlify.toml`)
3. Your site will be live immediately!

### Method 2: GitHub + Netlify (Recommended)

1. **Create a GitHub repository:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/tolaram-digital-workflow.git
   git push -u origin main
   ```

2. **Connect to Netlify:**
   - Go to [Netlify](https://app.netlify.com)
   - Click "Add new site" → "Import an existing project"
   - Choose GitHub and select your repository
   - Deploy settings:
     - Build command: (leave empty)
     - Publish directory: `.`
   - Click "Deploy site"

### Method 3: Netlify CLI

1. **Install Netlify CLI:**
   ```bash
   npm install -g netlify-cli
   ```

2. **Login to Netlify:**
   ```bash
   netlify login
   ```

3. **Deploy:**
   ```bash
   netlify deploy --prod
   ```
   When prompted for the publish directory, enter: `.`

## Local Development

Simply open `index.html` in your web browser. No build process required!

For a local development server:
```bash
# Install a simple HTTP server
npm install -g http-server

# Run the server
http-server -p 8888

# Visit http://localhost:8888
```

## Technology Stack

- **React 18** - UI framework
- **Tailwind CSS** - Styling
- **Font Awesome** - Icons
- **Vanilla JavaScript** - State management

## Customization

### Adding New Brands
Edit the `brands` array in `index.html`:
```javascript
const brands = ['Addmie', 'Colgate', 'Lush Hair', 'Hypo', 'Your Brand'];
```

### Adding Digital Representatives
Update the `reps` object:
```javascript
const reps = {
    'Addmie': 'Tomiwa',
    'Colgate': 'Lafe',
    'Lush Hair': 'Oyin',
    'Your Brand': 'Rep Name'
};
```

### Modifying Workflow Stages
Edit the `workflowStages` array to add or modify stages.

## Features Roadmap

Future enhancements could include:
- User authentication
- Backend integration for data persistence
- Real-time notifications
- File upload for creative assets
- Advanced analytics and reporting
- Email notifications at each workflow stage
- Integration with ad platforms (Meta, TikTok, Google)

## Support

For issues or questions, please contact the digital marketing team.

## License

Proprietary - Tolaram Group

---

**Built for Tolaram Digital Marketing Team**
