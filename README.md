# Personality-Aware Product Recommendation System

A Django-based web application that provides personalized product recommendations by analyzing user interests and personality traits through meta-path discovery techniques.

## Features

- **Personality Analysis**: Analyzes user behavior and preferences to determine personality traits
- **Product Recommendations**: Provides personalized product recommendations based on user interests
- **Meta-path Discovery**: Uses advanced algorithms to discover relationship patterns between users and products
- **User Management**: Separate interfaces for regular users and service providers
- **Review System**: Users can leave reviews and feedback on products

## Project Structure

```
personality_aware_product_recommendation/
├── manage.py                           # Django management script
├── db.sqlite3                         # SQLite database
├── predicts.csv                       # Prediction data
├── Reviews.csv                        # Reviews data
├── personality_aware_product_recommendation/  # Main project settings
│   ├── settings.py                    # Django settings
│   ├── urls.py                        # URL routing
│   └── wsgi.py                        # WSGI configuration
├── Remote_User/                       # User management app
│   ├── models.py                      # User-related models
│   ├── views.py                       # User views and logic
│   ├── forms.py                       # User forms
│   └── migrations/                    # Database migrations
├── Service_Provider/                  # Service provider app
│   ├── models.py                      # Provider models
│   ├── views.py                       # Provider views
│   └── migrations/                    # Database migrations
└── Template/                          # HTML templates and static files
    ├── htmls/                         # HTML templates
    │   ├── RUser/                     # User templates
    │   └── SProvider/                 # Provider templates
    └── images/                        # Static images
```

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd personality-aware-product-recommendation-system
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install django
   pip install pandas
   pip install numpy
   pip install scikit-learn
   # Add other required packages as needed
   ```

4. **Navigate to the Django project directory**
   ```bash
   cd personality_aware_product_recommendation
   ```

5. **Run migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

6. **Create a superuser (optional)**
   ```bash
   python manage.py createsuperuser
   ```

7. **Run the development server**
   ```bash
   python manage.py runserver
   ```

8. **Access the application**
   - Open your browser and go to `http://127.0.0.1:8000/`

## Usage

### For Users (Remote_User)
- Register/Login to the system
- Browse available products
- View personalized recommendations
- Leave reviews and feedback
- View recommendation history

### For Service Providers
- Register as a service provider
- Add and manage products
- View user analytics
- Monitor recommendation performance

## Data Files

- **Reviews.csv**: Contains user review data used for training the recommendation model
- **predicts.csv**: Contains prediction results and model outputs
- **Reviews.xlsx**: Excel version of reviews data

## Database

The project uses SQLite as the default database (`db.sqlite3`). The database schema includes:
- User management tables
- Product information
- Reviews and ratings
- Recommendation history
- Personality analysis results

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Technologies Used

- **Backend**: Django (Python)
- **Database**: SQLite
- **Frontend**: HTML, CSS, JavaScript
- **Machine Learning**: Python libraries (pandas, numpy, scikit-learn)
- **Data Processing**: CSV/Excel file handling

## Future Enhancements

- Integration with external product APIs
- Advanced machine learning models for better recommendations
- Real-time recommendation updates
- Mobile application support
- Enhanced user interface with modern frameworks

## Contact

For questions or support, please create an issue in the GitHub repository.
