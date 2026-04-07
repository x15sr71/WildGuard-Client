# 🐾 WildGuard Client

WildGuard is a platform designed to help people find the best NGOs & shelters for wildlife in need. The client-side of WildGuard is built using React, Tailwind CSS, ShadCN UI, & Vite, providing a seamless & intuitive experience for users.

## 📸 Screenshots

> A glimpse into the WildGuard experience — enabling fast wildlife rescue coordination through AI and community support.

<p align="center">
  <img src="assets/screenshots/hero.png" width="800"/>
</p>

<table align="center">
  <tr>
    <td align="center">
      <img src="assets/screenshots/how-it-works.png" width="400"/><br/>
      <b>How It Works</b>
    </td>
    <td align="center">
      <img src="assets/screenshots/results.png" width="400"/><br/><br/>
      <b>Animal Detection & Nearby NGO Recommendations</b>
    </td>
  </tr>
</table>

<details>
<summary>▶️ View more screens</summary>

<br>
<img src="assets/screenshots/footer.png" width="800"/>
<img src="assets/screenshots/create-post.png" width="800"/><br/><br/>
<img src="assets/screenshots/posts.png" width="800"/><br/>

</details>

## 🌿 Features

- **🔍 Search for NGOs & Organizations**: Users can easily find nearby NGOs and shelters for wildlife assistance.
- **📸 AI-Powered Image Recognition**: Utilize Google AI Vision to identify animals & suggest relevant NGOs.
- **🦸 Volunteer & NGO Registration**: Allows individuals to sign up as volunteers and organizations to register their shelters.
- **🗺️ Interactive Google Maps Integration**: Displays NGO locations with navigation assistance.
- **🎨 Modern UI/UX**: Built with Tailwind CSS & ShadCN UI for a Sleek & Responsive design.
- **🔐 Firebase Authentication**: Secure user authentication using Firebase.

## 🏗️ Tech Stack

- **Frontend**: React, Vite, TypeScript
- **Styling**: Tailwind CSS, ShadCN UI
- **Backend (Connected API)**: Node.js (Express) with PostgreSQL (Google Cloud SQL)
- **Database ORM**: Prisma (Supabase PostgreSQL for development)
- **Authentication**: Firebase
- **Hosting**: Firebase

## 📂 Project Structure

The frontend is built with React and Vite, following a component-driven architecture with Firebase-based authentication and modular UI design for scalability and maintainability.

```text
WildGuard-Client/
├── assets/
│   └── screenshots/            # UI preview images used in README/demo
├── public/
│   └── favicon.png             # Static public assets
├── src/
│   ├── components/
│   │   ├── ui/                 # Reusable UI components (cards, forms, dashboard, etc.)
│   │   └── protectedRoutes.tsx # Route protection logic
│   ├── context/
│   │   └── AuthContext.tsx     # Global authentication state
│   ├── firebase/               # Firebase integration (auth, interceptors, config)
│   ├── lib/
│   │   └── utils.ts            # Utility helpers
│   ├── App.tsx                 # Root component
│   ├── main.tsx                # Entry point
│   ├── App.css
│   └── index.css
├── components.json             # UI config (ShadCN or similar)
├── index.html                  # HTML entry (Vite)
├── nginx.conf                  # Nginx config for deployment
├── Dockerfile                  # Container configuration
├── vite.config.ts              # Vite configuration
├── tailwind.config.js          # Tailwind CSS config
├── postcss.config.js
├── package.json
├── package-lock.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
└── README.md
```


## ⚙️ Installation

### Prerequisites
- 🦊 Node.js (latest LTS recommended)
- 📦 npm 
- 🔥 Firebase CLI (for Deployment and Local testing)

### Steps
1. Clone the repository:
   ```sh
   git clone https://github.com/yourusername/wildguard-client.git
   cd wildguard-client
   ```
2. Install dependencies:
   ```sh
   npm install  
   ```
3. Set up environment variables:
   Create a `.env` file & add required API keys:
   ```env
   VITE_FIREBASE_API_KEY=your_firebase_api_key
   VITE_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
   VITE_BACKEND_URL=https://your-backend-url.com
   ```
4. Start the development server:
   ```sh
   npm run dev
   ```

## Deployment

To deploy to Firebase Hosting:
```sh
firebase deploy
```

## 🤝 Contribution

We welcome contributions! Feel free to open issues & submit pull requests.

## 📜 License

WildGuard is licensed under the MIT License.

## 📩 Contact
For any inquiries, reach out to chandraguptsingh1729@gmail.com

