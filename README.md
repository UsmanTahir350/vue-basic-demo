# Vue Basic Demo

This project is a demonstration of the main features of Vue.js, showcasing the Vue instance, directives, lifecycle hooks, and computed properties.

## Project Structure

```
vue-basic-demo
├── index.html          # Main HTML entry point
├── package.json        # NPM configuration file
├── vite.config.js      # Vite configuration file
├── src
│   ├── main.js         # Entry point for the Vue application
│   ├── App.vue         # Root component of the application
│   ├── components      # Directory containing Vue components
│   │   ├── Header.vue          # Header component
│   │   ├── FeaturesDemo.vue    # Component showcasing Vue features
│   │   ├── DirectivesDemo.vue  # Component demonstrating Vue directives
│   │   ├── LifecycleDemo.vue   # Component illustrating lifecycle hooks
│   │   └── ComputedWatchDemo.vue # Component demonstrating computed properties and watchers
│   ├── styles          # Directory for CSS styles
│   │   └── style.css   # CSS styles for the application
│   └── assets          # Directory for static assets
└── README.md           # Documentation for the project
```

## Features

- **Vue Instance**: The project demonstrates how to create and mount a Vue instance.
- **Directives**: Examples of `v-if`, `v-show`, and `v-for` directives are included.
- **Lifecycle Hooks**: The project showcases various lifecycle hooks such as `mounted` and `created`.
- **Computed Properties and Watchers**: Demonstrates how to use computed properties and watchers to react to data changes.

## Setup Instructions

1. Clone the repository:
   ```
   git clone <repository-url>
   ```

2. Navigate to the project directory:
   ```
   cd vue-basic-demo
   ```

3. Install the dependencies:
   ```
   npm install
   ```

4. Start the development server:
   ```
   npm run dev
   ```

5. Open your browser and go to `http://localhost:3000` to see the application in action.

## License

This project is licensed under the MIT License.