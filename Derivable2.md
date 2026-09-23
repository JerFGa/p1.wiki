# Derivable 2

## 1.1 Diagramas

### Component
![Component](component.jpeg)

### Data Model
![Data Model](datamodel.jpeg)

### Deploy
![Deploy](deploy.jpeg)

## 1.2 Analytics
![Analytics](analitycs.jpeg)

## 2. Mockups

### Home
![Home](home.jpeg)

### Home 2
![Home 2](home2.jpeg)

### Newsfeed
![Newsfeed](newsfeed.jpeg)

### Portfolio
![Portfolio](portfolio.jpeg)

### Settings
![Settings](settings.jpeg)

## 3. Repository

The project repository is available at: [https://github.com/JerFGa/p1](https://github.com/JerFGa/p1)

### Repository Structure

The repository follows the **Model-View-Controller (MVC)** pattern using Django:

```
P1/
├── core/                    # Main Django app
│   ├── templates/          # Views (HTML templates)
│   ├── static/             # CSS and JavaScript
│   ├── views.py            # Controllers
│   ├── models.py           # Models
│   └── urls.py             # URL routing
├── p1/                     # Django project settings
├── requirements.txt        # Python dependencies
├── README.md               # Project documentation
└── manage.py
```

### Dependencies (requirements.txt)

All required libraries are listed in `requirements.txt`:

**Core Framework:**
- Django 6.1.1

**Machine Learning:**
- NumPy - Numerical computing
- Pandas - Data manipulation
- Scikit-learn - ML algorithms
- PyTorch - Deep learning
- Matplotlib & Seaborn - Data visualization
- Plotly - Interactive charts

**Financial Data:**
- yfinance - Yahoo Finance API
- TA - Technical analysis indicators

### Running the Application

Instructions are documented in the `README.md` file:

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run migrations:**
   ```bash
   python manage.py migrate
   ```

3. **Start server:**
   ```bash
   python manage.py runserver
   ```

4. **Access:** http://127.0.0.1:8000/

### Commits

All commits include descriptive messages documenting the development progress and changes made by each team member.

## 4. Video

[Watch the video](https://drive.google.com/file/d/13b-I5JI394LXNvCRi7-JiIs2ALNnZaaR/view?usp=drive_link)

The video includes:
- **Pitch** [01:00]: Team members, project name, problem, solution, and vision
- **Requirements explanation** [02:00]: Detailed explanation of deliverable 2 features
- **Evidence** [02:00]: Demonstration of completed requirements for this iteration

## 5. Project Management

### Weekly Meetings with Monitors

We have held weekly meetings with our monitors to review progress and receive feedback.

#### Week 8 Meeting

During week 8, the following issues were identified:

![Week 8 Meeting Evidence](reunion-evidencia.jpg)

**Issues identified:**
- **Language errors**: Documentation and comments needed to be in English
- **Access to diagrams**: Some diagrams were not properly linked or accessible
- **User stories**: User stories needed refinement and better alignment with requirements
- **General improvements**: Additional feedback on code structure and documentation

#### Week 9 Meeting

In week 9, we presented the corrections for all the issues mentioned in week 8:

**Corrections made:**
- [Completed] All documentation and comments translated to English
- [Completed] Diagrams properly linked and accessible in the wiki
- [Completed] User stories refined and aligned with project requirements
- [Completed] Code structure improved based on feedback

**Additional feedback received:**
- **Branch naming**: Individual branches should have proper names (e.g., `JeremiasFigueroaGarcia`)
- **Development workflow**: The model implementation should be done in the `development` branch

### Branch Strategy

Following the feedback from week 9:
- `master` - Main stable branch
- `development` - Integration branch for model development
- Individual feature branches with proper naming conventions

All team members have been actively participating in weekly meetings and implementing the feedback received from monitors.
