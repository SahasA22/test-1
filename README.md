# Tender Strategy Browser

A Next.js application for browsing and analyzing tender opportunities with SME (Subject Matter Expert) matching capabilities.

## Features

- **Tender Management**: Browse, filter, and search through tender opportunities
- **SME Directory**: View and filter subject matter experts with their expertise areas
- **Advanced Filtering**: Filter by source, country, category, status, value range, and publication date
- **Winnability Analysis**: View calculated winnability percentages for each tender
- **SME Matching**: See which SMEs are applicable for specific tenders
- **Responsive Design**: Works on desktop and mobile devices

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository or download the project files
2. Install dependencies:

\`\`\`bash
npm install
# or
yarn install
\`\`\`

3. Run the development server:

\`\`\`bash
npm run dev
# or
yarn dev
\`\`\`

4. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Project Structure

\`\`\`
tender-strategy-browser/
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   ├── loading.tsx
│   └── page.tsx
├── public/
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── README.md
\`\`\`

## Technology Stack

- **Next.js 15**: React framework with App Router
- **TypeScript**: Type-safe JavaScript
- **Tailwind CSS**: Utility-first CSS framework
- **React 18**: UI library with hooks

## Data Structure

The application uses mock data for:
- **Tenders**: 28 sample tender opportunities across various sectors
- **SMEs**: 6 subject matter experts with different expertise areas

### Tender Fields
- ID, title, description
- Buyer, country, region
- Category, subcategory
- Value estimate, currency
- Status, source
- Publish/close dates
- CPV codes, strategy tags
- Winnability percentage
- Applicable SMEs

### SME Fields
- ID, name, title
- Expertise areas, location
- Availability, rate
- Experience, languages
- Certifications, recent projects
- Contact information, win rate

## Features in Detail

### Filtering & Search
- **Text Search**: Search across titles, descriptions, buyers, and tags
- **Source Filter**: Filter by tender sources (UNGM, WorldBank, ADB, etc.)
- **Geographic Filter**: Filter by country
- **Category Filter**: Filter by tender categories
- **Status Filter**: Filter by tender status (Open, Planned)
- **Value Range**: Filter by estimated tender value
- **Date Filter**: Filter by publication date (last 7/14/30/90 days)

### Sorting Options
- Publication date (ascending/descending)
- Closing date (soonest first)
- Value (high to low, low to high)
- Winnability percentage (high to low)

### SME Management
- Browse SME profiles with expertise areas
- Filter by availability, location, and expertise
- View detailed SME information including certifications and recent projects
- Contact information and win rates

## Customization

### Adding Real Data
Replace the mock data in `app/page.tsx`:
- Update `mockTenders` array with real tender data
- Update `mockSMEs` array with real SME data
- Integrate with actual APIs for live data

### Styling
- Modify `tailwind.config.js` for custom colors and themes
- Update `app/globals.css` for global styles
- Component styles are inline with Tailwind classes

### Adding Features
- Implement user authentication
- Add data persistence (database integration)
- Create tender alerts and notifications
- Add export functionality
- Implement real winnability calculations

## Deployment

### Build for Production

\`\`\`bash
npm run build
npm start
\`\`\`

### Deploy to Vercel

The easiest way to deploy is using [Vercel](https://vercel.com):

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Deploy automatically

## License

This project is for demonstration purposes. Replace mock data with real tender feeds from official sources.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Support

For questions or issues, please refer to the Next.js documentation or create an issue in the repository.
