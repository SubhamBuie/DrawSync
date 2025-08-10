# DrawSync

A real-time collaborative whiteboard application with integrated chat functionality. DrawSync enables multiple users to draw together on shared canvases while communicating through a built-in chat system.

## Features

- **Real-time Collaborative Drawing**: Multiple users can draw simultaneously on the same canvas
- **Live Chat**: Integrated chat system for communication during drawing sessions
- **User Authentication**: Secure login and registration system
- **Canvas Management**: Create, join, and manage multiple drawing canvases
- **Presence Indicators**: See who's currently online and active on the canvas
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Material-UI Interface**: Modern, clean user interface built with Material-UI

## Tech Stack

### Frontend
- **React 19** - Modern React with latest features
- **Vite** - Fast build tool and development server
- **Material-UI (MUI)** - Component library for consistent design
- **Socket.io Client** - Real-time communication
- **React Router** - Client-side routing
- **Jotai** - State management
- **Axios** - HTTP client for API calls

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **Socket.io** - Real-time bidirectional communication
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd DrawSync
   ```

2. **Install dependencies**
   ```bash
   # Install server dependencies
   cd server
   npm install
   
   # Install client dependencies
   cd ../client
   npm install
   ```

3. **Environment Setup**
   
   Create a `.env` file in the server directory:
   ```env
   MONGO_URI=your_mongodb_url
   JWT_SECRET=your_jwt_secret_here
   CLIENT_ORIGIN=your_client_url
   PORT=your_port_number
   ```

4. **Start the application**
   ```bash
   # Start the server (from server directory)
   npm run dev
   
   # Start the client (from client directory, in a new terminal)
   npm run dev
   ```

5. **Access the application**
   - Frontend: Your configured client URL
   - Backend API: Your configured server URL

## Usage

1. **Registration/Login**: Create an account or sign in to access the application
2. **Dashboard**: View available canvases and create new ones
3. **Canvas Creation**: Create a new canvas with a custom name
4. **Collaborative Drawing**: Join a canvas to start drawing with others
5. **Chat**: Use the chat panel to communicate with other users
6. **Real-time Updates**: See drawings and messages appear instantly

## Project Structure

```
DrawSync/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/         # Page components
│   │   ├── lib/           # Utilities and configurations
│   │   └── assets/        # Static assets
│   └── public/            # Public assets
├── server/                # Node.js backend
│   ├── src/
│   │   ├── controllers/   # Request handlers
│   │   ├── models/        # Database models
│   │   ├── routes/        # API routes
│   │   ├── middleware/    # Custom middleware
│   │   └── utils/         # Utility functions
│   └── package.json
└── README.md
```



## Socket Events

### Client to Server
- `join-canvas` - Join a canvas room
- `draw-stroke` - Send drawing stroke data
- `clear-canvas` - Clear the entire canvas
- `chat-message` - Send chat message

### Server to Client
- `stroke-drawn` - Receive stroke data from other users
- `canvas-cleared` - Canvas cleared notification
- `chat-message` - Receive chat message
- `presence-update` - Online users update

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions, please open an issue in the repository or contact the development team.
