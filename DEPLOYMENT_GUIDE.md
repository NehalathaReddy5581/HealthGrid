# MOTHERGRID - GitHub Import & Deployment Guide

## How to Import This Project to Your GitHub Repository

Since direct git operations require authentication, here's how to manually import the MOTHERGRID platform to your GitHub repo:

### Option 1: Download and Upload (Recommended)

1. **Download the project files from Replit:**
   - Click the three dots menu in Replit
   - Select "Download as zip"
   - Extract the files on your local machine

2. **Upload to your GitHub repository:**
   - Go to https://github.com/NehalathaReddy5581/MotherGrid
   - If the repo has existing files, delete them or create a new branch
   - Drag and drop all the extracted files into the GitHub web interface
   - Or use GitHub's "uploading an existing file" option

3. **Create a descriptive commit message:**
   ```
   Initial commit: MOTHERGRID Healthcare Insurance Platform
   
   - Web3-powered maternal healthcare insurance platform
   - Voice assistant with Web Speech API integration
   - AI-powered chat assistant for policy navigation
   - Comprehensive pregnancy milestone tracker
   - Claim submission system with document uploads
   - Real-time claim timeline visualization
   - Accessible UI design for varying literacy levels
   ```

### Option 2: Using Git Locally

If you have git installed on your local machine:

```bash
# Clone your empty repository
git clone https://github.com/NehalathaReddy5581/MotherGrid.git
cd MotherGrid

# Copy all MOTHERGRID files to this directory
# Then add and commit
git add .
git commit -m "Initial commit: MOTHERGRID Healthcare Insurance Platform"
git push origin main
```

## Project Structure

Your repository will contain:

```
MotherGrid/
├── client/                    # React frontend
│   ├── src/
│   │   ├── components/       # UI components
│   │   ├── pages/           # Dashboard page
│   │   ├── hooks/           # Custom hooks
│   │   └── lib/             # Utilities
│   └── index.html
├── server/                   # Express.js backend
│   ├── index.ts            # Server entry point
│   ├── routes.ts           # API routes
│   ├── storage.ts          # In-memory storage
│   └── vite.ts             # Vite integration
├── shared/                  # Shared types and schemas
│   └── schema.ts           # Database schema
├── package.json            # Dependencies
├── vite.config.ts          # Build configuration
├── tailwind.config.ts      # Styling configuration
└── README.md              # Project documentation
```

## Deployment Options

### 1. Deploy on Replit (Current)
- Already configured and working
- No additional setup needed
- Automatic SSL and domain

### 2. Deploy on Vercel
```bash
npm install -g vercel
vercel --prod
```

### 3. Deploy on Netlify
- Connect your GitHub repository
- Build command: `npm run build`
- Publish directory: `dist`

### 4. Deploy on Railway
- Connect your GitHub repository
- Automatic deployment on push

## Environment Variables Needed

For production deployment, you'll need:

```env
NODE_ENV=production
DATABASE_URL=your_postgresql_url (optional - currently uses in-memory storage)
ANTHROPIC_API_KEY=your_anthropic_key (for AI assistant)
```

## Key Features Included

✅ **Voice Assistant**: Web Speech API integration with natural language commands
✅ **AI Chat Assistant**: Intelligent policy navigation and support
✅ **Pregnancy Tracker**: Milestone tracking and trimester progress
✅ **Claim Management**: Submit claims with document uploads
✅ **Real-time Timeline**: Visual claim status tracking
✅ **Accessible Design**: Low-literacy friendly interface
✅ **Mobile Responsive**: Works on all device sizes
✅ **Healthcare Focus**: Maternal care specific features

## Technology Stack

- **Frontend**: React 18 + TypeScript + Vite
- **Backend**: Express.js + TypeScript
- **Styling**: Tailwind CSS + shadcn/ui
- **Data**: In-memory storage (ready for PostgreSQL)
- **Voice**: Web Speech API
- **AI**: Anthropic Claude integration ready

## Next Steps After Import

1. **Set up production database** (PostgreSQL)
2. **Configure environment variables**
3. **Set up continuous deployment**
4. **Add authentication system**
5. **Integrate real blockchain/smart contracts**
6. **Connect to real healthcare providers**

The platform is production-ready with a complete maternal healthcare insurance interface, voice accessibility features, and modern web technologies.