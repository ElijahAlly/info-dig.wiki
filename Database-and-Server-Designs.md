Below is a summary of the database and server designs for the various components of [info-dig.com](https://info-dig.com)

### Database Design

#### Statements Table
| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| statement_id | Integer (Primary Key) | Unique identifier for each statement |
| user_id | Integer (Foreign Key) | Identifier for the user who posted the statement |
| content | Text | The actual statement |
| context | Text | Additional context or description |
| status | Enum ('Proven Truth', 'In Question', 'Not True') | Status of the statement |
| created_at | Timestamp | Creation date and time |
| updated_at | Timestamp | Last update date and time |

#### Proposals Table
| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| proposal_id | Integer (Primary Key) | Unique identifier for each proposal |
| user_id | Integer (Foreign Key) | Identifier for the user who created the proposal |
| title | Text | Title of the proposal |
| description | Text | Detailed description of the proposal |
| status | Enum ('Active', 'Under Review') | Status of the proposal |
| created_at | Timestamp | Creation date and time |
| updated_at | Timestamp | Last update date and time |

#### Campaigns Table
| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| campaign_id | Integer (Primary Key) | Unique identifier for each campaign |
| organization_id | Integer (Foreign Key) | Identifier for the organization running the campaign |
| title | Text | Title of the campaign |
| description | Text | Detailed description of the campaign |
| status | Enum ('Ongoing', 'Completed') | Status of the campaign |
| goal_amount | Decimal | Funding goal for the campaign |
| current_amount | Decimal | Current amount raised |
| start_date | Date | Start date of the campaign |
| end_date | Date | End date of the campaign |

#### Users Table
| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| user_id | Integer (Primary Key) | Unique identifier for each user |
| email | Text | User's email address (unique) |
| phone_number | Text | User's phone number (unique) |
| email_verified | Boolean | Flag indicating if the email is verified |
| phone_verified | Boolean | Flag indicating if the phone number is verified |
| auth_token | Text | Token used for authentication |
| created_at | Timestamp | Creation date and time |
| updated_at | Timestamp | Last update date and time |

#### Organizations Table
| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| organization_id | Integer (Primary Key) | Unique identifier for each organization |
| name | Text | Name of the organization |
| description | Text | Brief description of the organization |
| contact_email | Text | Contact email for the organization |
| contact_phone | Text | Contact phone number for the organization |
| created_at | Timestamp | Creation date and time |
| updated_at | Timestamp | Last update date and time |

### Server Design

#### API Endpoints

##### Statements API
- `GET /statements`: Retrieve all statements.
- `POST /statements`: Create a new statement.
- `GET /statements/{id}`: Retrieve a specific statement.
- `PUT /statements/{id}`: Update a specific statement.
- `DELETE /statements/{id}`: Delete a specific statement.

##### Proposals API
- `GET /proposals`: Retrieve all proposals.
- `POST /proposals`: Create a new proposal.
- `GET /proposals/{id}`: Retrieve a specific proposal.
- `PUT /proposals/{id}`: Update a specific proposal.
- `DELETE /proposals/{id}`: Delete a specific proposal.

##### Campaigns API
- `GET /campaigns`: Retrieve all campaigns.
- `POST /campaigns`: Create a new campaign.
- `GET /campaigns/{id}`: Retrieve a specific campaign.
- `PUT /campaigns/{id}`: Update a specific campaign.
- `DELETE /campaigns/{id}`: Delete a specific campaign.

##### Users API
- `POST /users`: Create a new user.
- `GET /users/{id}`: Retrieve a specific user.
- `PUT /users/{id}`: Update a specific user.
- `POST /users/validate-email`: Send an email validation request.
- `POST /users/validate-phone`: Send a phone number validation request.

##### Organizations API
- `GET /organizations`: Retrieve all organizations.
- `POST /organizations`: Create a new organization.
- `GET /organizations/{id}`: Retrieve a specific organization.
- `PUT /organizations/{id}`: Update a specific organization.