# JagatRakshak AI

JagatRakshak AI is an Angular-based emergency response dashboard and chat assistant. It leverages real-time AI, user authentication, and Google Maps to help users report, track, and respond to incidents efficiently.

## Features

- **User Authentication**: Secure login/register with Descope.
- **Dashboard**: View user profile, incident stats, and recent AI-detected incidents.
- **Incident Table**: Fetches and displays incidents from a backend API, filtered by user.
- **Location Awareness**: Shows your current location on Google Maps with advanced marker support.
- **Chat Assistant**: AI-powered chat for reporting and querying incidents, with streaming responses.
- **Custom Avatars**: User and agent avatars use branded images from the assets folder.
- **Responsive UI**: Modern, mobile-friendly design with Angular standalone components.

## Getting Started

### Prerequisites
- Node.js (v16+ recommended)
- Angular CLI (`npm install -g @angular/cli`)
- Google Maps API key (with Maps JavaScript API enabled)
- Descope project credentials

### Installation
1. Clone the repository:
   ```sh
   git clone https://github.com/NilambarNayak-82/jagat-rakshak-ai-system.git
   cd jagatrakshak-ai
   ```
2. Install dependencies:
   ```sh
   npm install
   ```
3. Add your Google Maps API key:
   - Edit `src/index.html` and set your key in the `<meta name="google-maps-api-key" ...>` tag.
4. Configure Descope credentials as needed (see `src/app/app.config.ts`).
5. Start the backend API (see backend repo or instructions).

### Running the App
```sh
ng serve
```
Visit [http://localhost:4200](http://localhost:4200) in your browser.

## Project Structure

- `src/app/dashboard/` — Dashboard UI, incident table, Google Maps integration
- `src/app/chat/` — Chat assistant, avatars, streaming AI
- `src/app/services/` — API and local storage services
- `src/assets/` — App logos, icons, and images

## API Endpoints
- **Incidents**: `GET http://localhost:8000/api/incidents/user/{userEmail}`
  - Returns a list of incidents for the given user.

## Customization
- **Avatars**: Place your logo images in `src/assets/` and update filenames in the chat component as needed.
- **Google Maps**: Requires a valid API key and billing enabled.
- **Descope**: Update project credentials for authentication.

## Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

## License
[MIT](LICENSE)
