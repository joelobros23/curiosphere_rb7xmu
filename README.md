# CurioSphere - RI5QYLR

![Ruby on Rails](https://img.shields.io/badge/Rails-7.1-red.svg?logo=rubyonrails)
![Ruby](https://img.shields.io/badge/Ruby-3.2-brightgreen.svg?logo=ruby)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue.svg?logo=postgresql)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Build Status](https://github.com/your-username/curiosphere/actions/workflows/ci.yml/badge.svg)
![Coverage Status](https://coveralls.io/repos/github/your-username/curiosphere/badge.svg?branch=main)
![Last Commit](https://img.shields.io/github/last-commit/your-username/curiosphere)
![Contributors](https://img.shields.io/github/contributors/your-username/curiosphere)

---

## 🌟 About the Project: CurioSphere - RI5QYLR

Welcome to **CurioSphere - RI5QYLR**, a digital sanctuary for the exceptionally curious! In an age of information overload, CurioSphere cuts through the noise to bring you a meticulously curated, community-driven platform dedicated to the discovery, sharing, and preservation of the world's most intriguing, bizarre, beautiful, and utterly fascinating curiosities. From forgotten historical artifacts and obscure scientific phenomena to quirky artistic creations and mind-bending philosophical concepts, CurioSphere is where the unusual becomes shareable, and every discovery sparks a new conversation.

The project was born out of a desire to create a dedicated space for those who thrive on uncovering the unique. While countless platforms exist for general content, none quite capture the essence of *curiosity* itself, focusing specifically on items, facts, stories, or images that simply make you stop, ponder, and say, "Wow, I didn't know that!" We believe in the power of shared wonder and the intellectual joy of collective exploration.

**RI5QYLR** (pronounced "Risky-ler") serves as our internal codename, a playful nod to the inherent risk and reward of diving deep into the unknown, venturing beyond the surface to unearth hidden gems. It represents our commitment to exploring the edges of knowledge and celebrating the unconventional.

Built with the robustness and elegance of **Ruby on Rails**, CurioSphere is designed to be a performant, scalable, and user-friendly experience. We've leveraged the full power of the Rails ecosystem to deliver a dynamic platform that is as delightful to build as it is to use.

Whether you're a seasoned explorer of the obscure, an academic with a niche passion, or simply someone who loves to stumble upon something truly unique, CurioSphere invites you to join our growing community of wonder-seekers. Dive in, share your latest find, and let your curiosity lead the way!

---

## ✨ Key Features

CurioSphere is packed with features designed to facilitate discovery, engagement, and community building around unique content:

*   **Robust User Authentication & Authorization (Devise & Pundit):**
    *   Secure user registration, login, and password management.
    *   Role-based access control (e.g., regular users, moderators, administrators) ensuring proper permissions and data integrity.
    *   Profile management: Users can customize their public profile, bio, and avatar.

*   **"Curio" Creation & Management:**
    *   **Rich Content Editor (Action Text):** Users can create detailed "Curios" with rich text formatting, embedded images, and links, allowing for comprehensive storytelling.
    *   **Image & Media Uploads (Active Storage):** Seamlessly upload multiple images, videos, or other media files to accompany each Curio, supporting various formats and transformations.
    *   **Flexible Tagging System:** Add multiple tags to each Curio, making it discoverable through keyword searches and thematic browsing. Tags can be popular, trending, or user-created.
    *   **Categorization:** Organize Curios into broader categories (e.g., History, Science, Art, Nature, Technology, Mystical) for easier navigation.
    *   **Draft & Publish Functionality:** Users can save Curios as drafts and publish them when ready, or schedule them for future publication.

*   **Dynamic Discovery & Exploration:**
    *   **"Explore" Feed:** An algorithmically-driven feed showcasing popular, trending, and recently added Curios tailored to user interests.
    *   **Advanced Search & Filtering:** Powerful search capabilities allow users to find Curios by keywords, tags, categories, authors, and creation date.
    *   **Featured Curios:** Hand-picked highlights by moderators or community consensus, displayed prominently on the homepage.
    *   **Related Curios:** AI-powered suggestions for similar Curios based on tags, content, and user behavior, encouraging deeper exploration.

*   **Community Interaction & Engagement:**
    *   **Liking/Upvoting System:** Users can show appreciation for Curios, influencing their visibility and popularity.
    *   **Commenting & Discussion Threads:** Engage in lively discussions directly on Curio pages, fostering a vibrant community. Supports nested replies.
    *   **Bookmark/Save Functionality:** Users can save favorite Curios to their private collections for later viewing.
    *   **Follow Users & Tags:** Stay updated on content from favorite creators or specific topics by following them.
    *   **User Activity Feeds:** A personalized feed showcasing activities of followed users and new Curios from subscribed tags.

*   **Notifications System (Action Cable & Database-backed):**
    *   Real-time notifications for new comments, likes, followers, and other relevant activities.
    *   Digest emails for users who prefer less frequent updates.

*   **Responsive & Intuitive UI/UX:**
    *   Built with a mobile-first approach, ensuring a seamless experience across all devices (desktop, tablet, mobile).
    *   Clean, modern design with an emphasis on content readability and visual appeal.
    *   Interactive elements powered by Stimulus for a snappy user experience without heavy client-side frameworks.

*   **Administrative Dashboard:**
    *   Comprehensive panel for site administrators to manage users, Curios, tags, categories, and review reported content.
    *   Analytics and insights into site activity and content performance.

---

## 🛠 Technologies Used

CurioSphere is a modern Ruby on Rails application built with a robust and scalable technology stack:

*   **Backend:**
    *   **Ruby 3.2.x:** The elegant and powerful programming language.
    *   **Ruby on Rails 7.1.x:** The full-stack web application framework, providing convention over configuration.
    *   **PostgreSQL 16.x:** Our primary relational database, chosen for its reliability, performance, and advanced features.
    *   **Redis:** Used for caching, background job queueing (Sidekiq), and Action Cable subscriptions.

*   **Frontend:**
    *   **HTML5 & CSS3:** Semantic markup and modern styling.
    *   **Tailwind CSS 3.x:** A utility-first CSS framework for rapidly building custom designs.
    *   **JavaScript (ES6+):** For interactive client-side functionality.
    *   **Hotwire (Turbo & Stimulus):** A modern approach to building fast, interactive web applications with minimal JavaScript, leveraging server-side rendering.
    *   **StimulusReflex:** (Optional, for advanced real-time interactions) Enables server-side code execution in response to user actions without page reloads.

*   **Core Rails Gems & Libraries:**
    *   **Devise:** Flexible authentication solution for Rails.
    *   **Pundit:** Minimal authorization solution, emphasizing plain Ruby objects.
    *   **Active Storage:** For handling file uploads (images, videos) to cloud services (e.g., S3) or locally.
    *   **Action Text:** For rich text content editing, powered by Trix editor.
    *   **Sidekiq:** High-performance background processing for Ruby (e.g., email delivery, image processing, data imports).
    *   **ImageMagick/MiniMagick:** For image manipulation and processing (resizing, cropping).
    *   **Kaminari:** A simple, powerful, and clean pagination engine.
    *   **Faker:** For generating realistic seed data during development.
    *   **Letter Opener:** For easily previewing emails in development.

*   **Testing:**
    *   **RSpec:** Behavior-driven development (BDD) framework for writing comprehensive tests.
    *   **Capybara:** For simulating user interactions in feature/system tests.
    *   **Factory Bot:** To create test data objects.
    *   **Shoulda Matchers:** For expressive one-liner tests for common Rails functionality.

*   **Deployment:**
    *   **Git:** Version control system.
    *   **Bundler:** Manages Ruby gem dependencies.
    *   **Yarn (or npm):** Manages JavaScript dependencies.
    *   (Deployment strategy: Heroku, AWS, DigitalOcean - specific details would be added here post-deployment).

---

## 🚀 Installation

To get CurioSphere up and running on your local machine, follow these steps:

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby 3.2.x:** We recommend using `rbenv` or `rvm` for managing Ruby versions.
    ```bash
    # Example using rbenv
    rbenv install 3.2.2
    rbenv global 3.2.2
    ```
*   **Ruby on Rails 7.1.x:**
    ```bash
    gem install rails -v 7.1.3 # Or the latest stable 7.1.x version
    ```
*   **PostgreSQL 16.x:** Ensure the PostgreSQL server is running.
    ```bash
    # Example for macOS with Homebrew
    brew install postgresql@16
    brew services start postgresql@16
    ```
    For other OS, refer to the official PostgreSQL documentation.
*   **Node.js (LTS version):** Required for `yarn` or `npm`.
*   **Yarn 1.x (Classic) or npm:** For managing JavaScript packages.
    ```bash
    npm install --global yarn
    ```
*   **Git:** For cloning the repository.
*   **ImageMagick:** Required for Active Storage image processing.
    ```bash
    # Example for macOS with Homebrew
    brew install imagemagick
    ```
    For other OS, refer to ImageMagick installation guides.

### Step-by-Step Guide

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/curiosphere-ri5qylr.git
    cd curiosphere-ri5qylr
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```
    This command reads the `Gemfile` and installs all the necessary Ruby libraries.

3.  **Install JavaScript Packages:**
    ```bash
    yarn install
    # or if you prefer npm
    # npm install
    ```
    This command reads `package.json` and installs frontend dependencies.

4.  **Database Setup:**
    *   **Create the database:**
        ```bash
        rails db:create
        ```
    *   **Run migrations:**
        ```bash
        rails db:migrate
        ```
    *   **Seed the database (Optional but Recommended):**
        To populate your database with some initial data (e.g., an admin user, sample curios, categories), run the seed script:
        ```bash
        rails db:seed
        ```
        *Note: The seed script usually creates an admin user with credentials like `admin@example.com` and `password`. Check `db/seeds.rb` for exact details.*

5.  **Environment Variables:**
    CurioSphere uses environment variables for sensitive data and configuration. Create a `.env` file in the root directory of the project. A `.env.example` file is provided for reference.
    ```
    cp .env.example .env
    ```
    Then, edit `.env` with your specific values. At a minimum, you'll need:
    ```
    # --- Basic Rails Configuration ---
    RAILS_ENV=development
    RAILS_MASTER_KEY=<YOUR_RAILS_MASTER_KEY> # Generate with `rails secret` if not using production credentials
    SECRET_KEY_BASE=<YOUR_SECRET_KEY_BASE> # Generate with `rails secret` if not using production credentials

    # --- Database (usually covered by database.yml but good practice) ---
    DATABASE_URL=postgres://localhost/curiosphere_development

    # --- Mailer Configuration (for Devise emails, notifications) ---
    MAILER_SENDER_EMAIL="no-reply@curiosphere.com"
    SMTP_ADDRESS="smtp.mailtrap.io" # Or your actual SMTP server
    SMTP_PORT=2525
    SMTP_USERNAME="your_mailtrap_username"
    SMTP_PASSWORD="your_mailtrap_password"

    # --- Active Storage (S3 Example, for local use, leave blank or use disk service) ---
    # AWS_ACCESS_KEY_ID=YOUR_AWS_ACCESS_KEY_ID
    # AWS_SECRET_ACCESS_KEY=YOUR_AWS_SECRET_ACCESS_KEY
    # AWS_REGION=us-east-1
    # AWS_BUCKET_NAME=curiosphere-production
    ```
    *Note: For local development, `Active Storage` defaults to the `:disk` service, storing files directly in `tmp/storage`. You generally won't need AWS credentials unless you're testing cloud storage locally.*

6.  **Start the Rails Server:**
    ```bash
    rails s
    ```
    This will start the development server. You should see output indicating the server is running on `http://localhost:3000`.

7.  **Access CurioSphere:**
    Open your web browser and navigate to `http://localhost:3000`.

8.  **Start Sidekiq (for background jobs):**
    Open a new terminal tab/window in the project directory and run:
    ```bash
    bundle exec sidekiq
    ```
    This will process background jobs like email sending, image processing, etc. You can access the Sidekiq web UI at `http://localhost:3000/sidekiq` (if mounted in `config/routes.rb`).

### Running Tests

To ensure everything is working correctly and to verify any changes you make:

```bash
bundle exec rspec
# or for specific files
# bundle exec rspec spec/models/curio_spec.rb
```
All tests should pass. If you encounter failures, double-check your setup and dependencies.

### Configuration

Most configurations are handled through `config/application.rb`, `config/environments/*.rb`, and `config/initializers/*.rb`. For local environment-specific settings, the `.env` file is the primary place.

---

## 📖 Usage

Once CurioSphere is up and running, here's a quick guide to getting started:

1.  **Register/Login:**
    *   Navigate to `http://localhost:3000/users/sign_up` to create a new account, or `http://localhost:3000/users/sign_in` if you've already registered (or if you used `db:seed` to create an admin account).

2.  **Explore the Feed:**
    *   Upon logging in, you'll land on the main "Explore" feed, showcasing various Curios from the community. Use the search bar, category filters, and tag cloud to refine your discoveries.

3.  **Create Your First Curio:**
    *   Click on the "New Curio" button (usually in the navigation bar).
    *   Fill in the title, write a detailed description using the rich text editor, upload compelling images, and add relevant tags.
    *   Select a category, and choose to publish immediately or save as a draft.
    *   Share your unique find with the world!

4.  **Interact with Content:**
    *   **Like:** Click the heart icon on any Curio that captures your interest.
    *   **Comment:** Leave your thoughts, questions, or additional insights in the comment section below each Curio.
    *   **Bookmark:** Save Curios to your personal collection for quick access later.

5.  **Manage Your Profile:**
    *   Visit your profile page to see all the Curios you've created, your liked items, saved collections, and activity history.
    *   Update your bio, avatar, and other personal information.

6.  **Follow Users & Tags:**
    *   If you find a contributor whose Curios consistently impress you, follow them to see their latest posts in your personalized activity feed.
    *   Follow specific tags to stay updated on topics you're passionate about.

CurioSphere is designed to be intuitive, but don't hesitate to experiment and discover all its nooks and crannies!

---

## 🤝 Contributing

We welcome and encourage contributions from the community to make CurioSphere even better! Whether it's reporting a bug, suggesting a new feature, improving documentation, or submitting code, your help is invaluable.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `curiosphere-ri5qylr` repository to your GitHub account.

2.  **Create a Feature Branch:**
    ```bash
    git checkout main
    git pull origin main # Ensure your main branch is up-to-date
    git checkout -b feature/your-feature-name # Use a descriptive name
    ```
    For bug fixes, use `bugfix/issue-description`.

3.  **Make Your Changes:** Implement your feature or fix the bug. Follow the existing code style and conventions.

4.  **Write Tests:**
    *   For new features, add corresponding unit, integration, and system tests (using RSpec and Capybara).
    *   For bug fixes, add a regression test that fails without your fix and passes with it.
    *   Ensure all existing tests still pass.

5.  **Run Tests Locally:**
    ```bash
    bundle exec rspec
    ```

6.  **Commit Your Changes:** Write clear, concise, and descriptive commit messages. We follow a modified Conventional Commits style.
    ```bash
    git commit -m "feat: Add new user profile editing functionality"
    # or
    git commit -m "fix: Resolve n+1 query on curio index page"
    ```

7.  **Push to Your Branch:**
    ```bash
    git push origin feature/your-feature-name
    ```

8.  **Open a Pull Request (PR):**
    *   Go to the original `curiosphere-ri5qylr` repository on GitHub.
    *   Click on the "New Pull Request" button.
    *   Provide a detailed description of your changes, including why they are needed, how they were implemented, and any relevant screenshots or animated GIFs.
    *   Reference any related issues (e.g., `Closes #123`).

### Contribution Guidelines

*   **Code Style:** Adhere to the Ruby community's style guide (RuboCop is integrated to help enforce this).
*   **Test Coverage:** Aim for high test coverage for new code.
*   **Documentation:** Update README.md, inline code comments, or create new documentation where appropriate.
*   **Be Respectful:** Engage in constructive discussions and provide helpful feedback.

### Reporting Issues

If you find a bug or have a feature request, please open an issue on the GitHub repository.
*   **Bug Reports:** Provide steps to reproduce the bug, expected behavior, and actual behavior. Include screenshots or error messages if possible.
*   **Feature Requests:** Clearly describe the proposed feature, its benefits, and potential implementation ideas.

### Roadmap

Our future plans for CurioSphere include:

*   **Advanced AI-powered recommendations:** Even smarter content suggestions.
*   **User collections & albums:** More organized ways to save and share curated lists of Curios.
*   **Enhanced moderation tools:** Streamlined processes for community moderators.
*   **Internationalization (I18n):** Support for multiple languages.
*   **Social sharing integrations:** Easier sharing to external platforms.
*   **Gamification elements:** Badges, leaderboards, and other incentives for engagement.

---

## 📜 License

CurioSphere - RI5QYLR is released under the [MIT License](LICENSE). You are free to use, modify, and distribute this software under the terms of this license.

---

## 📞 Contact

Have questions, suggestions, or just want to chat about curiosities? Feel free to reach out!

*   **Project Maintainer:** [Your Name/Team Name]
*   **GitHub Profile:** [https://github.com/your-username](https://github.com/your-username)
*   **Email:** [your.email@example.com](mailto:your.email@example.com)
*   **Twitter/LinkedIn (Optional):** [@your_handle](https://twitter.com/your_handle) / [Your LinkedIn Profile](https://linkedin.com/in/your_profile)

---

## 🙌 Acknowledgements

We extend our sincere gratitude to:

*   **The Ruby on Rails Core Team:** For creating and maintaining such an incredible framework.
*   **The open-source community:** For countless gems, libraries, and tools that make development a joy.
*   **Tailwind CSS:** For revolutionizing how we approach styling web applications.
*   **Hotwire/Stimulus:** For a fresh and exciting approach to building interactive frontends.
*   **Our Early Testers & Contributors:** Your feedback and support are invaluable!

Thank you for exploring CurioSphere - RI5QYLR. We hope you discover something truly wonderful!