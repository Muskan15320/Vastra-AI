# Vastra AI - Indian Ethnic Virtual Try-On

## Project Overview

Vastra AI is a sophisticated web application designed to revolutionize the online shopping experience for Indian ethnic wear. By leveraging advanced generative AI technologies, specifically the Google Gemini API, the platform offers a high-fidelity virtual try-on experience. Users can upload their photographs to receive personalized styling recommendations based on biometric analysis and visualize themselves in a curated collection of premium ethnic garments, including Sarees, Lehengas, Sherwanis, and more.

## Key Features

- **Biometric Analysis**: Automatically analyzes user photos to determine body shape, skin tone, and gender to provide tailored clothing recommendations.
- **Virtual Try-On**: Utilizes generative AI to create realistic visualizations of users wearing selected garments, supporting multiple angles (Front, Side, Back, etc.).
- **Curated Collections**: Browse a diverse catalog of ethnic wear classified into categories such as Silk Sarees, Bridal Lehengas, Daily Wear Salwar Suits, Sherwanis, and Nehru Jackets.
- **Smart Filtering**: Advanced search and filtering capabilities based on gender, category, and occasion.
- **Closet & Wishlist**: Save favorite looks and generated try-on images for future reference.
- **Responsive Design**: A seamless user experience across various devices and screen sizes.

## Technical Architecture

The application is built using a modern technology stack to ensure performance, scalability, and maintainability:

- **Frontend Framework**: React 19 with TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS (presumed based on class names in code) / Custom CSS
- **AI Integration**: Google Gemini API (@google/genai)
- **State Management**: React Hooks and Context API (as seen in App.tsx)

## Prerequisites

Before running the application, ensure you have the following installed:

- Node.js (v18 or higher recommended)
- npm (Node Package Manager)

## Installation and Setup

1.  **Clone the Repository**

    ```bash
    git clone <repository-url>
    cd vastra-ai---indian-ethnic-try-on
    ```

2.  **Install Dependencies**

    ```bash
    npm install
    ```

3.  **Environment Configuration**

    Create a `.env.local` file in the root directory and add your Google Gemini API key:

    ```env
    VITE_GEMINI_API_KEY=your_api_key_here
    ```
    *Note: Verify the exact environment variable name expected by your service integration.*

4.  **Run the Application**

    Start the development server:

    ```bash
    npm run dev
    ```

    The application will be available at `http://localhost:5173`.

## Usage Guide

1.  **User Registration/Login**: Create an account or log in to access personalized features.
2.  **Photo Upload**: Upload a clear, full-body photograph. The system will analyze this image to create your biometric profile.
3.  **Explore Collections**: Navigate through the "Vault" to find ethnic wear that suits your style.
4.  **Virtual Try-On**: Select an item and click "Try On". Choose your preferred angle to generate the visualization.
5.  **Save & Share**: Save your favorite try-on results to your profile or add items to your cart.

## Project Structure

- `src/components`: Reusable UI components (Layout, AuthForms, Profile, etc.).
- `src/services`: API integration services (Gemini AI service).
- `src/types.ts`: TypeScript definitions for data models (User, ClothingItem, etc.).
- `src/constants.ts`: Static data for the clothing database and configuration constants.
- `App.tsx`: Main application component managing routes and global state.

## Contributing

Contributions are welcome. Please fork the repository and submit a pull request for any enhancements or bug fixes. Ensure that your code adheres to the project's coding standards and includes appropriate tests.

## License

This project is licensed under the MIT License. See the LICENSE file for details.

