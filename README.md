# Hanz Valdez - Portfolio Website

A modern, responsive portfolio website showcasing my software development journey and projects completed during my Full Stack Web Development program at Red River College Polytech.

## 🚀 Quick Start with Docker

To run the portfolio website in a Docker container on localhost:5575:

### Prerequisites
- Docker installed on your system
- Docker daemon running

### Build and Run Container

1. **Build the Docker image:**
   ```bash
   docker build -t valdez_hanz_coding_assignment14 .
   ```

2. **Run the container:**
   ```bash
   docker run -d --name valdez_hanz_coding_assignment14 -p 5575:5575 valdez_hanz_coding_assignment14
   ```

3. **Access the website:**
   Open your browser and navigate to: [http://localhost:5575](http://localhost:5575) or [http://127.0.0.1:5575](http://127.0.0.1:5575)

### Container Management

- **Stop the container:**
  ```bash
  docker stop valdez_hanz_coding_assignment14
  ```

- **Start the container:**
  ```bash
  docker start valdez_hanz_coding_assignment14
  ```

- **Remove the container:**
  ```bash
  docker rm valdez_hanz_coding_assignment14
  ```

- **Remove the image:**
  ```bash
  docker rmi valdez_hanz_coding_assignment14
  ```

## 🛠️ Development Setup

If you want to run the project locally for development:

### Prerequisites
- Node.js (version 18 or higher)
- npm or yarn package manager

### Installation

1. **Clone and navigate to the project:**
   ```bash
   cd valdez_hanz_final_site
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start development server:**
   ```bash
   npm start
   ```

4. **Open development site:**
   Navigate to [http://localhost:3000](http://localhost:3000)

### Available Scripts

- `npm start` - Runs the app in development mode
- `npm test` - Launches the test runner
- `npm run build` - Builds the app for production
- `npm run eject` - Ejects from Create React App (irreversible)

## 📁 Project Structure

```
valdez_hanz_final_site/
├── public/                 # Static assets
├── src/
│   ├── components/        # React components
│   │   ├── Header/       # Navigation header
│   │   ├── Hero/         # Landing section
│   │   ├── About/        # About me section
│   │   ├── Projects/     # Project showcase
│   │   ├── Skills/       # Skills and technologies
│   │   ├── Resources/    # Learning resources
│   │   ├── DevSetup/     # Development environment
│   │   └── Footer/       # Site footer
│   ├── App.tsx           # Main app component
│   ├── App.css           # Global styles
│   └── index.tsx         # React entry point
├── Dockerfile            # Docker configuration
├── package.json          # Dependencies and scripts
└── README.md            # This file
```

## 🎨 Features

- **Responsive Design** - Works on desktop, tablet, and mobile devices
- **Modern UI** - Clean, professional design with smooth animations
- **Project Showcase** - Highlights coursework and personal projects
- **Skills Overview** - Interactive skills section with progress indicators
- **Resource Library** - Curated learning resources and tools
- **Developer Setup** - Complete development environment details
- **Docker Support** - Easy deployment with Docker containerization

## 💻 Technologies Used

- **Frontend:** React 18, TypeScript, CSS3
- **Build Tool:** Create React App
- **Containerization:** Docker with Nginx
- **Deployment:** Production-optimized build

## 🎯 Assignment Requirements

This portfolio satisfies the following assignment criteria:

- ✅ **Dockerized React App** - Production build hosted in Docker container
- ✅ **Container Name** - `valdez_hanz_coding_assignment14`
- ✅ **Working Directory** - `/valdez_hanz_final_site`
- ✅ **Port Configuration** - Accessible on localhost:5575
- ✅ **Portfolio Sections:**
  - Basic information and introduction
  - Work/Project showcase with descriptions, images, and tech stacks
  - Skills section with languages/frameworks and tools
  - Resources with curated learning materials
  - Developer setup with VS Code, terminal, and font preferences

## 🔧 Docker Configuration

The Dockerfile uses a multi-stage build process:

1. **Build Stage** - Uses Node.js Alpine to build the React application
2. **Production Stage** - Uses Nginx Alpine to serve the static files
3. **Optimization** - Includes gzip compression and security headers
4. **Health Check** - Monitors container health status

## 📝 Notes

- The container runs on port 5575 as specified in the assignment requirements
- All coursework and projects from the RRC program are showcased
- The design is inspired by modern portfolio websites with a focus on clean aesthetics
- Built with accessibility and performance best practices in mind

---

**Author:** Hanz Valdez
**Program:** Full Stack Web Development
**Institution:** Red River College Polytech
**Course:** WEBD-3012 Business Systems Build and Testing
**Assignment:** Coding Assignment 14 - Portfolio
# developerportfolio
