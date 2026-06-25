# Social Media Database Project 

A comprehensive database implementation for a social media platform with advanced SQL queries, data analysis, and Python integration. This project provides an interactive way to explore social media data, user interactions, content management, and analytics.

## Overview

The Social Media Database Project is a Python-based application that connects to a MySQL database containing comprehensive social networking information. It allows users to perform various queries and operations on social media data including users, posts, comments, likes, follows, and advanced analytics features.

## Features

- **Interactive Database Interface**: Python-based interface for database operations
- **Comprehensive Database**: Contains data about users, posts, comments, likes, follows, and social interactions
- **Query Operations**: Support for complex SQL queries with joins and aggregations
- **Data Management**: Insert, update, and delete operations for maintaining social media records
- **Analytics Engine**: Advanced analytics for user engagement and content performance
- **Error Handling**: Robust error handling with rollback capabilities
- **Parameterized Queries**: Protection against SQL injection attacks

## Database Schema

The database consists of the following main entities:

### Core Tables
- **USERS**: User profiles, authentication, and personal information
- **POSTS**: User-generated content with media support
- **COMMENTS**: Hierarchical commenting system with replies
- **LIKES**: Reaction system for posts and comments
- **FOLLOWS**: User relationship and connection management
- **HASHTAGS**: Tag-based content categorization
- **GROUPS**: Community and group management
- **MESSAGES**: Direct messaging system

### Relationship Tables
- **USER_POSTS**: Links users to their created posts
- **POST_COMMENTS**: Associates comments with posts
- **USER_LIKES**: Tracks user likes on posts and comments
- **USER_FOLLOWS**: Manages follower relationships
- **POST_HASHTAGS**: Links posts to hashtags
- **GROUP_MEMBERS**: Group membership management

## Prerequisites

- Python 3.8 or higher
- MySQL Server 8.0 or higher
- Required Python packages:
  - pymysql

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd social-media-database
```

2. Set up virtual environment:
```bash
source myenv/bin/activate
```

3. Install required packages:
```bash
pip install pymysql
```

4. Set up MySQL database:
```bash
mysql -u root -p < dumps.sql
```

5. Run the application:
```bash
python queries.py
```

## Usage

1. **Start the application:**
```bash
python queries.py
```

2. **Enter MySQL credentials when prompted:**
   - Username: Your MySQL username
   - Password: Your MySQL password

3. **Select operations from the available menu**

4. **Follow prompts for each operation**

## Available Operations

### 1. User Management
- Register new users with profile information
- Update user profiles and settings
- Manage user authentication and privacy settings
- View user statistics and activity metrics

### 2. Content Operations
- Create, edit, and delete posts
- Add comments to posts with reply functionality
- Like and react to posts and comments
- Search content by hashtags and keywords

### 3. Social Features
- Follow and unfollow users
- Manage friend requests and connections
- Create and join groups
- Send and receive direct messages

### 4. Analytics Operations
- Generate user engagement reports
- Analyze content performance metrics
- Track trending hashtags and topics
- View platform growth statistics

### 5. Data Management Operations
- Bulk data operations for content management
- Database backup and restore functionality
- Data export for analytics and reporting
- System maintenance and optimization

## Database Structure

### Key Relationships
- Users can create multiple posts with various media types
- Posts can receive multiple comments in hierarchical structure
- Users can like posts and comments with different reaction types
- Follow relationships create social networks between users
- Hashtags enable content discovery and categorization
- Groups facilitate community building and discussions

## Sample Analytics

### User Engagement Analysis:
```sql
SELECT u.username, COUNT(p.post_id) as total_posts, 
       COUNT(l.like_id) as total_likes_received
FROM users u
LEFT JOIN posts p ON u.user_id = p.user_id
LEFT JOIN likes l ON p.post_id = l.post_id
GROUP BY u.user_id, u.username;
```

### Content Performance Metrics:
```sql
SELECT p.post_id, p.content, COUNT(l.like_id) as like_count,
       COUNT(c.comment_id) as comment_count
FROM posts p
LEFT JOIN likes l ON p.post_id = l.post_id
LEFT JOIN comments c ON p.post_id = c.post_id
GROUP BY p.post_id, p.content
ORDER BY like_count DESC;
```

## Security Features

- **Parameterized Queries**: All user inputs are sanitized using parameterized queries
- **Input Validation**: Comprehensive validation for all user inputs
- **Error Handling**: Graceful error handling with transaction rollback
- **Connection Management**: Proper database connection handling
- **Privacy Controls**: User privacy settings and data protection

## Project Structure

```
social-media-database/
├── Phase-1.pdf              # Phase 1 documentation and requirements
├── Phase-2.pdf              # Phase 2 documentation and requirements  
├── Phase-3.pdf              # Phase 3 documentation and requirements
├── dumps.sql                # Complete database schema and sample data
├── dumps.sql~               # Backup of database dump
├── queries.py               # Python script with database operations
├── readme.md                # Project documentation
├── 12.mp4                   # Project demonstration video
└── myenv/                   # Python virtual environment
    ├── bin/                 # Environment executables and activation scripts
    ├── lib/                 # Python libraries including PyMySQL
    ├── include/             # Header files
    ├── lib64                # 64-bit libraries (symlink)
    └── pyvenv.cfg           # Virtual environment configuration
```
## Known Issues and Limitations

### Current Limitations
- **Single Database**: Currently uses single MySQL instance
- **File Storage**: Media files stored as URLs, not binary data
- **Real-time Features**: Limited real-time functionality
- **Mobile Support**: Web-only interface currently

### Future Enhancements
- **NoSQL Integration**: Add MongoDB for unstructured data
- **Mobile App**: Native mobile application development
- **Cloud Deployment**: AWS/Azure deployment configurations
