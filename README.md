# Game Night Organizer - Complete Django Project

## Project Structure
```
gamenight_project/
├── gamenight_project/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── gamenight/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│   └── migrations/
├── templates/
│   ├── base.html
│   ├── gamenight/
│   │   ├── home.html
│   │   ├── game_list.html
│   │   ├── game_detail.html
│   │   ├── add_game.html
│   │   ├── gamenight_list.html
│   │   ├── gamenight_detail.html
│   │   ├── create_gamenight.html
│   │   ├── vote_games.html
│   │   ├── schedule_gamenight.html
│   │   ├── set_availability.html
│   │   ├── finalize_schedule.html
│   │   └── profile.html
│   └── registration/
│       ├── login.html
│       └── register.html
├── static/
├── manage.py
└── requirements.txt
```

## Setup Instructions

### 1. Download and Extract
Save all the provided code files in the correct directory structure as shown above.

### 2. Create Virtual Environment
```bash
# Create virtual environment
python -m venv gamenight_env

# Activate virtual environment
# On Windows:
gamenight_env\Scripts\activate
# On macOS/Linux:
source gamenight_env/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Database Setup
```bash
# Create and apply migrations
python manage.py makemigrations
python manage.py migrate

# Create superuser (admin account)
python manage.py createsuperuser
```

### 5. Run Development Server
```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000` to access the application.

## Additional Files Needed

### gamenight/migrations/__init__.py
```python
# Empty file
```

### static/css/custom.css (Optional)
```css
/* Custom styles for Game Night Organizer */
.game-card {
    transition: all 0.3s ease;
    border: 1px solid #e0e0e0;
}

.game-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}

.complexity-stars .fas {
    color: #ffc107;
}

.vote-section {
    background-color: #f8f9fa;
    padding: 15px;
    border-radius: 5px;
    margin-top: 10px;
}

.rating-stars .form-check {
    margin-right: 15px;
}

.availability-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
}

@media (max-width: 768px) {
    .game-card {
        margin-bottom: 15px;
    }
    
    .rating-stars {
        flex-direction: column;
    }
}
```

## Features Implemented

### 1. Game Database
- **Game Model**: Stores game information including name, description, player count, play time, age requirements, complexity, and genre
- **Game Management**: Add, view, and search games
- **Game Details**: Comprehensive game information display
- **Search & Filter**: Search by name/description and filter by player count

### 2. Player Management
- **User Registration/Login**: Built-in Django authentication
- **Player Profiles**: Extended user profiles with gaming preferences
- **Preference System**: Players can set preferred player counts, play time, and complexity levels

### 3. Voting System
- **Game Recommendations**: Based on player preferences and game night participants
- **Star Rating**: 1-5 star voting system for games
- **Vote Aggregation**: Shows average scores and vote counts
- **Results Display**: Clear voting results with visual indicators

### 4. Game Night Organization
- **Game Night Creation**: Organizers can create game nights with titles and descriptions
- **Participant Management**: Players can join/leave game nights
- **Status Tracking**: Planning → Voting → Scheduled → Completed workflow
- **Role-based Actions**: Different actions available for organizers vs participants

### 5. Scheduling System
- **Time Slot Management**: Organizers can propose multiple time slots
- **Availability Tracking**: Participants indicate availability for each time slot
- **Visual Indicators**: Color-coded availability display
- **Schedule Finalization**: Organizers select final game and time based on votes and availability

### 6. User Interface
- **Responsive Design**: Bootstrap-based responsive layout
- **Intuitive Navigation**: Clear navigation with user-specific menu items
- **Visual Feedback**: Status badges, progress indicators, and notifications
- **Mobile-Friendly**: Works well on desktop and mobile devices

## Usage Workflow

1. **Setup**: Register account and set preferences
2. **Add Games**: Build your game library by adding games with details
3. **Create Game Night**: Organizer creates a game night event
4. **Invite Players**: Share game night details for others to join
5. **Start Voting**: Organizer initiates voting phase
6. **Vote for Games**: Participants vote on preferred games (1-5 stars)
7. **Propose Time Slots**: Organizer adds potential meeting times
8. **Set Availability**: Participants indicate when they're available
9. **Finalize**: Organizer selects final game and time slot
10. **Game Night**: Enjoy your organized game session!

## Admin Interface

Access the Django admin at `/admin/` to:
- Manage users and player profiles
- Add/edit games in bulk
- Monitor game night activities
- View voting statistics
- Manage time slots and availability

## Customization Options

### Adding New Game Fields
Modify the `Game` model in `gamenight/models.py` to add fields like:
- Publisher
- Year published
- Game mechanics
- Recommended player count
- Setup time

### Email Notifications
Add email functionality by:
1. Configuring email settings in `settings.py`
2. Creating email templates
3. Adding notification logic to views

### Game Night Templates
Create reusable game night templates with:
- Predefined games
- Standard time slots
- Default settings

### Advanced Scheduling
Enhance scheduling with:
- Recurring game nights
- Calendar integration
- Reminder notifications
- Conflict detection

## Security Notes

- Change `SECRET_KEY` in production
- Set `DEBUG = False` in production
- Configure proper database for production
- Add HTTPS and security headers
- Implement proper user permissions

## Deployment

For production deployment:
1. Use a production database (PostgreSQL recommended)
2. Configure static file serving
3. Set up proper domain and SSL
4. Use a WSGI server like Gunicorn
5. Consider using Docker for containerization

This Django application provides a complete solution for organizing game nights with friends, from game discovery to scheduling and execution. The modular design makes it easy to extend with additional features as needed.
