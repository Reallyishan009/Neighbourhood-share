# Neighborhood Resource Sharing App

A full-stack web application that allows neighbors to share and borrow items within their community. Built with React (frontend) and Node.js/Express (backend).

- Full project line: [https://neighbourhood-frontend-theta.vercel.app]

- Front-end (React + Vite)
[https://neighbourhood-frontend-theta.vercel.app]

- Back-end (Node/Express API)
[https://neighbourhood-backend-theta.vercel.app/api]


## Features

- **Browse Items**: View all available items in the neighborhood
- **Search & Filter**: Search by name/description and filter by category/availability
- **Add Items**: Share your items with the community
- **Request Borrowing**: Request to borrow items from neighbors and track or cancel your requests
- **Map View**: Browse items by location
- **Profile**: Trust score and activity (sample data for now)
- **Offline demo mode**: If the API cannot be reached, the client shows a banner and falls back to dummy data
- **Item Details**: View detailed information about each item
- **Responsive Design**: Works on desktop and mobile devices

## Tech Stack

### Frontend
- React 18
- Vite
- Tailwind CSS 4
- Radix UI Components
- Axios for API calls
- React Router for navigation

### Backend
- Node.js
- Express 5
- CORS enabled
- In-memory data storage (can be extended to use a database)

## Getting Started

### Prerequisites
- Node.js 18 or higher
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Reallyishan009/Neighbourhood-share.git
   cd Neighbourhood-share
   ```

2. **Install server dependencies**
   ```bash
   cd server
   npm install
   ```

3. **Install client dependencies**
   ```bash
   cd ../client
   npm install
   ```

### Running the Application

1. **Start the server**
   ```bash
   cd server
   npm run dev
   ```
   The server will start on `http://localhost:5000` (the client uses this address in development, and the deployed API in production builds)

2. **Start the client** (in a new terminal)
   ```bash
   cd client
   npm run dev
   ```
   The client will start on `http://localhost:5173`

3. **Open your browser**
   Navigate to `http://localhost:5173` to view the application

## API Endpoints

Items are held in server memory, so data resets when the server restarts.

- `GET /api/items`: list items. Query: `category`, `available` (`true`/`false`), `search` (name, description, tags)
- `GET /api/items/:id`: one item
- `POST /api/items`: add an item
- `POST /api/items/:id/request`: request to borrow an item (fails if not available)
- `GET /api/my-requests`: your borrow requests
- `DELETE /api/my-requests/:id`: cancel a request
- `GET /api/map-items`: items for the map page
- `GET /api/trust-score/:userId`: profile and trust score (static sample data)
- `GET /api/categories`, `GET /api/stats`, `GET /api/health`

## Project Structure

```
Neighbourhood-share/
├── client/                 # React frontend
│   ├── src/
│   │   ├── api/           # API functions
│   │   ├── components/    # Reusable UI components (ui/ holds the Radix-based ones)
│   │   ├── data/          # Dummy data used when the API is down
│   │   ├── pages/         # Home, ItemDetails, AddItem, MyRequests, MapView, UserProfile
│   │   └── lib/           # Axios client, utilities
│   └── package.json
├── server/                 # Node.js backend
│   ├── server.js          # Express app, in-memory data, all routes
│   ├── vercel.json        # Vercel deployment config
│   └── package.json
└── README.md
```

## Development

### Adding New Features
1. Create new API endpoints in `server/server.js`
2. Add corresponding API functions in `client/src/api/items.js`
3. Update UI components as needed

### Styling
The app uses Tailwind CSS with custom components from Radix UI. All styling is done through Tailwind classes.

## Future Enhancements

- [ ] User authentication and authorization
- [ ] Database integration (MongoDB/PostgreSQL)
- [ ] Real-time notifications
- [ ] Image upload functionality
- [ ] User profiles and ratings
- [ ] Chat/messaging system
- [ ] Location-based item discovery
- [ ] Mobile app (React Native)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License. 