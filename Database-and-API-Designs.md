Below are the database and server designs for the various components of [info-dig.com](https://info-dig.com)

***

## Database Design

#### Statements Table
| Column Name | Data Type | Description | Unique | Required |
|-------------|-----------|-------------|--------|----------|
| statement_id | Integer (Primary Key) | Unique identifier for each statement | false | false |
| user_id | Integer (Foreign Key) | Identifier for the user who posted the statement | false | true |
| content | Text | The actual statement | false | true |
| context | Text | Additional context or description | false | false |
| status | Enum ('Proven Truth', 'In Question', 'Not True') | Status of the statement | false | false |
| created_at | Timestamp | Creation date and time | false | true |
| updated_at | Timestamp | Last update date and time | false | true |

#### Proposals Table
| Column Name | Data Type | Description | Unique | Required |
|-------------|-----------|-------------|--------|----------|
| proposal_id | Integer (Primary Key) | Unique identifier for each proposal | true | true |
| user_id | Integer (Foreign Key) | Identifier for the user who created the proposal | false | true |
| title | Text | Title of the proposal | false | false |
| description | Text | Detailed description of the proposal | false | false |
| status | Enum ('Active', 'Under Review') | Status of the proposal | false | false |
| created_at | Timestamp | Creation date and time | false | true |
| updated_at | Timestamp | Last update date and time | false | true |

#### Campaigns Table
| Column Name | Data Type | Description | Unique | Required |
|-------------|-----------|-------------|--------|----------|
| campaign_id | Integer (Primary Key) | Unique identifier for each campaign | true | true |
| organization_id | Integer (Foreign Key) | Identifier for the organization running the campaign | false | true |
| title | Text | Title of the campaign | false | false |
| description | Text | Detailed description of the campaign | false | false |
| status | Enum ('Under-Review', 'Rejected', 'Ongoing', 'Completed') | Status of the campaign | false | false |
| goal_amount | Decimal | Funding goal for the campaign | false | true |
| current_amount | Decimal | Current amount raised | false | true |
| start_date | Date | Start date of the campaign | false | true |
| end_date | Date | End date of the campaign | false | false |

#### Users Table
| Column Name | Data Type | Description | Unique | Required |
|-------------|-----------|-------------|--------|----------|
| user_id | Integer (Primary Key) | Unique identifier for each user | true | true |
| email | Text | User's email address | true | true |
| phone_number | Text | User's phone number | true | false |
| email_verified | Boolean | Flag indicating if the email is verified | false | true |
| phone_verified | Boolean | Flag indicating if the phone number is verified | false | true |
| auth_token | Text | Token used for authentication | true | true |
| created_at | Timestamp | Creation date and time | false | true |
| updated_at | Timestamp | Last update date and time | false | true |

#### Organizations Table
| Column Name | Data Type | Description | Unique | Required |
|-------------|-----------|-------------|--------|----------|
| organization_id | Integer (Primary Key) | Unique identifier for each organization | true | true |
| name | Text | Name of the organization | true | true |
| description | Text | Brief description of the organization | false | false |
| contact_email | Text | Contact email for the organization | true | true |
| contact_phone | Text | Contact phone number for the organization | true | false |
| created_at | Timestamp | Creation date and time | false | true |
| updated_at | Timestamp | Last update date and time | false | true |


## API Endpoints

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